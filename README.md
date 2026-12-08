# Nest | A visual code, ui and interaction map

**A visual, navigable map of JavaScript structure, connections, and interface touchpoints.**

Nest turns JavaScript files into a legible, interactive layout where nested blocks, functions, variables, and their cross-connections sit laid out in front of you—so you do not have to juggle the whole mental model, dependency web, and user interface in your head at once.

Built with visual thinkers, UX/UI designers, and front-end builders in mind, Nest starts from how code is structured and how it touches the screen, then lets you drill down to the exact lines you need.

---

## Why Nest?

* **Lower cognitive load:** Instead of tracing scattered functions, variables, and DOM updates across hundreds of lines in working memory, Nest lays out hierarchy and relationships visually.
* **UX-first legibility:** Traditional code tools start from abstract system graphs and treat the interface as an afterthought. Nest treats interface touchpoints and visual structure as first-class citizens alongside logic.
* **Beyond basic code folding:** Standard editors collapse lines into `...`. Nest turns functions, loops, conditionals, and declarations into structured lanes with accordions that keep context, scope depth, and line numbers visible while folded.
* **Direct line navigation:** Every node tracks its exact source span (`#L...`), pointing you straight to the section of code you need to inspect or edit.

---

## Vocabulary

Nest uses a consistent set of terms to describe code structure and connections:

* **Branches:** Structural forks, blocks, and control paths (`if`/`else`, loops, scopes).
* **Roots:** Foundational definitions, imports, and upstream dependencies that anchor a block.
* **Threads (Hair & Fur):** Fine bidirectional connections—shared variables, state bindings, and function calls—woven across scopes to hold behaviour together.
* **Nesting / Unnesting:** Expanding or collapsing accordion layers to move smoothly between high-level shape and local detail.
* **Perch:** A focal node or inspection view where you sit to inspect incoming/outgoing threads, check line spans, or highlight a corresponding UI element.
* **Flock:** Related functions, event handlers, and state bindings grouped around a shared feature or interface surface.

---

## Planned Core Features (v1)

* **Flexible Input:**
  * Paste a link to any public `.js` file (or Gist) on GitHub.
  * Upload or drag-and-drop a local `.js` file, or paste raw code directly.
* **Interactive Accordion Lanes:**
  * Visual lane-and-pill layout inspired by branch graphs, adapted for nested functions, loops, conditionals, and declarations.
  * Smooth nesting and unnesting without losing sight of outer structure.
* **Bidirectional Dependency Threads:**
  * Hover or select any node from your **Perch** to see both upstream **Roots** (what it depends on) and downstream **Threads** (what depends on it or is mutated by it).
  * Automatic routing to the nearest visible collapsed parent when target nodes are nested inside a folded accordion.
* **Line-Level Jumping:**
  * Click any node or dependency thread to view its line span or jump directly to the exact lines in source (`#L42-L68`).

---

## Next Steps & Roadmap

* **Live Interface Pulse Overlay (Non-Intrusive UI Mapping):**
  * Point Nest at a live URL to connect DOM-touching functions and state updates to the visible interface.
  * Uses an ephemeral, non-interactive overlay (`pointer-events: none`) to briefly pulse/highlight affected regions on screen **without modifying the page's underlying CSS** (keeping DevTools colour and layout experiments clean).
* **Responsive Overlay & Drawer for Mobile / Tablet:**
  * Adapt the interface-highlighting view for smaller screens using a collapsible overlay/drawer rather than cramped side-by-side panes.
* **In-Repo GitHub Artifacts:**
  * Optional CLI / GitHub Action generator that emits a deterministic JSON graph alongside a repository `CODE_MAP.md` (using native `<details>` accordions, clickable SVGs, and `#L` line anchors).
* **Native GitHub Integration Proposal:**
  * Package the core visual-folding and dependency-thread concept into a clear specification and feature proposal for GitHub's code viewer.

---

## Status

Early concept and specification stage. Core AST-to-accordion layout and bidirectional dependency schema are next in line.

---

## Benchmarking

- [https://www.etchpad.ai/](https://www.etchpad.ai/)
- [https://github.com/Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)
- [https://visjs.github.io/vis/](https://visjs.github.io/vis/)
- [https://community.obsidian.md/plugins/code-notes](https://community.obsidian.md/plugins/code-notes)
- [https://javawiz.net/](https://javawiz.net/)
- [https://github.com/tt-a1i/archify](https://github.com/tt-a1i/archify)
- [Awesome VS Code Extensions for Navigating Large Codebases](https://www.surajon.dev/awesome-vs-code-extensions-for-navigating-large-codebases)
  - [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
  - [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)
  - [Documatic](https://marketplace.visualstudio.com/items?itemName=Documatic.documatic)
  - [BlackBox](https://marketplace.visualstudio.com/items?itemName=Blackboxapp.blackbox)
  - [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
- [Amila Sampath: How to make full graphical code map with full Code Map Visual Studio (youtube)](https://www.youtube.com/watch?v=649qbIkBd-I)
- [Visual Plan: https://www.builder.io/](https://www.builder.io/blog/claude-code-plan)

