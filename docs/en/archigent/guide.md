# Archigent architect guide

Contents

- [Quick start](#quick-start)
- [1. First start and providers](#section-1)
- [2. Create a project and use the Agent](#section-2)
- [3. Choose an Agent engine: Codex, Claude Code or Pi](#section-3)
- [4. Approvals, rules, and project settings](#section-4)
- [5. Standalone tools](#section-5)
- [6. ArchiLAW and Revit](#section-6)
- [7. Files and troubleshooting](#section-7)

Use Archigent on the computer where you work. Projects keep the Agent's files separate from Revit and CAD files. Standalone tools can be used without a project. The Agent and image tools may use paid provider services; review what will be sent.

Screenshots show the Traditional Chinese interface with a fictional sample project (示範案：河岸住宅) and no keys. Your screen may differ slightly by version and operating system; use the header 中文 / EN switch to change the language.

![Home: create or open a project, or use a standalone tool](../../archigent/images/01-home.png)

*Home: create or open a project, or use a standalone tool*

<a id="quick-start"></a>

## Quick start

1. Install Archigent (section 1) and open it.
2. In **Settings > Accounts & API**, sign in to ChatGPT or paste an API key (section 1).
3. Check the Agent engine in **Settings > Agent**: Codex is the default; Claude Code and Pi are described in section 3.
4. On **Home**, create a project and open a stage (section 2).
5. Select **Start Agent**, choose a suggested step or type a request, and select **Send**.
6. Read every approval card before you approve it (section 4).

<a id="section-1"></a>

## 1. First start and providers

Open the desktop app, or ask your administrator for the local web address. Use the header language switch for English or Traditional Chinese. Open **Settings**. For a ChatGPT Plus or Pro account, choose **ChatGPT > Continue with ChatGPT**; finish sign-in in the system browser on this same computer and return to the app. Check that Settings says you are signed in. Sign out there when needed. A remote or shared server cannot use this sign-in.

Agent approvals, Agent questions, Autopilot and every other change need the desktop app. The local web server refuses them by default and is read-only for project work. A developer can enable them for development and test previews with `ARCHIGEN_WEB_CONSENT=1`; that gives up the desktop app's protection that no Agent process can ever confirm its own request, so do not use it for project work.

![Settings > Accounts & API: subscription sign-in and API keys](../../archigent/images/03-settings-accounts.png)

*Settings > Accounts & API: subscription sign-in and API keys*

In **Settings > Agent > Provider selection**, choose a text provider and a separate Agent provider. With the default Codex engine, the Agent accepts a ChatGPT plan, an OpenAI API key, or an OpenAI-compatible service that supports Responses; Claude Code and Pi are covered in section 3. Gemini and chat-only compatible services can serve text tasks. For a compatible service, enter its base URL, model, and key, then mark Responses support only if the service actually provides it. For **Render**, **Lighting**, or **Facade study**, enter a Gemini or OpenAI API key in Settings; ChatGPT plan use does not pay for image generation. Desktop keys use the operating system credential service. If that service is unavailable, ask the administrator to configure the server environment.

![Settings > Agent: default engine and providers](../../archigent/images/04-settings-agent.png)

*Settings > Agent: default engine and providers*

### Install the desktop app

Download Archigent from the [Download page](https://pimiya.github.io/aixgood/en/archigent/download.html), or directly from the [latest release](https://github.com/PIMIYA/aixgood/releases/latest). Each release lists `SHA256SUMS.txt` to check the downloaded file.

#### Windows

1. Download `Archigent-Setup-<version>-x64.exe` from the Download page.
2. Run the installer and follow its steps. The Windows installer is not code-signed yet, so Windows SmartScreen may show **Windows protected your PC**. Only for a file you downloaded from the Download page or received from the project team, choose **More info > Run anyway**. If your company blocks the installer, ask your IT administrator.
3. Open **Archigent** from the Start menu.
4. Select **About** in the header and check the version against the release page.

![About: check the installed version](../../archigent/images/02-about.png)

*About: check the installed version*

#### macOS

Download one ZIP from the Download page:

- `Archigent-<version>-arm64-mac.zip` for Apple Silicon Macs.
- `Archigent-<version>-universal-mac.zip` for Apple Silicon or Intel Macs.

1. Double-click the ZIP to extract **Archigent.app**.
2. Move **Archigent.app** to Applications.
3. Open the app. It is signed and notarized by Apple; on first open macOS asks whether to open an app downloaded from the internet. Choose **Open**.
4. Select **About** in the header and check the version against the release page.

Upgrading from ArchiGen Studio: the app is now named Archigent. Projects, settings and saved keys stay where they were
and appear in Archigent. On a Mac, quit the old app and delete **ArchiGen Studio.app** from Applications after
installing **Archigent.app**. On Windows, the installer replaces the old version. Reinstall the SketchUp and Revit
plug-ins from the app so their menus also show Archigent; pairing keeps working with the older plug-ins until then.

### Save keys and choose models

1. Open **Settings** in the upper-right corner and choose **Accounts & API**.
2. Under **Google Gemini** and/or **OpenAI**, paste your own API key.
3. Select **Save**. The desktop app stores the key using your operating system credential service; it is not bundled into the app or shown back to you.
4. Reopen Settings and confirm the key is marked as saved.

#### Providers and engines at a glance

Archigent uses AI services in three places: **text features** (the assistant, prompt help), the project **Agent**, and **image generation** (Render, Lighting, Facade study). Each service is either a **subscription sign-in** (ChatGPT, Claude) or an **API key** billed per use by that provider. The Agent runs on one of three engines (section 3); the table shows which provider works where.

| Provider | How you connect | Text features | Agent: Codex | Agent: Pi | Agent: Claude Code | Images |
| --- | --- | --- | --- | --- | --- | --- |
| ChatGPT Plus or Pro | Subscription sign-in: Accounts & API > ChatGPT | Yes | Yes | Yes | No | No |
| Claude subscription (personal, e.g. Pro or Max) | Subscription sign-in: Accounts & API > Claude Code > Sign in with Claude | No | No | No | Yes (preview) | No |
| Claude Console | API billing: Accounts & API > Claude Code > Claude Console sign-in | No | No | No | Yes (preview) | No |
| OpenAI | API key: Accounts & API > OpenAI | Yes | Yes | Yes | No | Yes |
| Google Gemini | API key: Accounts & API > Google Gemini | Yes | No | Yes | No | Yes |
| Anthropic (Claude models) | API key: Accounts & API > Pi provider API keys | No | No | Yes | No | No |
| xAI (Grok) | API key: Pi provider API keys | No | No | Yes | No | No |
| Kimi (Moonshot) | API key: Pi provider API keys | No | No | Yes | No | No |
| OpenRouter | API key: Pi provider API keys | No | No | Yes | No | No |
| OpenAI-compatible endpoint | Base URL, model, optional key: Accounts & API | Yes | Only with the Responses API | Yes | No | No |

Things to know

- **Subscriptions do not pay for images or API use.** A ChatGPT or Claude subscription runs the Agent, but Render, Lighting and Facade study always need a Gemini or OpenAI API key.
- **A Claude subscription works only through the Claude Code engine.** You install the official Claude Code yourself and sign in from Archigent; Archigent never sees your Claude password or tokens. Team and Enterprise Claude accounts are not accepted; use Claude Console (API billing) or Pi with an Anthropic key instead. Claude Code is not available on Windows yet, and it is a preview in this version (section 3).
- **Pi with an API key** can use Anthropic (Claude models), Google Gemini, xAI, Kimi, OpenRouter, OpenAI or a compatible endpoint, each billed by that provider. Anthropic, xAI, Kimi and OpenRouter keys go in **Pi provider API keys** (desktop app; stored with the operating system's credential service); Gemini and OpenAI keys use their own fields. In **Settings > Agent**, choose the **Pi provider** and **Pi model**; only providers you have signed in to or saved a key for are listed. The models offered per provider: Anthropic claude-sonnet-4-5, claude-opus-4-6; Gemini gemini-3.1-pro-preview, gemini-2.5-flash; xAI grok-4.7; Kimi kimi-k3.1-pro; OpenRouter openai/gpt-5.6-terra, google/gemini-3.1-pro-preview; OpenAI gpt-5.6-terra, gpt-5.6-sol, gpt-6-sol; ChatGPT plan gpt-5.6-terra, gpt-5.6-sol.
- **Codex** accepts only the ChatGPT plan, an OpenAI key or a compatible endpoint that supports the Responses API. Providers marked **— Pi** in the provider list need the Pi engine.
- GitHub Copilot is not available.

#### Text and Agent providers

In **Settings > Agent**, **Default engine** chooses Codex (ChatGPT plan or OpenAI), Pi (several API providers) or Claude Code (a Claude subscription through the official Claude Code installed on this computer). Under **Provider selection**, choose the provider for text features and for the Agent separately. Text features support **Use your ChatGPT plan**, OpenAI key, Gemini key and an OpenAI-compatible endpoint. The Agent supports the ChatGPT plan, OpenAI key and compatible endpoints that support the Responses API. Sign in in the ChatGPT section first to use the plan. Gemini and chat-only endpoints cannot run the Agent. For a compatible endpoint, enter the base URL and model, then optionally an API key. The key field shows **Saved key** without revealing the key; use **Replace** or **Clear key** and Save. The URL must use HTTPS, except HTTP to a literal loopback address such as `127.0.0.1`. Image generation still uses the Gemini or OpenAI settings below.

#### Gemini models

The image-model list in **Settings > Images & drawings** is fetched from your Gemini account when Settings opens. Select **Refresh models** to retrieve the latest available models. A fallback list does not guarantee that a model is enabled for your account, region, or API key.

<a id="section-2"></a>

## 2. Create a project and use the Agent

### Create and open a project

1. On **Home**, type a project name under **Project name** and select **Create project**. Existing projects are listed below; select one to open it.
2. The project opens on its first stage. The left column lists the seven stages (Sketch, CAD, Model, Sheets, Quantities and cost, Render, Lighting). A stage status is only a guide; you can open any stage at any time.
3. The centre shows the stage's files or tool. The right column is the **Agent panel**, with the tabs **Agent** and **Quick question**.
4. To rename a project, select **Rename** under it on Home, or in **Project settings**, then **Save name**. Stored files and folders are not affected. If the title block uses a short display name, it keeps showing that name; choose **Use new name on title blocks** to change it as well.

![Project workbench: stages on the left, the current stage in the centre, the Agent panel on the right](../../archigent/images/05-project-workbench.png)

*Project workbench: stages on the left, the current stage in the centre, the Agent panel on the right*

### Run the Agent

1. Check the engine and account at the top of the Agent panel (for example `CODEX · CHATGPT：已登入`). To use another engine, see section 3.
2. Select **Start Agent**. On first use the engine is downloaded and verified; wait for the progress indicator. While it starts, the panel shows the current step and the time elapsed (for example **Starting the Agent: opening the conversation**); **Cancel start** stops it.
3. Select one of the **Suggested steps** to put a request in the message box, or type your own. Suggestions never send by themselves. Edit the text, then select **Send**.
4. Watch the plan and the **Activity log**. When the Agent needs your decision, an approval card or a question appears in the panel (see section 4).
5. **Interrupt** stops the current turn; **Stop** ends the Agent session. The Agent also stops by itself after 15 minutes without activity.

Every turn, the Agent receives the current stage's guidance, your project rules and the project settings.

The message box stays at the bottom of the Agent panel while the transcript scrolls above it. **Tools and settings** starts collapsed and contains sections for model connections, suggested steps, saved prompts and project rules. When you open the Agent panel, the last conversation is shown even before the Agent starts. During a conversation, **Project conversations** and **Last progress** fold into one line; select it to open them. Dismiss the compact last-progress card after reading it and reopen **Last progress** whenever needed. The panel remembers which sections you open.

### While the Agent works

- **Status line:** the bottom of the message list shows what the Agent is doing now, in the same words as the Activity log (for example **Now: Run command: ...**), with the elapsed time. While approvals or questions wait for you, it shows **Waiting for you** and their number. With no update for over 60 seconds, the panel says the step may be stalled; choose **Keep waiting** or **Interrupt**.
- **Write the next message:** you can type while the Agent works and choose **Send after this turn**. The message appears under **Waiting messages** and is sent when the current turn ends, only into the conversation it was written in. **Send now** stops the current turn and sends the waiting messages at once; **Remove** takes one out.
- After **Stop**, waiting messages are not sent. They stay under **Kept after the Agent stopped**; use **Put back in the message box** to send one later. Attachments of such a message must be attached again.

### Agent controls

Select the sliders button (**Agent controls**) at the top of the Agent panel to show these controls:

- **Agent engine**: the engine this project uses (change it in Settings, see section 3).
- **Model** and **Reasoning effort**: available after the Agent starts. A compatible endpoint fixes the model. For Codex and Pi, the model menu asks your account which models are available now; **Check models** asks again. A newer model that this version's engine does not support yet is shown disabled (**On your account, needs an Archigent update**). For Claude Code, after the first turn the aliases show the model they resolve to, for example `sonnet (<model name>)`.
- **Auto mode**: **Ask every time** (default); **Auto: low risk** approves creating and editing the Agent's own Revit and SketchUp elements without a card; **Auto: full** also approves exports and project rules. With these two levels, custom C# or Ruby, ArchiLAW queries, paid image generation, deletion and Codex commands outside its sandbox always ask, and at most 20 actions per turn are approved automatically; and each appears in the activity log as *Auto-approved*. **Autopilot** (after the Agent starts) asks you to confirm a duration, a paid image budget and a per-turn limit first; it also allows deleting the Agent's own Revit or SketchUp elements, read-only ArchiLAW lookups and paid images within the budget. C# or Ruby code, permission requests and questions still ask. **Stop Autopilot** ends it.
- **Plan first**: the Agent proposes a plan without changing anything; select **Run the plan** to carry it out.
- **Conversation**: earlier conversations of this engine (the most recent one continues when the Agent starts) and **+ New conversation**. An older conversation started with earlier tools shows a notice to start a new one.

### Attach files, saved prompts and notifications

- **Attach** (or drop files on the message box) adds PNG, JPEG or PDF files, up to 15 MB each and 10 per message, to the project folder. Images go to the Agent as they are, and each send is recorded. If **Image masking (privacy)** is on for the project (section 4), some attached images are saved in the project folder but not sent to the Agent; captures of the 3D view are still sent. PDFs are referred to by name only.
- **Reference files:** choose **Add reference** beside the message box. Choose **Copy** or **Link**, then **Choose file** or **Choose folder**, check the name and size under **Review selection**, and confirm with **Copy into project** or **Link on this machine**. Linked items are listed under **Linked references**; when one is moved or changed, choose **Relink**. The Agent can read plain UTF-8 text, PDF page text, and text extracted from DOCX, XLSX and PPTX files in those folders; a single DOCX, XLSX or PPTX file cannot be added on its own yet, so add the folder that holds it. This reference text and search excerpts are sent to the Agent without personal-data masking, regardless of the image-masking setting (user-approved privacy decision, 2026-11-24). Review sensitive reference files before linking them; image reads still follow the project image-masking setting.
- **Code books and office library:** in **Project settings**, **Code books** are stored once in the app library, and each project chooses with **Use in this project** which books the Agent may read. The **Office library** works the same way: add files with **Add office file**, then turn on **Use office library** for each project that should use it.
- **Saved prompts** are shared by the whole office: type a message and choose **Save message as prompt**; click a prompt to insert it.
- **Settings > General > Notifications** shows a desktop notification when the Agent finishes or needs approval while Archigent is in the background. It never includes message content.

![Agent panel with Agent controls open: engine, model, reasoning effort, auto mode, conversation, Plan first and project rules](../../archigent/images/06-agent-panel.png)

*Agent panel with Agent controls open: engine, model, reasoning effort, auto mode, conversation, Plan first and project rules*

### Selections as Agent references

What you select in a sketch, a CAD drawing or the 3D model can be the subject of your next message:

1. Choose **Select** (in the Sketch stage it is a tab under **Manual adjustments**), then click elements; Shift-drag to box-select a region.
2. Check the selection line (for example **Selected: wall, door (1F)**), then choose **Ask the Agent about this**.
3. The selection appears under **References for the next message** above the message box, at most 10 per message. Select a reference to show it in its view again, or remove it.
4. If the sketch, drawing or building changes before you send, the reference is marked **out of date**. The Agent confirms with you before acting on it; select the current elements again to replace it.

### Agent and Quick question in their own windows

- The **Open in its own window** button in the Agent panel's header moves the Agent to a separate window, for example on a second screen. The Agent is in one place at a time: the main window then shows **Show the Agent window**. Close the Agent window to bring the panel back to the main window; an unsent draft comes along. If something cannot be carried (for example text typed outside the message box or an unsaved rule), the panel lists it and offers **Move anyway** or **Stay here**.
- **Quick question** can also move out: choose **Open Quick question in its own window**. Its window shows its own state and the Agent's (for example **Agent · Needs you**) and **Show the Agent** when something waits for you.
- On a smaller screen the side panel's message area stays small; move the Agent to its own window for more room.

![The Agent in its own window beside the main window: the status line under the messages and one message under Waiting messages](../../archigent/images/18-agent-window.png)

*The Agent in its own window beside the main window: the status line under the messages and one message under Waiting messages*

### Project conversations and memory

- Project conversations are kept. Open **Project conversations** to read an earlier one (**Full transcript**), or choose **Continue previous work** after reopening the project.
- **Last progress** summarises the latest work: the last goal, what is done, exports, open questions, unconfirmed assumptions, pending approvals and a suggested next step.
- The Agent can propose project memories (client preferences, decisions and reasons, constraints, style, regulation context). A card asks **Save these project memories?**; only entries you confirm guide later conversations. Review, add or delete them under **Project memory** in **Project settings**.

### Arrange the workspace

To give the centre more room, collapse the stage list with the button beside **Stages** and the Agent panel with the button at its top right. The collapsed stage rail keeps numbered links to every stage. The Agent keeps working while collapsed; when it waits for your approval, the collapsed rail shows the count and a notice appears. Drag the Agent panel's left edge to make it wider or narrower (double-click the edge to reset). The app remembers these choices. **Settings > General > Appearance** switches between **Match system**, **Light**, and **Dark**.

### What to ask in each stage

| Stage | What to ask and check |
| --- | --- |
| Sketch | Inventory versions, find missing dimensions, calibrate against known site dimensions; confirm assumptions and the chosen sketch. Before a building proposal, the Agent states what it read on each sketch page, and the proposal card lists the images it was given. |
| CAD | Draft millimetre-scale layers and dimensions, export DWG/DXF and PDF, compare against sketch; review inferred dimensions and layer names. Ask for a drawing set to approve, or for a regulation check. |
| Model | Describe a building or work from a photo, adjust parameters, compare variants, go back to an earlier revision (section 6). Read the paired Revit or SketchUp model, report the architect's intervening edits, propose a versioned change or push a level; approve each write only after checking revision and affected elements. In SketchUp a batch is one undo step and is undone completely on any failure. |
| Sheets | List required sheets, export and check every sheet for overlaps, text outside the frame, and Simplified characters; review title blocks and numbering. |
| Quantities and cost | Request quantities with source references, independent recomputation and a difference report; check each unit-price source and flagged AI estimates. |
| Render | State what must stay, site conditions, and design freedom; compare the generated view and alignment score. |
| Lighting | Read the plan and fixture schedule, review positions and editable regions, compare schemes. |

Sketch, CAD and Model have their own work areas; Quantities and cost currently shows guidance only. The Agent can work in its project workspace; Revit and SketchUp work needs a paired plug-in (pair it under **Connect Revit / SketchUp and import** in the Model stage) and explicit approvals. CAD export and cost conclusions require architect review.

<a id="section-3"></a>

## 3. Choose an Agent engine: Codex, Claude Code or Pi

The project Agent can run on one of three engines. All three use the same Archigent tools (project files, sketch and CAD tools, ArchiLAW, Revit and SketchUp), the same approval cards and the same project rules. All three can run scripts and create, edit or rename workspace files inside the same operating-system sandbox: Codex with its own tools, Claude Code and Pi with the Archigent tools workspace_run and workspace_write. They differ in which accounts they can use, how they are installed and how they are protected.

|  | Codex (default) | Claude Code | Pi |
| --- | --- | --- | --- |
| Accounts | ChatGPT plan, OpenAI API key, OpenAI-compatible endpoint with the Responses API | Your own Claude subscription, or Claude Console (API billing) | ChatGPT plan, OpenAI, Anthropic (Claude models, API billing), Google Gemini, xAI, Kimi, OpenRouter, compatible endpoint |
| Installation | Downloaded and verified automatically on first start | You install the official Claude Code yourself (version 2.1.319 or later in 2.1) | Downloaded and verified automatically on first use (about 25 MB) |
| Tools | Archigent tools, plus its own commands and file edits in its sandbox, without a card; a command outside the sandbox always asks | Archigent tools, including workspace_run (scripts) and workspace_write (create, replace or rename files) in the Codex sandbox, without a card; its own terminal, file and web tools are turned off | Archigent tools, including workspace_run and workspace_write in the Codex sandbox, without a card |
| Protection | Operating-system sandbox, no network for commands | Restricted tool set; no operating-system sandbox | Runs inside the same sandbox as Codex |
| macOS | Yes | Preview | Yes |
| Windows | Yes; full protection after the one-time security setup | Not available yet | Only after the one-time security setup |
| Models | Checked with your account after start | sonnet (default), opus, fable; after the first turn each shows the model it resolves to | A fixed list per provider, chosen in Settings |

Which one to use: start with **Codex** if you have a ChatGPT Plus or Pro plan or an OpenAI key. Use **Claude Code** if you have a personal Claude subscription and work on a Mac; it is a preview (see below). Use **Pi** for an Anthropic, Gemini, xAI, Kimi or OpenRouter API key. A Claude subscription is used only through Claude Code; Pi with Anthropic is billed per API use. GitHub Copilot is not available.

### Switch the engine

![Settings > Agent: the default engine, the current project's engine, and the Pi provider and model](../../archigent/images/14-engine-settings.png)

*Settings > Agent: the default engine, the current project's engine, and the Pi provider and model*

There are two levels. **Default engine** applies to every project that has no choice of its own. **This project** (shown only while a project is open) overrides the default for that project.

1. Open a project if you want to change only that project, then select **Settings** in the header and choose **Agent**.
2. Under **Agent engine**, choose **Default engine**, or **This project**. Choose **Use the app default** to remove a project's own choice.
3. The choice is saved immediately; there is no Save button. It takes effect the next time the Agent starts.
4. To change **This project**, first select **Stop** in that project's Agent panel. The selection is locked while that project's Agent is running. The default engine can be changed at any time; a running Agent keeps its engine until it is stopped.
5. Changing a project's engine resets that project's **Model** and **Reasoning effort** to their defaults.
6. Select **Start Agent**. Check the engine name at the top of the Agent panel (for example `CODEX · CHATGPT：已登入`, `CLAUDE CODE · 訂閱已連線` or `PI · ANTHROPIC API 金鑰 · CLAUDE-SONNET-4-5`).

An engine that cannot run on this computer is shown but cannot be chosen: Claude Code shows **Setup required** until it is installed and signed in; Pi shows **unavailable on this device** when this computer cannot run it.

### Conversations when you switch

Each engine keeps its own conversations. Switching does not convert or delete them: conversations made with Codex appear again when you switch back to Codex. When the Agent starts, it continues the engine's most recent conversation; choose **+ New conversation** in the Agent controls to start fresh. After 15 minutes without activity the Agent stops by itself; start it again to continue.

### Set up Codex

1. Open **Settings > Accounts & API**. For a ChatGPT plan, select **Continue with ChatGPT** under **ChatGPT**, finish sign-in in the browser on this computer, and return to Archigent. For an OpenAI key, paste it under **OpenAI**.
2. In **Settings > Agent**, set **Codex / Pi provider** to **Use your ChatGPT plan**, **OpenAI API key** or **OpenAI-compatible endpoint**. A compatible endpoint can be chosen only when **Supports the Responses API** is ticked in Accounts & API.
3. Select **Start Agent**. The first start downloads and verifies Codex (**Downloading Agent runtime**, then **Verifying Agent runtime**).

If the panel says **Sign in with ChatGPT in Settings to use this agent provider**, use **Open Settings** and sign in. The Anthropic, Gemini, xAI, Kimi and OpenRouter choices in the provider list are marked **— Pi** and work only with the Pi engine; with Codex the Agent does not start.

### Set up Claude Code

Claude Code is a preview in this version: signed-in use in the installed desktop app has not been fully verified yet. If something does not work, switch the project back to Codex and report the problem with the steps you took.

![Settings > Accounts & API: the Claude Code card before installation](../../archigent/images/15-claude-code-account.png)

*Settings > Accounts & API: the Claude Code card before installation*

1. Install the official Claude Code on this computer (**Official installation instructions** opens Anthropic's setup page). Archigent does not install or change it. Version 2.1.319 or later in the 2.1 series is required; an older version shows **Update official Claude Code**.
2. In **Settings > Accounts & API**, under **Claude Code · Subscription**, select **Sign in with Claude** for your subscription, or **Claude Console sign-in (API billing)** for API billing. Complete the official sign-in in the browser, then return to Archigent. The card shows **Subscription connected** or **Claude Console connected · API billing, not subscription**. Archigent keeps its own Claude Code settings folder, so sign in here even if you already use Claude Code in a terminal.
3. In **Settings > Agent**, choose **Claude Code · Subscription** as the default or for this project, then start the Agent. Choose the model (sonnet, opus or fable) and the reasoning effort after it starts.

Sign-in and credentials stay with Claude Code; Archigent never reads them. Stop every Claude Code Agent before signing in, signing out or switching between subscription and API billing. If your company manages Claude Code with policies, the engine is turned off to protect the project (**Managed Claude policies were detected**). Claude Code is not available on Windows yet; Claude models remain available there through Pi with an Anthropic API key.

### Set up Pi

1. Add the account Pi will use. ChatGPT plan: sign in under **Settings > Accounts & API > ChatGPT**. OpenAI or Gemini: paste the key in its existing field. Anthropic, xAI, Kimi or OpenRouter: in the desktop app, enter the key under **Pi provider API keys**; it is stored with the operating system's credential service.
2. In **Settings > Agent**, choose **Pi · Multiple providers** as the default or for this project.
3. Choose the **Pi provider** and **Pi model**. Only providers you have signed in to or saved a key for are listed. **Use the configured Agent provider** follows the **Codex / Pi provider** setting; **Use the provider default** takes the first model of that provider. These two settings apply to every project and are used the next time the Agent starts.
4. Select **Start Agent**. The first use downloads and verifies Pi (about 25 MB). Reasoning effort (low, medium, high) is offered only for models that support it.

On Windows, Pi becomes available after the one-time security setup (see "Windows notes" below). If the Agent does not start, check that the chosen Pi provider shows **API key configured**, or choose another provider.

### Windows notes

Codex runs on Windows after you either complete the one-time security setup or accept limited protection (**Windows Agent protection is limited** card, **I understand the risks — continue**). For full protection, open **Settings > Integrations & security**, select **Set up or repair security** and approve the administrator prompt. When it is verified, the elevated sandbox and Pi become available, and one project Agent can run at a time on that computer. Claude Code is not offered on Windows yet.

### Engine troubleshooting

| Symptom | What to do |
| --- | --- |
| The engine choice is greyed out | Claude Code: install it, sign in, and check its version. Pi on Windows: complete the security setup. |
| **Could not save the engine choice** | Stop this project's Agent, then choose again. |
| The Agent does not start after choosing Anthropic, Gemini, xAI, Kimi or OpenRouter | These providers work only with Pi; switch the engine to Pi. |
| Claude Code shows **Not signed in** or **A personal Claude subscription sign-in is required** | Sign in again under Accounts & API with a personal subscription, or choose Claude Console for API billing. |
| The model list is empty | Models are listed after the Agent starts. |
| A model is listed but cannot be chosen | It is marked **On your account, needs an Archigent update**: this version's engine does not support it yet. Choose another model. |
| An older conversation shows a notice about earlier tools | Start a new conversation to use the tools added since then. |

<a id="section-4"></a>

## 4. Approvals, rules, and project settings

An approval card shows the proposed command, file change, external lookup, or model action. Read its exact arguments and affected files, then choose **Approve** or **Decline**. Decline and ask for a narrower action if anything is unclear. An ArchiLAW lookup shows its query or document ID. A Revit code run must show the full C# source and hash. Broad permission grants cannot be accepted through a single action card. Do not approve sending client names, contact details, or case details to an external service.

A card you have not decided on can end by itself. It then says why: **The Agent turn ended before you decided** or **The Agent stopped waiting for this request before you decided**. Nothing was run or changed; ask the Agent to request it again.

In **Project rules**, add, edit, or remove short directives; save edits to existing rules. An Agent-proposed rule needs your approval before it is stored. Open **Tools and settings**, then **Project settings**, for:

- **Rename**, the optional **Design standard**, **Family library path (optional)**, **Length units** and the **Estimated cost rate per m²** used by the variant comparison (leave it blank to show no cost).
- **Title-block region**, as percentages of the sheet width and height.
- **Image masking (privacy)**: one setting per project, off by default for new and existing projects. When off, attached reference images and 3D captures go to the Agent as they are. When on, images are checked and masked before the Agent sees them (title blocks on drawings, people and number plates on photos). After changing it, stop and restart the project's Agent. Each change and each send is recorded in the local audit file. If you turn masking on and then continue an earlier conversation, images sent unmasked in that conversation may be sent again.
- **Project memory**, **Project backup** (**Save backup ZIP** saves project files, conversations and database records, without Codex runtime files), **Code books** and the **Office library**.

File paths on your computer are masked as `[path]` in content read from Revit, SketchUp, CAD and IFC files and in Sheet check results sent to the Agent.

![Project settings](../../archigent/images/07-project-settings.png)

*Project settings*

<a id="section-5"></a>

## 5. Standalone tools

### Render an image

1. From Home, open **Render**, or select a project's **Render** stage, then upload a base image.
2. Enter the overall architectural prompt.
3. Optionally add regions, paint only the areas to edit, and give each region a specific instruction.
4. Choose Gemini or OpenAI as the provider.
5. Select **Generate Render**.
6. Review the result. Use **Use as Base Image** only when you want the result to replace the current canvas image.

![Render with a base image on the canvas; Capture from Revit](../../archigent/images/08-render.png)

*Render with a base image on the canvas; Capture from Revit / SketchUp is in the Control Center*

### Study a facade

1. From Home, open **Facade study**. In a project, open the **Render** stage and select the **Facade study** tab.
2. Add one view of the existing building and 2 to 5 reference project images. Images must be PNG, JPEG or WebP, at most 20 MiB each, 8192 pixels per side, and 35 MiB combined.
3. Optionally enter site conditions and a design standard. Choose Gemini or OpenAI and 1 to 3 alternatives.
4. Select **Review before send**. Check the exact images and instruction. Gemini uses all references; OpenAI uses the first two and tells you how many others are omitted. Press **Send** to start generation with the provider API key.
5. Compare each result with the base view. Scores of 0.35 or higher are **Valid alternative**. Scores from 0.25 to below 0.35 show **Check the massing**: review the camera, massing, storeys and openings, then click **I confirm the massing for use and saving** to allow saving and **Use as base image in Render**. The warning label stays after confirmation. Scores below 0.25 show **Massing changed** and cannot be used or saved. In a project, valid alternatives are saved to its local timeline automatically; results marked **Check the massing** are saved only after your confirmation.

![Facade study with an existing view and two references chosen](../../archigent/images/13-facade-study.png)

*Facade study with an existing view and two references chosen*

### Develop a lighting scheme

1. From Home, open **Standalone tools > Lighting**, or choose **Lighting** in a project workbench, then load the viewpoint render into the canvas.
2. Open the drawing set PDF. Choose the ceiling plan (天花) and, if the space has floor lamps or wall lights, the floor plan (地坪).
3. In the **Plan** tab, for each sheet: drag a crop around the area the render shows, leaving out the title block and legend, select **Confirm crop**, then switch to **Camera**, click where the camera stands and drag towards where it looks. Use the same position on both sheets.
4. Optionally import the fixture schedule (燈具表). If it spans several sheets, import each one; rows are combined by code. It is read on this computer only. Check the brand and model columns; **Look up** searches the web for missing data after you confirm the exact brand/model pairs, and saves the result for later projects.
5. Choose the scene and, optionally, add notes.
6. Select **Review and generate**. Check the images and the instruction text, then select **Send**. Nothing is sent before that.

![Lighting: schemes and the six steps from viewpoint render to scene](../../archigent/images/09-lighting.png)

*Lighting: schemes and the six steps from viewpoint render to scene*

By default the result preserves the structure of your render and transfers the lighting from the AI image (**Settings > Images & drawings > Lighting > Output: Lighting transfer**). If the model changed the space too much to match your render, the result is rejected and your render is unchanged; generate again. The other option, *AI image*, shows the model's image as is and warns when the space changed.

Keep the light to the plan's fixtures:

1. With the render loaded, select **Calibrate** (also offered on a result). Under **Calibrate fixture light regions**, drag each suggested box onto the surface its plan fixture lights and drag a corner to resize it.
2. If the view looks through glazing into an interior, mark each opening with **Add glazing opening**, or choose **No interior visible**. A scheme cannot be sent until this is confirmed.
3. Select **Confirm regions**. Generated light is then limited to the regions of enabled fixtures. Remove painted region edits first; the two cannot be combined.
4. A result with a missing light, or light outside those regions, is marked **This result does not match the lighting plan** and is shown as a preview only. Select **Regenerate** to try again. Without calibration, the panel says light positions cannot be guaranteed to match the plan.

![Lighting: Calibrate fixture light regions with one suggested box per fixture on a synthetic render](../../archigent/images/19-lighting-calibration.png)

*Lighting: Calibrate fixture light regions with one suggested box per fixture on a synthetic render*

Compare lighting schemes:
1. After the crop is confirmed and the camera is aimed, the fixtures in view are placed on the plan automatically. The panel shows how many; labels whose fixture variant is unclear are counted so you can add them yourself.
2. In the **Plan** tab, choose **Fixtures** to move, add (pick the code first), disable or delete markers. Changing the view moves the automatic markers until you edit one.
3. Use **New copy** in the scheme control to try another arrangement, then generate each scheme. The **Compare** tab shows the latest result of every scheme side by side.

Change the lighting in one area: select **Use as Base Image** on a result, paint a region on the **Render** tab, write what should change in the **Region edits** step, and generate with Gemini. Only the painted area changes; OpenAI lighting region edits are refused before sending. To let the AI draw fixture bodies (for example track spotlights) in a painted area, turn on **Settings > Images & drawings > Lighting > Show fixture bodies in painted regions** and set that region to **Fixture body**.

Fixture library: in the **Fixtures** tab choose **Fixture library** to search by brand, model or type, add or edit fixtures by hand, look one up online, or assign it to a fixture code with **Add to project**.

The result is a visual simulation, not a lighting calculation (no lux values). Use DIALux or Relux for calculations. Daylight already in the render (sun patches) stays faintly visible after a night transfer; a render without direct sunlight works best.

### Ask the Agent to render or check workspace files

For files already in the project workspace, ask the Agent to render a PNG/JPEG view, study a facade
with 2–5 reference images and 1–3 alternatives, or check PDF sheets locally. Image tools use Gemini
by default; you can ask for OpenAI (facade studies allow only two references with OpenAI). Agent
image tools use server-configured keys or desktop keys, not browser-only personal overrides.

Before approving, inspect every image preview, its path and dimensions, the full instruction,
provider/model and number of paid outputs. These tools send views as shown without masking title
blocks; decline if a view exposes private drawing information. PDFs cannot be sent through render
or facade tools. If a source changes while you review, request a new review. Declining makes no
provider request and saves no result.

The chat shows the saved result's thumbnail with **Open the Render stage**; the image is in the Render stage's Timeline. Results appear under `renders/` or `facade/` with an alignment score. At 0.35 or above the level is
`valid`; 0.25 to below 0.35 means `check` (check the massing); below 0.25 means `changed` (massing
changed), and the saved filename includes `massing-changed`. Review the building geometry before
using the image. Lighting is not an Agent tool: its UI needs plan crops and a camera drawn on the plan.

Agent `sheet_check` reads PDFs locally for Simplified characters, overlapping text and text outside
the detected frame. It has no AI visual check and does not automatically complete a stage. Pages
without a text layer or detected frame need manual review in Sheet check.

### Check sheets

**Sheet check:** Import PDF, PNG, or JPG sheets. PDF text checks run locally for Simplified Chinese, overlapping text, and text outside the detected or manually drawn frame. Image-only pages have no local text check. Export findings as Markdown or CSV. For an optional visual check, draw the title-block region, select **Review before send**, inspect each masked page and instruction, then confirm the send. In a project, use the unmasked switch only after reviewing what it reveals. A Sheet check does not automatically mark the stage done.

![Sheet check with a sample PDF: pages, frame tools and findings](../../archigent/images/10-sheet-check.png)

*Sheet check with a sample PDF: pages, frame tools and findings*

<a id="section-6"></a>

## 6. ArchiLAW and Revit

For regulation research, enter the administrator's HTTPS MCP URL under **Settings > Integrations & security > ArchiLAW**, save it, and select **Connect**. Sign in with your own invited account on this computer. After the status shows connected, restart the Agent and ask a question. Inspect the exact proposed query and optional jurisdiction or document ID before approval; remove personal and case details. Check the cited sources in the answer. **Disconnect** removes local credentials; a blank saved URL disables the endpoint.

![Settings > Integrations & security: ArchiLAW connection](../../archigent/images/12-settings-integrations.png)

*Settings > Integrations & security: ArchiLAW connection*

**Regulation checks:** the header and the Agent panel show **Regulation checks: on** or **Regulation checks: off** for the project; select it to switch. When it is off, the Agent does not check regulations unless you ask (for example "check regulations"). **Check regulations now** starts a check in the CAD stage. The results appear in the CAD stage under **Regulation checklist**, with citations; **Export checklist report** saves them as a report. The checklist is advisory: geometric estimates are not approved statutory quantities, and the architect decides applicability and compliance.

For a viewport image, install the matching Revit or SketchUp companion, open **Capture from Revit / SketchUp > Connect companion**, and enter the local endpoint and temporary token in the companion. Capture the current view in the host app. In Archigent, inspect the thumbnail and choose **Use in canvas** or **Discard**; capture never replaces the canvas automatically. Keep the pairing token out of screenshots. Revit model pairing for Agent actions is separate from viewport capture. An administrator must install the Revit 2025/2026 add-in and pair the selected project. Revit writes save a version and use a ledger of Agent-created elements; architect edits must be reported before another write. The bridge has not yet been verified in Revit on Windows. See companion setup and the Revit protocol.

![Model stage: Revit and SketchUp model bridges before pairing. After you pair, the endpoint and token appear here; keep them out of screenshots.](../../archigent/images/11-model-pairing.png)

*Model stage: Revit and SketchUp model bridges before pairing. After you pair, the endpoint and token appear here; keep them out of screenshots.*

**The paired SketchUp folder.** While SketchUp is paired, the Archigent bridge in SketchUp keeps the project's output
folder open, so that every export copy comes from that folder and nowhere else.

- **Windows:** while SketchUp is paired, Windows will not let you rename or move this project folder. File Explorer only
  says it is in use by another program; that program is SketchUp, holding it for the Archigent bridge. Unpair first:
  **Extensions > Archigent > Disconnect Archigent model bridge**, or quit SketchUp.
- If a sync client (OneDrive, Dropbox, Google Drive) is holding the folder when you pair, SketchUp refuses the pairing
  and names the folder. Wait for the sync to finish or pause the sync client, then choose **Connect to Archigent** again.
- **macOS:** the folder is not locked. If it is renamed, moved or replaced while paired, export copies stop (listed as
  not copied) until you pair SketchUp again.

### Import CAD, DWG and IFC references

In the **CAD** stage, **Import DWG / DXF / IFC** brings in a reference drawing or model before a building revision exists:

- **DWG** up to 10 MB (AutoCAD R12 to 2018 and later) is converted on this computer; nothing is uploaded. **DXF** (ASCII) and **IFC** up to 25 MB each.
- For DWG and DXF, choose the drawing units and whether it is a 2D plan or 3D geometry; IFC carries its own units and is always 3D.
- The original file stays in the project's private folder; **Download source** returns it unchanged.
- An IFC file with syntax errors is not imported directly. Choose **Import anyway (geometry may be wrong)** only if you accept that; the Agent is warned the same way.

What the Agent can read, on a page you approve each time:

- **DWG and DXF:** lines, polylines with arcs, circles, hatches, dimensions with their text, text and notes, attributes, tables, and blocks with their real names (dynamic blocks under their definition name, mirrored blocks included), on their real layers. The Agent uses layer names, block names and text to tell walls, doors, windows, columns, rooms and notes apart, and says when it is guessing.
- **IFC:** each element with its class (IfcWall, IfcDoor, IfcSpace, ...), name, storey, and property sets, plus its 3D shape.
- **Title blocks** are recognised and held back. If the Agent needs the sheet title, number or scale, it asks and gives a reason on the approval card; you decide.
- Phone numbers, ID numbers and email addresses in text are masked. Dimensions, levels, scales, lot numbers and sheet numbers are kept, because the work needs them.
- AutoCAD fields (automatic text such as a sheet number) and some table cells may be missing from DWG. 3D solids (ACIS) cannot be read here; open such files in SketchUp.

Paired SketchUp and Revit models work the same way. Besides geometry, the Agent can read a page of what the model says: in SketchUp, nested groups and components with their names, tags and tag folders, materials, IFC classifications, text labels, dimensions and section planes, for every group and component of a large model; in Revit, every element with its category, family, type, level and parameters, plus rooms with their numbers and areas, room tags, text notes, tags, dimensions, grids and levels. Revit elements can also be read by category, and schedules can be read. Each page is shown for approval before it is sent. Update the plug-ins after an upgrade: close SketchUp and Revit, choose **Install plug-ins** in Settings, then reopen them. Without this version's plug-ins, these pages, schedules and the 3D push are unavailable.

### Export CAD drawings

In the **CAD** stage, choose the **AutoCAD file version** and select **Export DXF, DWG, SVG and PDF**; a DWG is written beside each DXF in the **CAD output folder**. Choose **2013** for AutoCAD 2013–2017, including LT 2016. The version applies to 2D drawings and 3D DWG; the 3D DXF always uses the 2000 format. AutoCAD warns that the DWG was not saved by Autodesk software. Choose "Continue opening DWG file".

- **A drawing set from the Agent:** ask the Agent to compose the drawing set from the current building revision. Its approval card lists the revision, scale, title block, sheets and any issues that block export. After you approve, the CAD stage shows **Approved drawing set** with **Export this drawing set**, which exports exactly that set. If the building, units or title block change after approval, ask the Agent to propose the drawings again.
- **Earlier revisions:** the CAD stage keeps the revision you chose and marks it **Earlier revision. The latest is revision N.** Select the latest revision to export. From the Model stage, **View drawings** opens the drawings of the revision shown there.
- **Free forms on sheets:** every part of a free form is drawn on plans, elevations, sections and the roof sheet. A form that is on no sheet of the set is named with the reason. The first time the CAD stage opens for a building with forms, the model is built first so the cuts can be drawn; this usually takes a few seconds and longer for a complex form. Wait before assuming the sheets are empty.

### Build and export the 3D model

Once the project has a building file (from a sketch reading, a CAD import, a description or a photo), the **Model** stage starts with **Model**: a solid model built on this computer from the latest revision of the building file. The building file stays the source of truth; the model, the drawings and every export follow it. The pairing panels for Revit and SketchUp are below it, under **Connect Revit / SketchUp and import**.

![The Model stage: 3D preview, parameters and exports (synthetic sample project)](../../archigent/images/17-model-stage.png)

- **3D preview:** drag to orbit, scroll to zoom. Walls are mitred at corners, doors and windows are cut through, slabs follow the rooms and run under the exterior walls to their outer faces, stairs rise between levels (with a landing between runs), and roofs can be flat with a parapet, gable, hip or shed; under gable and shed roofs the exterior walls are filled up to the roof. If this computer cannot use WebGL, the preview says so, and the parameters and exports still work.
- **View controls:** axonometric, plan and the four elevations, **Orthographic** or **Perspective**, **Zoom to fit**, **Single** or **Quad** view, **Display style** (**Solid**, **Wireframe**, **Hidden line**, **White model**), **Section** (horizontal plane, along X or Y, or a section box), **Floor explode** and the storeys to show. **Dimensions** (orthographic views only), **Measure** and **Model metrics** (floor areas, height, volume and, with site values from the Sketch stage, building coverage and floor area ratio) help you check the model. **Save as default view** keeps the camera; under **More**, **Open 3D view in a window** opens the preview in its own window.
- **Parameters:** change storey heights (the levels above move with them), wall thickness by kind, roof slope or parapet height, and grid positions. Walls and columns placed on grids move with their grid. **Apply** saves a new revision of the building file; the preview and the exports follow it. The Agent can propose the same kinds of change; you approve them as usual.
- **Free forms:** freer shapes the Agent makes (shown as **Forms**) come with their own parameters, each with a slider and a field; releasing a change saves a new revision. Forms are sliced into storey slabs and plans, and **Form storey areas** lists their area per storey.
- **Export** the current revision (while you preview an earlier revision or a variant, **Return to the current revision to export**):
  - **IFC** for Revit and ArchiCAD: walls, columns and slabs arrive as editable elements, with doors, windows and slab openings as openings.
  - **STEP** for exact solids in Rhino, SolidWorks or Fusion.
  - **Rhino .3dm** is faceted: surfaces are flat triangles. For exact NURBS in Rhino, use STEP.
  - **DWG 3D** and **DXF 3D** contain faces on layers, not editable 3DSOLID. For editable elements use IFC (Revit, ArchiCAD) or STEP. The 2D drawing sets from the CAD stage are unchanged.
  - **GLB** for viewers, the web and rendering; **STL** for 3D printing.
- **View drawings** opens the CAD stage on the revision shown.

#### Build from a description or a photo

- **From a description:** with no sketch or CAD drawing, the empty Model stage offers **Ask the Agent to create it from a description**. It puts an example description in the message box; edit it to describe your building, then send. The Agent builds the model, the 3D preview appears here, and you can ask for changes in the same way. You approve each building proposal as usual.
- **From a photo:** in the Sketch stage, import the photo with **Import PDF, scan or photo**. Open **Photo geometry** under **Manual adjustments**, mark at least three lines in **Direction A** and **Direction B**, mark the **Known edge** with its **Side** and **Length (mm)** (Direction A follows the known edge), click points around the building for the **Silhouette**, and choose **Save geometry**. Then ask the Agent to estimate the form from the photo. If **Image masking (privacy)** is on, confirm the **Photo privacy check** first. In the Model stage, choose the photo under **Photo** to overlay it on the model in a single perspective view, set its **Opacity**, and compare. If the automatic fit is off, align the view by hand, select the form, and choose **Keep this view**.

#### Revision history

Every **Apply**, approved Agent change and form edit saves a new revision; the chip beside the preview shows the current one.

1. Open **Revision history**. Each revision shows its number, author (Architect or Agent) and time.
2. Select **Preview** to see an earlier revision, read only. **Back to the current revision** leaves the preview.
3. Select **Go back to this revision**. The confirmation lists what changes from the current revision. **Go back to revision N** saves a new revision with the same content; no revision is deleted.
4. SketchUp and Revit pushes and drawing sets made from later revisions are marked **Out of date**. Nothing is pushed or exported again automatically; do that when you are ready.

![Model stage: an earlier revision in read-only preview, with the Go back to revision confirmation in Revision history](../../archigent/images/20-model-revision-history.png)

*Model stage: an earlier revision in read-only preview, with the Go back to revision confirmation in Revision history*

#### Design variants

Ask the Agent to propose design variants (for example two or three options for the same brief). The Model stage then shows **Variants**:

- The **Variant comparison** table lists total floor area, floor area per storey, building height, storeys, footprint area, building coverage, floor area ratio, warnings and, if an **Estimated cost rate per m²** is set in Project settings, a cost estimate. Coverage and floor area ratio need the site area. The figures are estimates for comparison; no statutory exclusions are applied.
- **Preview variant** shows a variant in the 3D preview, read only.
- **Choose this one** puts a request to adopt it in the message box; send it. The approval card **Choose variant** shows the changes from the current revision and the comparison figures; after you approve, it is saved as a new revision. **Discard variant** and **Discard set** remove what you do not need.

![Model stage: three design variants with thumbnails and the Variant comparison table (synthetic sample project)](../../archigent/images/21-model-variants.png)

*Model stage: three design variants with thumbnails and the Variant comparison table (synthetic sample project)*

#### Capture the view as a sketch

In the 3D preview, set up the view and select **Capture this view as a sketch**. The captured view is attached to a prepared message that asks the Agent to draw it as an architectural design sketch, keeping the massing, proportions and view. Edit the message if needed and send it. This uses the render tool, so it needs a Gemini or OpenAI key and your approval of the paid request.

#### Push to SketchUp and Revit

Ask the Agent to push a level. SketchUp receives groups named by element and tagged by level and kind. Revit receives floors (with slab openings), roofs (a flat roof's parapet as walls), columns and rooms; have the Agent draw that level's walls first so the rooms are enclosed, and it will ask you to choose the matching Revit floor, roof, column and wall types. Every push needs your approval and replaces the previous push of that level. A Revit gable roof needs a rectangular outline; if the ridge is off centre, Revit centres it and you are asked to check it. Redrawing doors and windows, creating rooms and longer pushes in Revit, which were refused or timed out in earlier versions, now complete. Pushes need this version's plug-ins.

Revit stairs: via IFC for now. Not yet built in this version: wall layers and materials, curved walls.

### Capture a viewport image

Use this optional workflow to send a raster snapshot of the current host-application viewport into Archigent. Archigent does not upload, open, or store RVT/SKP model files.

1. Install the matching companion before starting this workflow; Archigent cannot auto-discover Revit or SketchUp, and it cannot capture another application's window directly. SketchUp (macOS/Windows): install `ArchiGen-SketchUp-<version>.rbz` with **Extensions → Extension Manager → Install Extension**. Revit 2025/2026 (Windows): extract `ArchiGen-Revit<year>-<version>.zip` and run `install.ps1`. The desktop app carries the installers: download them from the **Install the plug-in** links in this panel or in the Model stage.
2. In the Control Center, open **Capture from Revit / SketchUp** and select **Connect companion**.
3. Copy the endpoint and pairing token shown in the panel into the companion (each **Copy** button, or **Copy both** and then **Paste from clipboard** in Revit). Do not include either value in screenshots or support requests.
4. In SketchUp, use **Extensions → Archigent → Capture current view to Archigent**. In Revit on Windows, run **Capture current view to Archigent** from the installed add-in.
5. Return to Archigent and review the thumbnail, source application, document display name, and dimensions.
6. Select **Use in canvas** to replace the current base image, or select the trash button to **Discard** the received snapshot. A capture never replaces the canvas automatically.

#### Supported platforms and fallback

- The SketchUp companion is intended for macOS and Windows. The Revit companion is Windows-only because Revit is Windows-only.
- Pairing is local to the same computer and accepts PNG/JPEG snapshots only. Use a new token within five minutes; after the first capture it stays valid until 12 hours after the last capture. Connect again after restarting Archigent, because its local address changes.
- If a companion is unavailable, pairing expires, or a host version is unsupported, export the current view as PNG/JPEG in Revit or SketchUp and use the ordinary **Import image** button in Archigent.
- Installation instructions for testers are in `integrations/README.md`.

### Chat and documents

The **Assistant** (speech-bubble icon in the Render and Lighting workspace) is for quick design questions and prompt ideas. It answers only and changes nothing; it uses the current main prompt, approved project memories and matching uploaded reference documents, and it works without a project, a ChatGPT sign-in or Revit, with Gemini or OpenAI (Settings > Text provider). When a reply suggests a prompt, choose **Apply to prompt** to put it in the canvas prompt field. In a project, the **Agent** is the main assistant: it can also search the same reference documents and approved memories, and it can act with your approval. The Agent panel's **Quick question** tab opens the same lightweight assistant. Projects, chat history and memories are kept in the local database.

<a id="section-7"></a>

## 7. Files and troubleshooting

The desktop app keeps private application data in its operating system user-data folder; the local web server defaults to `~/.archigen-studio` unless `ARCHIGEN_DATA_DIR` is set. Project records, chat, and documents are in `archigen.sqlite`; Agent workspace files are under `projects/<id>/workspace/`. Rules and settings are stored per project. Browser canvas timelines and some web settings stay in that browser. Exported images, Markdown/CSV findings, and CAD/Revit files go to the location you choose or to the host application's file location; an Agent workspace file is not automatically copied into Revit or CAD. Back up your source drawings separately.

If **Start Agent** fails, check the selected Agent provider and sign-in status, then its download/error message; the first download needs network access. If image generation is unavailable, check the Gemini/OpenAI key, selected model, and Settings status; ChatGPT sign-in alone is insufficient. If a visual Sheet check cannot send, draw a title-block rectangle and review the masked pages, or explicitly enable and review unmasked sending for that project. If Revit pairing fails, ensure Archigent and Revit run on the same computer, repeat pairing before the five-minute token expires, and use the add-in matching the Revit year. For an ArchiLAW failure, check the HTTPS URL, sign-in status, and approval; reconnect and restart the Agent after an account change. Report errors without sending credentials, pairing tokens, client names, or private drawings in screenshots.

### Common errors

| Issue | What to do |
| --- | --- |
| Gemini model list shows a fallback | Confirm the key is saved, select **Refresh models**, then check that your key, account, region, and network can access Gemini. |
| `401` or `403` provider error | The key is invalid, unavailable, or lacks permission. Replace it in Settings. |
| `429` provider error | The provider quota or rate limit was reached. Wait, choose another available model, or check your provider account. |
| Image result is unexpected | Retry with one clear scene description, fewer reference images, and painted masks only where editing is required. |
| The app cannot generate after an update | Quit the app completely, reopen it, and confirm the saved key in Settings. |
| A companion capture does not arrive | Confirm Archigent is running on the same computer, pair again, and copy the current local endpoint and token into the host extension. |
| A companion capture is rejected | The pairing may have expired, the image may be too large, or the request is not a PNG/JPEG snapshot. Pair again or use manual PNG/JPEG import. |

### Report a problem to the development team

When something goes wrong during testing, report it from inside Archigent. The development team fixes problems from these reports:

1. Select **Report a problem** in the header, or choose **Help > Report a Problem** in the menu bar. The same form is also at the top of **Settings > Integrations & security**.
2. Write what happened, the steps you took, and what you expected to see. For example: "In the Sketch stage, the Agent never answered after I chose Start."
3. To show what you see, select **Capture the Archigent window** (the report window hides while the picture is taken) or **Choose an image…** for a PNG or JPEG, such as a screenshot of SketchUp or Revit. Select **Remove screenshot** to leave it out.
4. Select **Preview** and check the content to be sent, including the picture.
5. When it looks right, select **Send**. The app shows a report number; quote it if you add details later.

![Report a problem: the preview shows the phone number masked as [phone]](../../archigent/images/16-report-problem.png)

*Report a problem: the preview shows the phone number masked as [phone]*

A screenshot is sent as it is, without masking. Check that it shows nothing that should not be sent, such as an owner's name or address. The development team keeps it for 3 months, then it is deleted automatically.

A report contains only your description, a screenshot if you add one, and the Archigent and plug-in versions, the operating system, the screen you were on (for example the Sketch stage, without the project name), and the categories and times of recent log entries. Drawings, project content, Agent conversations and keys are never added automatically. Phone numbers, emails, ID numbers, file paths and keys are masked automatically, but names cannot be detected, so do not write the names of owners or other people.

Recent log entries are kept only while Archigent stays open, so report before you quit the app. If the report server cannot be reached, check your network and select **Send** again; a preview is kept for 15 minutes.

### Security

- Never send API keys, viewport pairing tokens, or captured model-file paths in screenshots, chat messages, issue reports, or email.
- Keep credentials, pairing tokens, client names and private drawings out of any screenshot you attach to a report or send another way.
- **What the Agent can see on macOS**: the Agent's commands (Codex, Claude Code and Pi) run in a sandbox that reads only the project's workspace, the app's own files and the system files the tools need. They cannot open, read or list anything else: your home folder, other users' folders, external and network disks, shared temporary folders and other apps. One limit remains, accepted on 2026-11-24: a command that already knows or guesses the exact path of a folder can learn that the folder exists and see its size, last-modified time and owner. It cannot see the names of the files inside or open them. Files outside the workspace stay hidden, including whether they exist. For example, guessing a client-named folder under Documents reveals only that such a folder exists. The same applies to folders outside your home folder.
