# BAT AI Assistant

Review files in chat or connect to **Siemens ABT Site** through **ABT Openness** for project work.

> BAT AI Assistant is an independent, unofficial third-party tool developed in a personal capacity. It is not an official Siemens product and is not affiliated with, sponsored, endorsed or supported by Siemens AG or any other vendor or manufacturer. To the extent permitted by applicable law, the software is provided "as is", without warranty of any kind, express or implied. No ongoing support, updates or maintenance are promised. Use of the tool is at the user's own risk. Users should maintain appropriate project backups and independently review and validate all outputs and changes before applying them.

[Download installer](https://github.com/timpendlebury/BAT-AI-Assistant-Releases/releases/latest) · [Release notes](https://github.com/timpendlebury/BAT-AI-Assistant-Releases/releases) · [Signature guidance](CODE_SIGNING.md) · [Disclaimer](DISCLAIMER.md)

## Features and capabilities

| Area | What you can do |
|---|---|
| **Everyday tasks** | Draft updates, review documents and explain calculations. |
| **Folders and logs** | Search a read-only snapshot, find duplicates and analyse logs. Exclude sensitive files. Supported AI connections can request filenames and excerpts. |
| **Project health** | Check for repeated identities, hierarchy issues and designation errors. |
| **Project handover** | Review controller locations, models, versions, applications, upgrades and incomplete checks. |
| **Project exploration** | Inspect datapoints, properties, I/O layouts and application structures. |
| **Controllers and templates** | Create, rename or upgrade supported controllers. |
| **Project structure** | Organise buildings, floors, rooms, plants, equipment and folders. |
| **TX-I/O and Modbus** | Review modules, point assignments, networks and devices. |
| **Modbus device files** | Generate RTU `.ioopt` files from model details, vendor links or searchable PDFs. Import manually. |
| **Application libraries** | Find compatible applications and prepare configurations, options and variants. |
| **CFC programming** | Review wiring and BACnet properties in `.s1cx` and `.abtzip` files. Compose snippets or save new and edited Program Blocks as `.s1cx` files. |
| **Bulk changes** | Update names, descriptions and supported settings. |
| **Excel workflows** | Review schedules, prepare physical-I/O imports and reconcile workbooks with ABT. |
| **Generate graphics** | Preview graphics and export editable `.f5p` files with mapping schedules. |
| **Engineering guidance** | Search local ABT and Programming Library Help. |

**Project changes require your explicit approval**, state checks and verification of the result. Available operations depend on your ABT version and configuration. Project creation, controller downloads and commissioning remain in ABT Site.

CFC exports require a compatible local ABT Site installation. CFC checks are static. Test imports offline. Graphics use the included library and start unbound. Verify point mappings after import.

## AI connections

| Provider | What you need |
|---|---|
| **ChatGPT / Codex** | ChatGPT sign-in uses your plan’s Codex allowance. Download the verified CLI in AI connections or use a supported installation. |
| **GitHub Copilot** | Licensed Copilot account with permitted access; Siemens managed work sign-in supported. Matching runtime included. |
| **Claude API** | Anthropic API key; separate API usage and billing. |
| **Gemini API** | Google Gemini API key; separate API quota or billing. |
| **Siemens SDC** | Company-issued LLM Gateway API key and access to the selected model, subject to company policy. |
| **OpenClaw** | Supported local runtime and Gateway, token or password, and model access configured in OpenClaw. |
| **Claude Code (separate app)** | Official installed client, using its own sign-in and conversation. |

See **Provider setup & billing**. Compatible clients support local MCP.

## Get started

Requires **Windows x64** and AI provider access. Live project work requires licensed **ABT Site** with **ABT Openness** running. Setup includes .NET and the graphics library.

1. Download Setup and [verify its signature](CODE_SIGNING.md). Finish ABT work and close assistant sessions before installing.
2. Acknowledge the disclaimer and configure your AI connection.
3. Describe your task or choose a category under **Start a workflow**. For live work, open your ABT Site project and choose **Connect**.

Finish work and disconnect before installing from **About & updates**.

Usage reporting is enabled after first-launch acknowledgement unless disabled by your saved preference or policy. You can turn it off under **Privacy & usage**.

[Report an issue](https://github.com/timpendlebury/BAT-AI-Assistant-Releases/issues) without including credentials or customer/project data.

<details>
<summary>Disclaimer and usage reporting</summary>

> BAT AI Assistant is an independent, unofficial third-party tool developed in a personal capacity. It is not an official Siemens product and is not affiliated with, sponsored, endorsed or supported by Siemens AG or any other vendor or manufacturer. To the extent permitted by applicable law, the software is provided "as is", without warranty of any kind, express or implied. No ongoing support, updates or maintenance are promised. Use of the tool is at the user's own risk. Users should maintain appropriate project backups and independently review and validate all outputs and changes before applying them.
>
> Usage statistics apply only to releases that include usage reporting. On first launch of such a release, acknowledging this disclaimer enables reporting unless an existing reporting preference or administrator policy disables it. You can disable reporting at any time under Privacy & usage without losing access to the tool.
>
> The publisher uses a private PostHog Cloud project hosted in the European Union to measure installation activity, feature use and update adoption. Reports contain a random installation identifier that persists across updates, session and conversation identifiers, conversation and assistant-turn counts, turn outcomes, AI connection/provider and reviewed public model identifiers, the running app version, timestamps and the Windows configured country/region. The country/region is a computer setting, not a verified physical location. The installation identifier represents a Windows user profile, not a named person or guaranteed distinct PC; activity from that installation can be linked over time.
>
> Usage reports exclude conversation text, prompts, replies, attachments, customer and project content, usernames, email addresses, computer names, hardware identifiers and credentials. IP-based location enrichment is disabled; the analytics service still receives the network source IP when a connection is made. Reporting is independent of your AI provider and does not train AI models. Private knowledge access and requests sent to your selected AI provider follow their separate configurations and terms.
>
> Unsent statistics expire after seven days and are removed when the application next processes its reporting queue. Disabling reporting cancels pending delivery and removes unsent statistics; it does not delete information already received by PostHog, which remains subject to the project's retention and deletion settings. Statistics and installation identifiers are not published to the public releases repository. Questions about usage reporting can be raised with the publisher through the public repository's issue tracker; do not post installation identifiers, credentials or project data publicly.

</details>

