---
title: Mermaid
description: Plugin to render mermaid diagrams at build time
category: viz
---

## Description

This plugin render diagrams using [Mermaid](https://mermaid.js.org/). You only need to wrap the source code in an element with the `mermaid` class. For example:

```html
<div class="mermaid">
flowchart TD
  A[Mermaid text] --> B{Flowchart?}
  B -- Yes --> C[Pele]
  B -- No --> D[Mermaid]
  C --> E([SVG])
  D --> E
</div>
```

The plugin will replace the source code with the rendered diagram in SVG:

```html
<div class="mermaid">
  <svg>...</svg>
</div>
```

## Installation

Import this plugin in your `_config.ts` file to use it:

```js
import lume from "@lumeland/lume";
import mermaid from "@lumeland/plugin-mermaid";

const site = lume();

site.use(mermaid(/* Options */));

export default site;
```

## ASCII

Mermaid allows to generate diagrams in SVG (by default) [or ASCII](https://mermaid.js.org/config/usage.html#plain-text-ascii-output). The `options` key allows to configure the type of diagram and additional settings:

```js
site.use(mermaid({
  options: {
    format: "ascii",
  }
}));
```

Add your diagrams in a `<pre class="mermaid">` container:

```html
<pre class="mermaid">
flowchart TD
  A[Mermaid text] --> B{Flowchart?}
  B -- Yes --> C[Pele]
  B -- No --> D[Mermaid]
  C --> E([SVG])
  D --> E
</pre>
```

And the plugin will convert it to:

```html
<pre class="mermaid">
    ┌──────────────┐
    │ Mermaid text │
    └──────┬───────┘
           │
           │
           │
           ▼
     ┌─────◇──────┐
     ◇ Flowchart? ◇
     └────┬◇┬─────┘
          │ │
          │ │
    ┌─────┘ └──────┐
    │              │
   Yes             No
    │              │
    ▼              ▼
┌──────┐      ┌─────────┐
│ Pele │      │ Mermaid │
└───┬──┘      └────┬────┘
    │              │
    │              │
    └─────┐ ┌──────┘
          │ │
          ▼ ▼
        ╭─────╮
        │ SVG │
        ╰─────╯
</pre>
