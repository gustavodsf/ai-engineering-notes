# Infographic prompt (for ChatGPT)

Paste the prompt below into ChatGPT (image generation). Save the result as `image.png` in this folder.

---

Create a clean, modern LinkedIn infographic, 1080x1350 px (portrait 4:5), in English. Dark navy background, one accent color (teal), white text, simple flat icons, lots of spacing. All text must be spelled exactly as written below and be large and easy to read on a phone. Do not add extra text, logos, watermarks or people.

Title at the top (large): "How a plugin system grows without touching the core"
Subtitle (small): "Microkernel architecture: a minimal core plus independent plugins"

A small diagram under the subtitle: one box in the middle labeled "Core" (the main flow), with three smaller boxes around it labeled "Plugin A", "Plugin B" and "Plugin C". Arrows go only between the core and each plugin. No arrows between plugins.

Three cards in a vertical list, each with a small icon, a bold heading and one short line:

1. "Contract" - "What the core exposes to a plugin. Only what it needs, no internal details."
2. "Registry" - "A catalog of the plugins: name, version and the contract each one implements."
3. "Independence" - "A plugin never talks to another plugin. Everything goes through the core."

Highlighted box in the middle (large): "Example: payments. Pix, card and boleto are plugins. The core asks the registry and calls the right one. No \"if Pix\" in the core."

Small line under it: "Pix is Brazil's instant payment system. Boleto is a bank slip."

Two side-by-side boxes near the bottom:
Left, heading "Use it when": "The main flow is stable and the variation sits in well-defined points, like rules per customer or partner integrations."
Right, heading "Avoid it when": "There is little variation, or the parts need to talk to each other all the time."

Highlighted banner at the bottom (the main lesson, large): "Changing the contract affects every plugin. Keep the core small and the contract stable."

Small credit line at the very bottom: "Source: 'Microkernel' by Bernardo Lobato (bernas_dev)"

Style: editorial tech infographic, flat vector look, no gradients on text, high contrast, consistent icon style. Someone who only sees this image should get the full message.
