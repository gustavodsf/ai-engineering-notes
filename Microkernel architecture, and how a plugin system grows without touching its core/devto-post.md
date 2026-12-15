---
title: "Microkernel architecture, and how a plugin system grows without touching its core"
published: false
description: "The microkernel (plugin) architecture style explained from scratch: a minimal core, plugins, a contract, a registry, the rule that plugins never talk to each other, what it costs, and when to use it."
tags: softwarearchitecture, systemdesign, softwareengineering, architecture
---

Some products get a new request from a customer every week. One customer wants a different discount rule, another needs a different tax form, a third asks for an integration nobody planned. If each request means opening the heart of the application, that heart becomes the most fragile part of the product, because every change in it can break everything around it.

Bernardo Lobato starts his video [Microkernel: Como funciona uma arquitetura baseada em PLUGINS?](https://www.youtube.com/watch?v=Q6BveEcp7G0) (in Portuguese, on his channel bernas_dev) with that situation. He also asks how Chrome, Firefox, Eclipse and VS Code take in so many extensions without their teams changing the main code every time. The answer is the microkernel architecture style, also called plugin architecture. This article explains it from scratch with a different example from his, and notes where Mark Richards' book on architecture styles says the same thing.

## The idea

A microkernel system has two kinds of parts. The core system holds the minimal behavior and the general flow of the application, the path that is the same for everybody. Plugins hold everything that varies, such as the rules of one customer, the integration with one partner or a feature that only some customers buy. At the points where something can vary, the core calls the plugin responsible. All communication goes through the core.

The style began in operating systems. The video traces the idea of a minimal core back to the RC 4000 in 1969 and mentions Minix, a teaching operating system from 1987. It was later brought to ordinary applications. Richards, in *Software Architecture Patterns*, says it fits product-based software well (software that is packaged and distributed in versions), and that it is also common in internal business applications.

## Examples you already use

Eclipse is the classic case. In Richards' words, the basic download is little more than a fancy editor, and the rest comes as plugins. Bernardo adds that even Java support in Eclipse is a plugin.

In a browser such as Chrome or Firefox, the core is the browser itself, which opens pages and manages tabs. Ad blockers, password managers and translators are plugins. Each Chrome extension ships a `manifest.json` file with its name, version, the permissions it needs and the parts of the browser it uses, and the browser reads that file to register the extension. The APIs the browser exposes to extensions are the contract between the two. Jenkins and Jira follow the same structure.

## An example to hold on to

Imagine an internal expense report tool at a company with offices in several countries. The main flow is the same everywhere. An employee submits a report, the tool checks the receipts, a manager approves and finance pays. The check step is where countries differ. Country A wants a tax ID on every receipt, country B wants the VAT itemized, and country C caps the daily meal allowance. (These rules are invented for the example.)

Without plugins, the check step in the core fills up with branches for each country, and every new office means changing the core and retesting all the flows that pass through it. With the microkernel style, the core runs the flow and each country becomes a plugin.

## The pieces

The core system is the base of everything, so a change in it can affect every plugin. The video says it should change rarely and be well specified. Bernardo also warns about letting the core grow because each new rule gets added to it with the excuse that it is only this once. When that happens the core gets fat, and the style loses its main advantage, which is a lean core with the variations isolated.

A plugin is a component that extends the core. It owns one variation and returns its result to the core, which continues the flow.

The contract is the agreement between the core and the plugins. It defines what the core hands to the plugin, what the plugin returns, and what the plugin must say about itself to take part in the system. All plugins at the same extension point follow the same contract, so the core treats them the same way without knowing their internals. In the expense tool it could look like this:

```ts
interface ReceiptCheck {
  id: string;           // for example "country-a"
  displayName: string;
  check(report: ExpenseReport): CheckResult;
}

type CheckResult = {
  status: "approved" | "rejected" | "error";
  reasons: string[];
};
```

The contract can be an interface in the programming language, where the compiler enforces the signature. That is the common choice when plugins run inside the application. It can also be a data format such as JSON or XML, which shows up mostly when plugins are remote. A contract should expose only what a plugin needs and hide the internal details, because changing it later affects every plugin already written.

The registry is a catalog the core consults to find the plugin for each case. According to the video it holds the name, the version and the contract each plugin implements, and for remote plugins the address and protocol. Richards describes the same idea with the name, the contract details and the access protocol. The registry can be internal, such as a configuration file, a database table, a folder the core scans at startup, or a map in memory. It can also be external, with a tool such as ZooKeeper or Consul, which makes more sense when plugins are remote services.

```ts
const registry = new Map<string, ReceiptCheck>();
registry.set("country-a", countryACheck);
registry.set("country-b", countryBCheck);
registry.set("country-c", countryCCheck);

function checkReport(report: ExpenseReport): CheckResult {
  const plugin = registry.get(report.officeId);
  if (!plugin) {
    return { status: "error", reasons: ["No check registered for " + report.officeId] };
  }
  return plugin.check(report);
}
```

There is no `if` for any country in the core. When a fourth office opens, someone writes a plugin that follows the contract and registers it. The flow in the core stays the same.

## Plugins never talk to each other

Bernardo calls this the most important rule of the style, and says that in his experience it is also the most broken and the most dangerous. When plugins call each other directly, dependencies appear between them, and eventually you have a web where changing one plugin breaks another that should have nothing to do with it. If one plugin needs information that came from another, the information goes through the core, and the core does the carrying. Richards says plugins should be independent of each other and that communication between them should be kept to a minimum.

In the expense tool, suppose the country B check needs to know whether the trip had a prior approval. The core looks that up and puts it in the report it passes in. The country B plugin never calls any other plugin.

The video applies the same thinking to data. Plugins should avoid reading the core's database directly, because any change to those tables can break them. A plugin gets what it needs through the contract. It can have its own storage, in memory, in files or in a database.

## How plugins connect to the core

The video describes three ways, and Richards describes similar ones. Plugins can be compiled into the application package, so a new or changed plugin means rebuilding and redeploying the whole application. They can be loaded at runtime while the system is running, so a new plugin needs no redeploy. Or they can run remotely as separate services reached through REST or messaging. In that case the system is distributed, with latency, availability and timeouts to handle, and the core must decide what happens when a plugin is slow or fails. Requests still go through the core in all three.

## What you gain and what it costs

Extensibility with isolation is the main gain. A new feature becomes a new plugin, registered without touching what exists. In the expense tool, changing the meal cap for country C touches only that plugin. Each plugin can be tested alone by checking that it honors the contract. Other teams or third parties can write plugins by following the contract without knowing the core code, and that is what makes marketplaces of extensions like those of VS Code and Chrome possible.

The core and the contract become sensitive points, since a change in either can affect every plugin, so a versioning strategy for the contract becomes mandatory. In most cases the system is still a monolith, so if one part needs more resources, everything scales together. Remote plugins help with that and bring the costs of distributed systems. Over time, managing plugins takes work, with each one at its own version and all of them needing to stay compatible. Richards also notes that since every request goes through the core, it can become a bottleneck, and fault tolerance is not good.

## When it fits and when to avoid it

The video says the style makes sense when the main flow is very stable and there are many variations at well-defined points. Rules per customer, partner integrations, payment methods and features that some customers buy and others do not are the examples. Richards adds products that release features over time, and applications with different configurations per client or deployment environment.

It is better to avoid it when the system has little variation, because the plugin structure then adds complexity with no return. It is also a poor fit when the parts need to talk to each other all the time, because that breaks the independence rule and another style probably serves better. Richards adds that if most of your changes land inside the core, the plugins are not doing their job.

## The payments example from the video

Bernardo's own example is a payment flow, and it shows the registry at work. The front-end asks the core for the payment methods available for an order. The core consults the registry, asks each plugin whether it is available for that order and returns the identifier and name of each, which are Pix, card and boleto. (Pix is Brazil's instant payment system, and boleto is a bank slip.) The user picks Pix, and the front-end sends the order with the identifier "pix" to the core. The core uses that identifier as a key in the registry, finds the Pix plugin and calls it through the payment contract. The result comes back in the format the contract defines, and the same format applies to card and boleto. The front-end never talks to a plugin, and the core has no `if` to tell Pix from card. A new payment method is a new plugin in the registry.

## Where I noticed this pattern

<!-- TODO (Gustavo): confirm this paragraph is your own setup, and that the install command is right, or remove it. It comes from the LinkedIn base text, which another assistant wrote, and it is not verified. -->
I noticed that I built my SDLC flow with agents almost this way, without calling it by name. There is a core with the rules and the process, and the CI and issue lanes plug in as separate pieces. I install only the lanes each project needs:

```
install.sh --track <repo> --lanes ci,issue
```

The video's warning applies here as well. Changing the contract affects all plugins at once, and every time I change the core of the rules, I need to review all the lanes.

## Sources

- Bernardo Lobato, [Microkernel: Como funciona uma arquitetura baseada em PLUGINS?](https://www.youtube.com/watch?v=Q6BveEcp7G0) (bernas_dev, YouTube, December 2026, in Portuguese)
- Mark Richards, *Software Architecture Patterns*, 2nd edition, O'Reilly, chapter 4 "Microkernel Architecture". The video cites Richards and Neal Ford, *Fundamentals of Software Architecture* (O'Reilly), as its reference.
