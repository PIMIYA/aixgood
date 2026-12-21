# Usage Guide

## Creating a Project

1. On the Home screen, enter a project name and select **Create project**
2. Open any stage from the stage list on the left
3. The center shows stage tools or files; the Agent panel on the right has the tabs **Agent** and **Quick question**
4. Stage status does not restrict switching; you can freely move between stages
5. To rename a project, select **Rename** under it on Home, or in **Project settings**; stored files and folders are not affected

## Using the Agent

### Starting and Conversing

Select **Start Agent** in the Agent panel. On first use, the engine is downloaded and verified; wait for the progress indicator. While it starts, the panel shows the current step and the time elapsed; **Cancel start** stops it.

Select a suggested step, edit the message, then select **Send**; suggested steps are not sent automatically. Each round, the Agent receives the current stage guidance, project rules, and settings. **Interrupt** stops the current round; **Stop** ends the Agent session. The Agent also stops by itself after 15 minutes without activity.

While the Agent works, the bottom of the message list shows the current step and the time elapsed, and how many approvals or questions are waiting for you. You can also type the next message and choose **Send after this turn**; after **Stop**, waiting messages are not sent. See [section 2 of the guide](/en/archigent/guide#section-2).

### Agent Controls

Select the sliders button (**Agent controls**) at the top of the Agent panel to show these controls (Model and Reasoning effort are available after the Agent starts):

| Control | Description |
|---------|-------------|
| Agent engine | The engine this project uses, changed in Settings (see [section 3 of the guide](/en/archigent/guide#section-3)) |
| Model | Choose the AI model (fixed for compatible endpoints); for Codex and Pi, the menu asks your account which models are available now |
| Reasoning effort | Adjust reasoning depth |
| Auto mode | Control the approval level (see below) |
| Plan first | The Agent proposes a plan without making changes; select **Run the plan** to begin |

#### Auto Mode

| Mode | Description |
|------|-------------|
| Ask every time (default) | Every action requires approval |
| Auto: low risk | Auto-approves creating and modifying Revit/SketchUp elements the Agent itself created |
| Auto: full | Adds exports and project rules |

With these two auto levels, the following always require approval: custom C# or Ruby, ArchiLAW queries, paid image generation, deletion, and Codex commands outside the sandbox. Each round auto-approves up to 20 times, with each shown as *Auto-approved* in the activity log.

**Autopilot** (after the Agent starts) asks you to confirm a duration, a paid image budget and a per-turn limit first; C# or Ruby code, permission requests and questions still ask, and **Stop Autopilot** ends it.

### Approvals

Approval cards show proposed commands, file changes, external queries, or model operations. Review all parameters and affected files before choosing **Approve** or **Decline**. When the content is unclear, decline first and ask the Agent to narrow the scope.

- ArchiLAW queries show the query text or document ID
- Revit code execution should show the full C# source and hash
- Do not approve sending client names, contact details, or case specifics to external services

A card you have not decided on can end by itself and say why; nothing was run or changed, so ask the Agent to request it again.

### Conversations and Project Memory

- **Conversation** lists this engine's previous conversations; starting resumes the most recent one
- **+ New conversation** starts a fresh conversation
- Project conversations are kept; when you open the Agent panel, the last conversation is shown even before the Agent starts. **Last progress** summarises the latest work, and after reopening the project you can continue from there
- The Agent can propose project memories (client preferences, decisions and reasons, constraints and more); only entries you confirm guide later conversations
- After an update changes the Agent's tools, older conversations may not resume automatically

### Attaching Files, References and Saved Prompts

- **Attach** (or drag and drop onto the message box): add PNG, JPEG, or PDF files to the project folder, up to 15 MB each and 10 per message. Images go to the Agent as they are; if **Image masking (privacy)** is on for the project, some attached images are not sent to the Agent
- **Add reference**: copy or link reference files and folders; the Agent can read their text, PDF, DOCX, XLSX and PPTX content. This text reaches the Agent without personal-data masking, so review sensitive files before linking them
- **Code books** and the **Office library**: stored once and chosen per project in **Project settings**
- **Selections**: select elements in a sketch, a CAD drawing or the 3D model and choose **Ask the Agent about this** to make them a reference for your next message; a reference whose content has changed is marked as out of date
- **Saved prompts**: firm-wide prompt templates; type a message and save it as a prompt, then tap to insert

## Stage Descriptions

| Stage | What the Agent can help with |
|-------|------------------------------|
| Sketch | Organize versions, find missing dimensions, calibrate against known site dimensions; confirm assumptions and the adopted sketch. Before a building proposal, the Agent states what it read on each sketch page |
| CAD | Create mm-scale layers and annotations, export DWG/DXF/PDF, overlay comparison with sketches; check estimated dimensions and layer names. Ask for a drawing set to approve, or for a regulation check |
| Model | Describe a building or work from a photo, adjust parameters, compare variants, go back to an earlier revision. Read the paired Revit or SketchUp model, report architect-added changes, propose versioned modifications or push a level; review versions and affected elements, then approve writes item by item. A SketchUp batch is one undo step; any failure rolls back the entire batch |
| Sheets | List required sheets, export and check each for text overlap, text beyond title block, and simplified Chinese; check title block and sheet numbers |
| Quantities and cost | Sourced quantity take-offs, independent recalculations, and variance reports; check unit price sources and AI-estimated values |
| Render | Describe what must be preserved, site conditions, and design freedom; compare generated views and alignment scores |
| Lighting | Read drawings and fixture schedule, confirm locations and modifiable areas, compare options |

Sketch, CAD and Model have their own work areas; Quantities and cost currently shows guidance only. The Agent can work with files in the project workspace; Revit and SketchUp operations require pairing the plug-in under **Connect Revit / SketchUp and import** in the Model stage and explicit approval.

## Modelling and CAD Drawings

Once the project has a building file (from a sketch reading, a CAD import, a description or a photo), the **Model** stage starts with **Model**: a 3D model built on this computer (walls, door and window openings, slabs, stairs and roofs) that you can orbit and zoom.

- **Parameters**: change storey heights, wall thickness, roof slope or parapet height and grid positions; **Apply** saves a new revision of the building file. On a computer without WebGL, the parameters and exports still work
- **From a description or a photo**: with no sketch or CAD drawing, select **Ask the Agent to create it from a description**; or import a photo in the Sketch stage, mark known edges under **Photo geometry**, and ask the Agent to estimate the form from it
- **Revision history and variants**: preview an earlier revision and **Go back to this revision**, saved as a new revision without deleting later work. Design variants the Agent proposes are listed under **Variants**; choosing one needs your approval
- **Export**: IFC, STEP, Rhino .3dm, DWG 3D, DXF 3D, GLB and STL. In IFC, walls, columns and slabs arrive in Revit and ArchiCAD as editable elements
- **Push to SketchUp and Revit**: the Agent can push one level to SketchUp or Revit, each time after your approval, replacing the previous push of that level
- **CAD drawings**: in the CAD stage, **Import DWG / DXF / IFC** brings in reference drawings; when exporting, choose the **AutoCAD file version**, and a DWG is written beside each DXF. A drawing set the Agent composes can be exported in one click after your approval

See [section 6 of the guide](/en/archigent/guide#section-6).

## Standalone Tools

### Render

1. Open **Render** from Home, or from the Render stage in a project
2. Upload a base image and enter an architectural design prompt
3. Optionally add region masks, painting only the area to modify, with instructions for each region
4. Choose Gemini or OpenAI to generate the render
5. Review the result. Only use **Set as base image** when you want to replace the current canvas image with the result

### Facade Study

1. Open **Facade study** from Home, or from the Render stage's **Facade study** tab
2. Add one existing building view and 2--5 reference example images (PNG, JPEG, or WebP; each up to 20 MiB, max 8192 px per side, total up to 35 MiB)
3. Optionally enter site conditions and design criteria, choose Gemini or OpenAI, and specify 1--3 options
4. Select **Review before send** and verify the images and instructions that will be sent. Gemini uses all references; OpenAI uses only the first two
5. Compare results:

| Alignment score | Label | Usable |
|-----------------|-------|--------|
| 0.35 or above | Valid alternative | Use and save directly |
| 0.25 -- 0.35 | Check the massing | Usable after confirming massing |
| Below 0.25 | Massing changed | Cannot use or save |

### Lighting

1. Load a viewpoint render and open a floor plan PDF (ceiling plan; optionally add a floor plan)
2. For each drawing: crop to the area visible in the render (excluding the title block and legend), set camera position and direction
3. Optionally import a fixture schedule (for multiple drawings, import per drawing; data merges by fixture number). **Look up** can search online for missing data after confirming the brand and model
4. Choose a scene and select **Review and generate**; nothing is sent until you have checked the images and instruction text

The default preserves the render's structure and transfers lighting effects. If the model changes the space so it cannot be aligned, the result is rejected.

**Follow the lighting plan**: select **Calibrate**, drag each suggested box onto the surface its fixture lights, then select **Confirm regions**; generated light is then limited to the regions of enabled fixtures. A result with a missing light or light outside those regions is marked **This result does not match the lighting plan**, and you can **Regenerate** it.

**Compare options**: Use **New copy** to try different configurations; the **Compare** tab shows each option's latest result side by side.

**Region editing**: Select **Use as Base Image** on a result, paint the area to modify, and generate with Gemini. Only the painted area changes.

**Fixture library**: In the **Fixtures** tab, select **Fixture library** to search by brand, model, or type, manually add or edit, and use **Add to project** to assign to a fixture number.

Lighting simulation is a visual result and does not include illuminance values. For illuminance calculations, use DIALux or Relux.

### Sheet Check

Import PDF, PNG, or JPG sheets. PDF text checking runs locally:

- Simplified Chinese characters
- Text overlap
- Text beyond the auto-detected or manually drawn title block

For visual checking, first draw the title block area, select **Review before send**, and confirm the masked image and instructions page by page before sending. Results can be exported as Markdown or CSV.

### Agent Image Tools

The Agent can also directly use project files for Render, Facade study, and Sheet check. Before approving, check every image preview, path, full instructions, and provider. These tools send views as previewed and do not mask the title block; if the view contains private drawing information, decline the request. The chat shows the saved result's thumbnail with **Open the Render stage**.

## Revit / SketchUp Integration

### View Capture

1. Install the corresponding plug-in:
   - SketchUp (macOS/Windows): install the `.rbz` extension
   - Revit 2025/2026 (Windows): extract and run `install.ps1`
   - Desktop builds include installers, accessible via the **Install the plug-in** link
2. In **Control Center** > **Capture from Revit / SketchUp**, select **Connect companion**
3. Paste the endpoint and pairing code shown in the panel into the plug-in
4. Capture the current view in Revit/SketchUp
5. Return to Archigent, check the thumbnail, and choose **Use in canvas** or **Discard**

Pairing is limited to the same computer, the code is valid for five minutes, and remains active for 12 hours after the first capture. Reconnect after restarting Archigent. Do not include the pairing code in screenshots.

### Model Operations

The Agent can read and modify Revit/SketchUp models through a paired plug-in; Revit elements can also be read by category, and schedules can be read. The Agent can also push one level to SketchUp or Revit. Each write requires approval and saves a version beforehand. Agent-created elements are recorded in a tracking ledger; the Agent must report architect-made changes before writing again. A SketchUp batch is one undo step; any failure rolls back the entire batch.

Update the plug-ins after an upgrade: close SketchUp and Revit, choose **Install plug-ins** in Settings, then reopen them. Without this version's plug-ins, full reading, schedules and the 3D push are unavailable.

## Conversation Assistant and References

The **Assistant** (conversation bubble icon in the Render and Lighting workspaces) is for quick design questions and discussing prompts: it only answers and never modifies anything. It references the current main prompt, approved project memories, and uploaded references. No project, ChatGPT sign-in, or Revit is needed; it works with Gemini or OpenAI.

When an answer includes a suggested prompt, select **Apply to prompt** to insert it into the canvas prompt field. The **Quick question** tab in the Agent panel also opens this lightweight assistant.

## Interface Controls

- **Collapse panels**: Use the button next to "Stages" to collapse the stage list; the button at the top right of the Agent panel collapses the Agent panel. The collapsed stage list still shows numbered stage links
- **Agent panel width**: Drag the left edge to resize; double-click to reset to default
- **Project rules**: Add, edit, or remove short instructions; Agent-suggested rules also require approval
- **Project settings**: open **Tools and settings**, then **Project settings**, for rename, design standard, family library path, length units, estimated cost rate per m², title-block region, image masking (privacy), project memory, project backup, code books and the office library
- **Image masking (privacy)**: one setting per project, off by default for new and existing projects; when off, attached reference images and 3D captures go to the Agent as they are. Turn it on in the project settings when title blocks must be masked, then stop and restart the project's Agent
- **Agent controls**: The **sliders** button at the top of the Agent panel, for engine, model, reasoning effort, auto mode, conversation, and Plan first
- **Own windows**: the **Open in its own window** button in the Agent panel's header moves the Agent to a separate window; Quick question can also move with **Open Quick question in its own window**. Each is in one place at a time, and moving back brings an unsent draft along
- **Regulation checks**: the header and the Agent panel show **Regulation checks: on** or **Regulation checks: off** for the project; select it to switch. Results appear in the CAD stage's regulation checklist; it is advisory, and the architect decides applicability and compliance

## Specialized Model

::: tip Coming Soon
A building-domain specialized language model is under development, to improve regulation understanding and professional architectural answers. It will be selectable in model settings once available.
:::
