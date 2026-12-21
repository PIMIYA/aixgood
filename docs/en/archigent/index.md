# Archigent

::: info Beta
Archigent is currently in beta. Features are under active development.
:::

## Agentic Architecture Design

Archigent is an agentic architecture design workbench: an AI Agent participates directly in the architectural workflow, assisting at every stage from sketch to sheet output -- not just answering questions but operating, checking and producing. The Agent builds and edits a 3D building model, reads your Revit or SketchUp model, generates renders, checks sheets and queries regulations, with every step subject to your approval.

Archigent runs on your computer. Project data stays local.

## Seven project stages

| Stage | Description |
|-------|-------------|
| Sketch | Organize versions, calibrate dimensions, compare against site conditions; mark known edges on an imported photo |
| CAD | Import DWG/DXF/IFC references, layer annotation, DWG/DXF/PDF export, overlay comparison with sketches, regulation checklist |
| Model | Model: 3D model, parameters and revision history, design variants, buildings from a description or a photo, seven 3D exports (IFC, STEP, Rhino .3dm, DWG 3D, DXF 3D, GLB, STL), push to SketchUp/Revit; read and operate a paired Revit or SketchUp model |
| Sheets | Sheet quality check: simplified characters, text overlap, text outside title block |
| Quantities and cost | Quantity takeoff, unit price verification, variance reports |
| Render | AI architectural renders and facade studies |
| Lighting | Lighting scheme simulation and comparison |

Each stage provides corresponding Agent goals, check items and suggested steps to guide the workflow. Stage status is a navigation hint and does not restrict switching. Sketch, CAD and Model have their own work areas; Quantities and cost currently shows guidance only.

## AI Agent

Each project has a built-in AI Agent that can:

- Build a building from a description or a photo, adjust parameters, propose design variants and go back to earlier revisions
- Read and modify Revit / SketchUp models, and push a level to SketchUp or Revit (requires a paired extension and per-item approval)
- Generate architectural renders and facade proposals
- Check PDF sheet quality, and compose a CAD drawing set from the building
- Query the ArchiLAW regulatory knowledge base, and produce a regulation checklist in the CAD stage
- Work with files in the project workspace, and read the project's linked reference folders, code books and office library
- Answer questions based on project rules and the project memories you confirmed

The Agent and Quick question can each move to their own window. Agent approvals, questions and other changes need the desktop app; the local web version is read-only for project work. See the [guide](/en/archigent/guide#section-2).

### Agent engines

Three engine options are available:

| Engine | Description | macOS | Windows |
|--------|-------------|-------|---------|
| Codex | Uses a ChatGPT plan or OpenAI API | Yes | Yes; full protection after the one-time security setup |
| Pi | Supports multiple API providers | Yes | Only after the one-time security setup |
| Claude Code | Uses a Claude subscription through locally installed official Claude Code | Preview | Not available yet |

For each engine's accounts, installation and protection, see [section 3 of the guide](/en/archigent/guide#section-3).

### Provider support

| Provider | Text features | Agent: Codex | Agent: Pi | Agent: Claude Code | Image generation |
| --- | --- | --- | --- | --- | --- |
| ChatGPT Plus or Pro | Yes | Yes | Yes | No | No |
| Claude subscription (e.g. Pro or Max) | No | No | No | Yes (preview) | No |
| Claude Console | No | No | No | Yes (preview) | No |
| OpenAI API key | Yes | Yes | Yes | No | Yes |
| Google Gemini API key | Yes | No | Yes | No | Yes |
| Anthropic (Claude models) via Pi | No | No | Yes | No | No |
| xAI (Grok) via Pi | No | No | Yes | No | No |
| Kimi (Moonshot) via Pi | No | No | Yes | No | No |
| OpenRouter via Pi | No | No | Yes | No | No |
| OpenAI-compatible endpoint | Yes | Requires Responses API | Yes | No | No |

## Standalone tools

These tools can be used without creating a project:

- **Render**: upload a base image, use area masks and prompts to generate architectural renders
- **Facade study**: provide a current-state photo and reference examples, generate facade proposals evaluated with an alignment score
- **Lighting**: import floor plans and a fixture list, simulate lighting schemes and compare options
- **Sheet check**: import PDF/PNG/JPG sheets and check for simplified characters, text overlap and text outside the title block

Standalone tools do not require a ChatGPT sign-in or Revit, but image generation requires a Gemini or OpenAI API key.

## Revit and SketchUp integration

Archigent connects to Revit 2023/2025/2026 and SketchUp 2024+ through extensions (plug-ins):

- **View capture**: capture the current view from Revit or SketchUp as a base image for rendering
- **Model read/write**: the Agent can read model information (and schedules in Revit), propose changes, and write them after the architect's approval
- **3D push**: the Agent can push one level of the model to SketchUp or Revit, each time after your approval
- Each write saves a version and tracks Agent-created elements

After upgrading, update the plug-ins with **Install plug-ins** in Settings; without this version's plug-ins, full reading, schedules and the 3D push are unavailable.

## ArchiLAW connection

In **Settings > Integrations & security**, enter the ArchiLAW MCP URL and sign in. The Agent can then query the regulatory knowledge base. Each query requires your approval. The header and the Agent panel show **Regulation checks: on** or **Regulation checks: off** for the project; select it to switch.

## System requirements

| Item | Requirement |
|------|-------------|
| OS | macOS (Apple Silicon or Intel), Windows 10/11 x64 |
| Runtime | Node.js 20+ (local web version) |
| Network | Internet connection required for AI services |
| AI service | ChatGPT Plus/Pro account, or OpenAI/Gemini API key |

## Relationship with ArchiLAW

| | ArchiLAW | Archigent |
|---|---|---|
| Purpose | Regulatory knowledge retrieval and Q&A | Architectural project workbench |
| Interface | MCP connection or Web App | Desktop app or local web |
| Use cases | Regulation queries, comparison, change tracking | Design, modelling, rendering, sheets -- full workflow |
| AI service | Built-in (server-side) | User-provided API key or ChatGPT account |
| Data location | Server | Local |

[Setup ->](./setup)
