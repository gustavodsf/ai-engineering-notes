# Microkernel: Como funciona uma arquitetura baseada em PLUGINS?

Source: https://www.youtube.com/watch?v=Q6BveEcp7G0
Channel: Bernardo Lobato | bernas_dev (@bernardo.lobato), https://www.youtube.com/channel/UCSiTighnqqeTn4R5gHBRZzg
Author: Bernardo Lobato (he presents the video)
Published: 4 December 2026
Length: 20:30
Language: Portuguese
Views and likes when read (14 December 2026): 2,213 views, 69 likes
Transcript: YouTube auto-generated Portuguese captions, read through the TubeAlfred YouTube connector on 14 December 2026. The summary below follows the video chapters and was checked against the captions. Auto-captions garble some words (for example "Mach" appears as "Mac").
Reference listed in the description: Fundamentals of Software Architecture, Mark Richards and Neal Ford (O'Reilly). Not read for this draft.

## Chapters (from the video description)

00:00 Introduction. 01:31 What microkernel is, and some history. 03:47 Examples: Eclipse, Chrome and Firefox. 05:21 Core system and plugins. 12:16 Contracts and plugin registry. 16:15 The full flow of a payment. 17:27 Trade-offs: when to use and when to avoid.

## Summary

### Hook and definition (0:00 to 2:00)
- Opening questions: a system where each customer wants a different rule and each new rule means touching "o coração da aplicação"; and how Chrome, Firefox, Eclipse or VS Code receive so many extensions without the team changing the main code every time. The description phrases it as "Como o Chrome e o VS Code aceitam milhares de extensões sem que ninguém precise mexer no código principal?".
- He says he recently joined a closed-product project where he used this style, and that it suits the many products appearing lately.
- Microkernel is an architectural style much used in product-based applications (software that is packaged, installed and distributed). Also called plugin architecture. It organizes the system into a minimal core with the essential behavior and the general flow, and independent plugins that extend the core through defined contracts. All communication goes through the core, and the variations live in the plugins.

### History (2:00 to 3:30)
- Started in operating systems. A minimal core already appears around 1969 in the RC 4000. In the 1980s the idea gained strength with Mach (Carnegie Mellon, from 1985), which kept only memory management, scheduling and inter-process communication in the kernel. In 1987 Andrew Tanenbaum released Minix. He mentions the 1992 Tanenbaum and Torvalds debate and skips it.

### Examples (3:30 to 5:20)
- Eclipse: the core is a small platform, basically a text editor, and almost everything else is a plugin, including Java support.
- Chrome and Firefox: the core is the browser (opens pages, manages tabs). Extensions are the plugins (ad blocker, password manager, translator). Each extension has a `manifest.json`, which the browser uses to register it, declaring name, version, permissions and which parts of the browser it uses. The browser APIs act as the contract. Chrome and Firefox use nearly the same extension model.
- Also Jenkins, Jira, VS Code.

### Core system (5:20 to 7:30)
- Holds the minimum functionality and the general flow, the "caminho feliz". Variations, specific rules and customer-specific cases go in plugins.
- Order processing example: receive the order, validate, compute the total, finish the purchase stay in the core. Per-customer discount rules or region-dependent shipping are plugins. At the points where something can vary, the core calls the plugin responsible.
- The core must be very stable and well specified. A change in it can affect all plugins. Most system evolution should happen in plugins.
- Bigger systems can split the core into domains (for example payment and delivery), each with its own general flow and its own plugins.
- Warning: do not let the core grow indiscriminately. When each new rule goes in the core "só dessa vez", it fattens and the style loses its main advantage, a lean core with isolated variations.

### Plugins and independence (7:30 to 9:30)
- Plugins hold the variations, specific rules and particular cases. The core calls a discount plugin for the customer, or the payment plugin the user chose, and the plugin returns its result to the core, which continues the flow.
- "Os plugins devem ser autônomos e independentes." He calls it the most important rule of the style: plugins never communicate with each other. If a shipping plugin needs information from the payment plugin, it must go through the core, "sempre, em todos os casos". In his experience it is the most broken rule and the most dangerous. Plugins calling each other is "o começo do fim": a web of dependencies where changing one plugin breaks another that has nothing to do with it.

### How plugins connect (9:30 to 11:30)
- Compile time: plugins are part of the application package, and any new or changed plugin means repackaging and redeploying the whole application.
- Runtime: loaded while the system runs, so a new plugin needs no redeploy.
- Remote: separate services reached via REST (or asynchronous messaging). The system becomes distributed, with latency, availability and timeouts. Requests must still go through the core, and the core must decide what happens when a plugin is slow or fails. He does not detail remote plugins and offers a separate video.
- Data: ideally plugins do not access the core's database directly (he says "em hipótese alguma" but admits real systems differ), because changes in the database can break the plugin and the shared-dependency problem returns. Plugins get information through the contract. A plugin may have its own persistence (memory, files or database).

### Contract (12:00 to 14:30)
- The agreement between core and plugins: how they talk, what the core gives the plugin, what the plugin returns, and what information the plugin supplies about itself to take part in the system.
- Order example: the payment contract says every plugin needs an identifier, a display name, a way to say whether it is available for the order and a method to make the payment. The core calls the plugin and gets a result in a common format (approved, refused, error), the same for Pix, card or boleto.
- Contracts are usually standardized across plugins of the same extension point (all payment plugins follow the payment contract, all shipping plugins the shipping contract). That is what lets the core treat all plugins the same way without knowing their internals.
- Two ways to define it: with the language (interfaces and classes, where the compiler guarantees the signature, common when plugins run with the application), or with a data format such as JSON or XML (mainly for remote plugins).
- "Vale ter muito cuidado ao desenhar um contrato, porque mudar ele depois afeta todos os plugins que já estão implementados." Expose only what the plugin really needs and hide internal details.

### Registry (14:30 to 16:00)
- For the core to use a plugin it must know the plugin exists. The registry is a catalog with name, version, which contract it implements and, for remote plugins, the address and protocol.
- When the core reaches a step that can vary, it consults the registry, finds which plugin handles the case and calls it.
- Internal registry: a configuration file in a specific folder, a database table, or a record inside the application. Often the core reads a folder at startup and registers the plugins it finds. External registry: tools such as ZooKeeper or Consul, which make more sense with remote plugins because they track which services are available, where they run and whether they are healthy.

### Payment flow (16:00 to 17:30)
- The front-end asks the core for the payment methods available for the order. The core consults the registry, asks each plugin whether it is available for that order and returns an identifier and name for each: Pix, card and boleto.
- The front-end shows the options, the user picks Pix, and the front-end sends the order with the identifier "pix" to the core. The core uses it as a key in the registry, finds the Pix plugin and calls it through the payment contract. The plugin returns the result in the contract's format, and the core continues the order and answers the front-end.
- The front-end never talks to the plugin directly. "O core não tem nenhum if para saber se é Pix, se é cartão ou se é outro. Ele usa o registro." A new payment method means creating the plugin and registering it, and the core flow stays the same. His example code uses a simple in-memory map as the registry.

### Trade-offs (17:30 to 19:30)
- Gains: extensibility with isolation (a new feature is a new plugin, registered without touching what exists; a new payment method or a customer's discount rule change affects only that plugin). Plugins are easier to test because each can be tested alone against the contract. The system can be extended by other people, other teams or third parties who follow the contract without knowing the core code, which is what makes the VS Code and Chrome extension marketplaces possible.
- Costs: the core and the contract become sensitive points, since any change can affect all plugins, so a contract versioning strategy is practically mandatory. In most cases it is still a monolith, so if one part needs more resources everything scales together (remote plugins help but bring distributed-system costs). Over time managing plugins takes work, each with its own version, all needing to stay compatible.
- When to use: when the system has a very stable main flow and many variations at well-defined points, such as rules per customer, partner integrations, payment methods and features that some customers buy and others do not. He ties it to the many products appearing with AI.
- When to avoid: little variation (the plugin structure becomes unnecessary complexity with no return), or parts that need to talk to each other all the time (it breaks the golden rule of plugin independence, and another style may serve better).
- Closing: if you respect the independence between plugins, you get a system that grows without touching the core at each change. He planned a practical example but it was not ready, and he plans a second video for it.

## Not in the video

- No mention of "milhares" of extensions in the spoken text, only in the description.
- VS Code is named in the intro and the marketplace remark, but its extension model is not explained.
- The video gives no code or command for the author's own projects, and says nothing about AI agents, SDLC flows or "lanes".
