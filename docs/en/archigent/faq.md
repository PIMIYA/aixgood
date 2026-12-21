# FAQ

## Installation and Startup

### Windows SmartScreen shows "Windows protected your PC"

The Windows installer is not code-signed yet. Only for files received from the project team, choose **More info > Run anyway**. If your company blocks the installer, contact your IT administrator.

### Agent fails to start

Check in order:
1. Check the Agent provider settings and sign-in status (Settings > Agent)
2. Look for download or error messages; the first download requires internet
3. If using a ChatGPT plan, confirm you completed sign-in on the same computer
4. If using an API key, confirm the key shows as saved
5. Confirm the engine can run on this computer: Pi on Windows needs the one-time security setup first (**Settings > Integrations & security > Set up or repair security**); Claude Code is currently offered on macOS only (preview), after you install and sign in to the official Claude Code

For other cases, see the engine troubleshooting in [section 3 of the guide](/en/archigent/guide#section-3).

### Cannot generate images (Render, Lighting, Facade study)

Image generation requires a Gemini or OpenAI API key, set in Settings. ChatGPT plan sign-in does not include image generation.

| Error | Action |
|-------|--------|
| Gemini model list shows fallback | Confirm the key is saved, select "Refresh models," check account, region, and network |
| `401` or `403` | Key is invalid or lacks permissions; re-enter the key |
| `429` | Quota or rate limit reached; try later or switch models |
| Cannot generate after update | Fully quit the application and reopen; confirm the key |

## Usage

### Agent response speed

Depends on the selected model and reasoning effort, question complexity, network quality, and AI service load.

### Citations reference non-existent regulation articles

AI models occasionally produce imprecise citations. If ArchiLAW is connected, the citation checker flags suspicious references. Always verify important regulation citations against the original text.

### Does the knowledge base include the latest amendments?

The ArchiLAW knowledge base updates automatically every day. However, there is typically a 1--3 day delay between an amendment's publication and its inclusion. To check the latest amendments, consult the government regulation database directly.

### Revit / SketchUp pairing fails

| Issue | Action |
|-------|--------|
| Plug-in snapshot did not arrive | Confirm Archigent and the host application are on the same computer; re-pair |
| Snapshot rejected | Pairing may have expired, image too large, or not a PNG/JPEG snapshot. Re-pair or import manually |
| Pairing code expired | Use a new code within five minutes |
| Archigent restarted | Local address changes; reconnect |
| After an upgrade, the 3D push or schedule reading does not work | Close SketchUp and Revit, choose **Install plug-ins** in Settings, then reopen them |

If the plug-in is not working, export a PNG/JPEG view from Revit or SketchUp and use Archigent's **Import image** button.

### Sheet check cannot send visual checks

First draw the title block area and confirm the masked pages in **Review before sending**. To send unmasked sheets, explicitly enable this in project settings and check what will be exposed.

### Lighting results are not as expected

- Existing daylight in the render (sunlit patches) will faintly remain after conversion to nighttime lighting; renders without direct sunlight work best
- Lighting simulation is a visual result and does not include illuminance values. For illuminance calculations, use DIALux or Relux
- A result marked **This result does not match the lighting plan** has a missing light or light outside the calibrated fixture regions; select **Regenerate**. Without calibration, light positions cannot be guaranteed to match the plan

## Privacy and Security

### Where is data stored?

- Project records, conversations, project memories, and documents are stored locally in `archigen.sqlite`
- Agent working files are in `projects/<id>/workspace/`
- Desktop API keys are encrypted via the operating system credential service
- Browser canvas history and some web settings stay in that browser
- Exported files go to your chosen location; files in the Agent workspace are not automatically copied to Revit or CAD

### What data is sent to external services?

- AI queries and conversation content are sent to your chosen AI provider
- Attached images and 3D captures go to the Agent as they are. **Image masking (privacy)** is one setting per project, off by default for new and existing projects; turn it on in the project settings when title blocks must be masked
- Text from reference folders reaches the Agent without personal-data masking; review sensitive files before linking them
- File paths on your computer are masked as `[path]` in content read from Revit, SketchUp, CAD and IFC files and in Sheet check results sent to the Agent
- Render, Lighting, and similar features send images to the AI service
- Sheet check visual checks are sent masked by default; "Send unmasked sheets" is a per-project setting, and changes and every send are logged
- ArchiLAW queries are sent to the ArchiLAW server
- The Agent's external lookups and model actions show an approval card first; with an auto mode or Autopilot, some actions are approved automatically within the limits you set. Every image send is logged

### Can I use it on a company computer?

Yes. Archigent does not require administrator privileges to install, and data is stored locally. Back up your original drawings separately. On Windows, the one-time security setup that gives the Agent full sandbox protection and the Pi engine asks you to approve an administrator prompt.

### Which files on my computer can the Agent read?

On macOS, the Agent's commands (Codex, Claude Code and Pi) run in a sandbox that reads only the project workspace, the app's own files and the system files the tools need; your home folder, other users' folders, external and network disks and other apps cannot be opened or listed. One limit remains: a command that already knows a folder's exact path can learn that it exists and see its size, modification time and owner, but cannot see the names of the files inside or open them. See [section 7 of the guide](/en/archigent/guide#section-7).

## Reporting Issues

When something goes wrong, report it from inside Archigent: select **Report a problem** in the header, or choose **Help > Report a Problem** in the menu bar. Please write:

- What happened
- The steps you took (steps to reproduce)
- What you expected to see

If needed, add a capture of the Archigent window or a PNG/JPEG screenshot. Select **Preview** to check the content, then **Send**; the app shows a report number to quote if you add details later. A report automatically includes the Archigent and plug-in versions, the operating system and the screen you were on; drawings, project content, Agent conversations and keys are never added automatically. Recent log entries are kept only while Archigent stays open, so report before you quit the app.

A screenshot is sent as it is, without masking, and names cannot be detected. Do not include API keys, pairing codes, client names, or private drawings in screenshots or descriptions. See [section 7 of the guide](/en/archigent/guide#section-7).

## Specialized Model

::: tip Coming Soon
A building-domain specialized language model is under development, to provide more accurate regulation understanding. Details will be updated here when the model is released.
:::
