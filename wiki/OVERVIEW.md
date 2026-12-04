# gestaltOS overview

gestaltOS is a local agent stack: a native desktop app (built with Godot) over a set of MCP engines that hold tickets, plans, context, skills, memory and access rules on your own machine.

## What you get

- **Engines:** ticket-engine, context-builder, catalogue-engine, Horizon planner, access control, memory & knowledge (resource-engine), skill handler, and more
- **The gestaltOS hub**, which routes work into agent sessions
- **A desktop app** for plans, tickets, the live agent graph, model routing and engine health
- **A patched PicoClaw** agent loop, set up to delegate through tickets
- **An installer** for Linux

## Release

The alpha opens on January 1, 2027. The source goes public then under GPL-3.0, in two repositories:

- `Gestalt-System-Design/gestaltOS`: the desktop app, installer, hub and PicoClaw setup
- `Gestalt-System-Design/gestalt-tools`: the engines

This site's source: [Gestalt-System-Design/gestaltos.org](https://github.com/Gestalt-System-Design/gestaltos.org).
