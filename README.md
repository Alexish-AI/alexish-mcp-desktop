# Alexish MCP Desktop

**[Русский](README.ru.md)** · English · [Alexish AI](https://github.com/Alexish-AI)

**Connect your Windows PC to the ChatGPT conversations you already have in your browser.** Alexish MCP Desktop brings 39 tools to ChatGPT through an OpenAI tunnel. You choose which folders and windows to share.

**[Download for Windows x64](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/Alexish-MCP-Desktop-Setup-0.7.2.exe)** · [SHA-256](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/SHA256SUMS.txt) · [Explore all 39 tools](#tools) · [Setup](#setup) · [Permissions](#permissions)

**New in [0.7.2](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/tag/v0.7.2)** · [How to grant access once on this PC](#permissions)

## Why use Alexish MCP Desktop if I already use a coding harness?

I spent years discussing my projects with ChatGPT. Those conversations hold the decisions we made and the reasons we ruled out other options. When it came time to write code, I wanted to avoid explaining those decisions all over again to another assistant.

I built Alexish MCP Desktop so I could **go from discussing a problem to working on my PC in the same chat**. If you use DeepSeek Harness, ChatGPT can brief it on the task and review what changed.

> “We agreed that product codes are text. Yesterday’s CSV export turned `00123` into `123`. Find out why. Draft a task for DeepSeek and let me review it first.”

1. **ChatGPT** compares the files, locates the relevant code and writes a task with a clear way to verify the fix.
2. **DeepSeek Harness** receives the approved task in the project chat you choose. You can ask it to fix the export, run a test and save a report.
3. **Back in ChatGPT**, ask it to compare the report with the Git diff and show what happens to `00123` after the fix. You decide whether to accept the work.

ChatGPT uses the current conversation and, when memory is enabled, relevant details available from earlier chats. Alexish MCP Desktop does not read your entire ChatGPT history or forward it to DeepSeek. You can review the task before sending it.

**Windows x64 · 11 interface languages · 39 MCP tools**  
One installer includes Python, Tk and the OpenAI tunnel client. Standalone mode runs without a separate server. You can also use an existing Home server. DeepSeek Harness is optional.

## Three ways to try it

**Investigate an error.** Share just the affected window in view-only mode.

> Read the error message, look for a matching Windows event and explain what I should check first.

**Review a change.** Choose a registered project.

> Compare the working tree with the last commit. Group edits by purpose and point out any missing tests. Leave all files unchanged.

**Coordinate a fix.** After you approve the brief, send it to the chosen Harness chat and compare the report with the actual files.

> Create a task to preserve `00123` in CSV exports and define how to verify it. Show me the task first.

<a name="setup"></a>

## Setup

1. Use a ChatGPT workspace with access to custom Model Context Protocol (MCP) servers and tunnels. You’ll also need permission to configure a tunnel and a restricted key in OpenAI Platform.
2. Download **`Alexish-MCP-Desktop-Setup-0.7.2.exe`**. The automatic *Source code* archives on GitHub contain the guides. To check the installer, run the PowerShell command below in the download folder and compare the result with [SHA256SUMS.txt](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/SHA256SUMS.txt).

   ```powershell
   Get-FileHash .\Alexish-MCP-Desktop-Setup-0.7.2.exe -Algorithm SHA256
   ```
3. Run the installer. For a first installation, select **Standalone** in the connection wizard. If Desktop is already installed, choose the update option.
4. Follow the wizard to create or select a tunnel. Enter its ID and a restricted API key with **Tunnels Read** and **Use** permissions. Keep the key in the wizard and out of chat. Choose a network route, then save and connect. Proxy-only mode stops if the configured HTTP proxy fails.
5. In ChatGPT, add the custom MCP server using **Tunnel** and select that same tunnel. Refresh the tools. Start with “Which computer is answering through Alexish MCP Desktop?”
6. To work on a project, add its folder in the Desktop panel. To share a window, grant a separate viewing session. For Harness setup, see [DeepSeek Harness](#harness).

<a name="permissions"></a>

## Permissions

### Stop repeated requests on this PC

By default, Desktop asks for each arbitrary PowerShell command, file or directory deletion, Git `fetch`, `pull` or `push`, and Windows service change.

1. Once connected, open **Alexish MCP Desktop** from the system tray.
2. In the local requests section, select **Full access without prompts** and confirm once on the PC.
3. Ask ChatGPT to “Check `desktop_status` and tell me whether full access is enabled on this PC.” Look for `full_access_enabled`.

Desktop remembers this choice for the connection across restarts and new chats. Clear the checkbox or use the red emergency stop button to restore prompts for future operations. Commands already running continue. Enabling the option never executes older pending requests.

**What you allow.** Any client with access to this connection can run commands with your Windows account’s permissions. PowerShell can change files outside the project. Enable this only for trusted connections. ChatGPT, screen access and DeepSeek Harness permissions are separate.

### Other permissions

- **Files and Git.** File tools still enforce allowed folders and deletion hash checks. The `git_write` tool uses configured remotes and rejects forced pushes.
- **Screen access.** Start with a single window and view-only access. Control is a separate permission. You can end a session in the panel. **Ctrl+Alt+Shift+F12** disables control quickly.
- **Data sharing.** Text, command output and screenshots returned by tools become available to ChatGPT. Close sensitive windows and use a sample folder when trying the app.
- **Harness and review.** Integration is off by default. Check the target chat’s permissions before assigning work. Completing a model response does not approve the task. Acceptance is a separate decision tied to the report’s SHA-256.

**Already approved a request?** If the panel still suggests retrying, check the result in ChatGPT before repeating the command.

<a name="tools"></a>

## 39 tools with example prompts

Examples are plain-language prompts. ChatGPT selects the tools. Replace the sample names, folders, services and task IDs with your own. The list describes the standalone Windows edition. Some requests use more than one tool.

- [Files, commands and Git on your PC](#pc) (5)
- [Windows, monitors and input](#screen) (4)
- [Projects, tasks and reviews](#projects) (6)
- [Work inside a registered project](#code) (6)
- [Windows diagnostics and activity history](#diagnostics) (5)
- [DeepSeek Harness · Workspaces and conversations](#harness) (6)
- [DeepSeek Harness · Assign work and follow up](#delegation) (7)

<a name="pc"></a>

### Files, commands and Git on your PC (5)

Use these tools on folders the owner has allowed in Desktop. You can work with a folder before registering it as a project.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `desktop_status` | Check the installed version, connection mode and full access setting. | Which PC answered, which version of Desktop is running, and has ChatGPT reached it? |
| `desktop_read` | List, search, read or hash files in allowed folders. | Find `orders.csv` in the allowed Exports folder and show me its column names. |
| `desktop_write` | Create, edit, copy, move or restore files. Desktop asks before deletion by default. | Save the column names we just reviewed in a new file called `Exports/columns.txt`. Keep the CSV intact. |
| `desktop_git` | Inspect a local repository or commit selected files. | In the allowed Demo folder, show the last three commits and the uncommitted changes. |
| `desktop_run` | Run a configured task or a PowerShell command and retrieve its output. | Run `Get-PSDrive -PSProvider FileSystem` and tell me how much space is left on each drive. |

<a name="screen"></a>

### Windows, monitors and input (4)

Try the first two requests before sharing a screen. To share just one app, select its window in Desktop and start a temporary view-only session. Enable control separately if you want ChatGPT to interact with it.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `desktop_ui_status` | Check active viewing sessions and input permissions. | Can you currently see a window or control the mouse? When does the temporary session end? |
| `desktop_ui_targets` | List visible windows and monitors without taking a screenshot. | List my monitors and tell me which one contains the window titled Demo. |
| `desktop_ui_capture` | Read one frame from the permitted window, monitor or desktop area. | Take a screenshot of the shared Demo window and read the export error exactly as shown. |
| `desktop_ui_act` | Perform one action based on the observed screen, such as a click, keystroke or scroll. | If that error is still on screen, click Details once and stop there. |

<a name="projects"></a>

### Projects, tasks and reviews (6)

Register a folder in the Desktop panel to keep tasks, reports and reviews together under `.alexish-mcp` in that folder. The examples below use a sample project called `Demo` with the task prefix `DEMO`. Substitute your own project and task IDs.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `projects` | Register or disconnect a folder, list projects, or open a task, report or project document. | List the registered projects and show the latest task report for Demo. |
| `project_status` | Summarize the version, Git state, task counts and available project notes. | Give me a handover for Demo. Which branch is active, what is blocked and are there uncommitted edits? |
| `project_changes` | Compare the current folder and task history with the previous snapshot, even without Git. | What files have appeared, changed or disappeared in Demo since the previous check? |
| `create_task` | Assign the next task number, save the brief and record the starting state of the files. | Create a task in Demo to preserve leading zeros in CSV exports. The test case is `00123`. Leave the importer alone. |
| `review_project` | Compare the report and actual changes against the task baseline. Check any recorded decision. | For `DEMO-0007`, show the report, files changed since the task began and any recorded acceptance. Leave the decision to me. |
| `workflow` | Update task status or record an explicit decision tied to the exact report hash. | Move `DEMO-0007` to `in_review`. Keep the acceptance decision open. |

<a name="code"></a>

### Work inside a registered project (6)

These operations use the registered project as their starting point. File operations respect Desktop folder permissions. PowerShell commands run with the Windows user’s rights and are not isolated in a sandbox.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `files_read` | Search project text, inspect metadata, compare two files or calculate a hash. | Compare `samples/expected.csv` with `out/actual.csv` in Demo. Show only the lines that differ. |
| `files_write` | Create or edit project files with checks for intervening changes. Restore a backup by ID. | Add a case for `00123` to `tests/fixtures.csv` only if the file is unchanged since you read it. |
| `files_delete` | Delete a project file or directory with a recoverable backup. | Delete only `out/old-sample.csv` from Demo. Leave the directory in place. |
| `git_read` | Inspect branches, commits, file history and differences between revisions. | Compare `main` and `fix/csv` in Demo. Which changes affect the exporter? |
| `git_write` | Create a branch or commit selected files. Fetch, pull and push require local approval by default. | Commit only `export.py` and `tests/test_export.py` with the message “Preserve leading zeros”. Keep the commit local. |
| `terminal` | Run a command in the project, check progress, read the output or stop the job. | In Demo, run `python -m unittest tests.test_export` with a 60-second timeout. Report the exit code and any failing test. |

<a name="diagnostics"></a>

### Windows diagnostics and activity history (5)

In standalone mode these tools describe the Windows PC running Desktop. Start with a summary, then ask for one specific measurement or event.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `server_status` | Get a snapshot of CPU, memory, disks, services, projects and the Desktop agent. | Give me a quick health check of this PC. Are any services set to start automatically currently stopped? |
| `system_info` | Inspect hardware, processes, services or Windows events. Some readings depend on drivers and permissions. | Which graphics cards does Windows detect? Show the driver version if available. |
| `system_control` | Request a service start, stop or restart. Windows checks your permissions in both modes. | On the test PC, request a restart of my service `DemoWorker` and report whether Windows allowed it. |
| `audit` | Filter the local activity log by time, operation or outcome. The log contains metadata only. | List the last five failed operations. Show the time, operation name and error code for each. |
| `performance` | Check how long MCP calls took, how much data they moved and which calls failed. | Which `files_read` calls took the longest in the last two hours? Include response sizes. |

<a name="harness"></a>

### DeepSeek Harness · Workspaces and conversations (6)

DeepSeek Harness (DSH) is optional. If you have it installed, select its profile in Desktop, install or update the bundled plugin, enable the integration and check the connection. Restart Harness if the plugin has not loaded. A status check works even when the integration is off.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `dsh_status` | Check the local integration, profile, plugin compatibility and live connection. | Is Harness connected? If it is offline, is the integration disabled or is the plugin still waiting to connect? |
| `dsh_workspaces` | List the workspaces that Harness knows about. | Which Harness workspace points to the same folder as Demo? Show me the path before we send a task. |
| `dsh_sessions` | Filter chats by workspace, kind, archive status or activity. | List ordinary chats in Demo that are waiting for human input. Exclude archived chats. |
| `dsh_read` | Read messages from the beginning, the end or a saved position in a chat. | Read the last ten messages in the export chat. What did the developer change and which questions remain? |
| `dsh_search` | Find an exact phrase across all available history, one workspace or one chat. | Find “leading zeros” in the Demo workspace and tell me which chat discussed it. |
| `dsh_session_permissions` | Read the permission preset actually in effect for a chat. This does not change it. | Before sending the task, tell me which permissions the export chat currently has. Leave them unchanged. |

<a name="delegation"></a>

### DeepSeek Harness · Assign work and follow up (7)

`dsh_create_chat` and `dsh_create_numbered_chat` are two names for the same operation. Use either one. Harness gets a new chat with the next available number. Sending the first message is a separate step. After a timeout, check the existing request before trying again.

| Tool | What it does | Ask ChatGPT |
| --- | --- | --- |
| `dsh_create_chat` | Create a chat from a short topic. Desktop assigns the number and pins the title. | Create a chat in Demo with the topic “CSV export”. Give it the next number and leave it empty. |
| `dsh_create_numbered_chat` | Alias for `dsh_create_chat`. The topic must be supplied without a number. | Open a new numbered chat in Demo for “Import validation”. Tell me the title it received. |
| `dsh_rename_chat` | Rename an active ordinary chat only if its current title still matches the expected one. | If the chat is still called “04. Export”, replace that pinned title with “04. CSV export”. Otherwise stop. |
| `dsh_send_message` | Send instructions or an existing local task to a specific chat. A project task needs a matching workspace. | Queue task `DEMO-0007` in the export chat in Demo. Give me the request ID so we can follow up. |
| `dsh_request_status` | Check the state of a prior request by its original ID, without sending it again. | Check the request we just sent. Is it queued, running or waiting for a person? Do not resubmit it. |
| `dsh_request_result` | Wait up to ten seconds for a previous send and return the available result. A timeout leaves the work running. | Wait up to ten seconds for the reply. Show me the preview if it is ready, or report its current status. |
| `dsh_reconcile_numbered_chat` | Check whether a specific chat matches a creation request whose outcome is uncertain. A dry run leaves the record unchanged. | The connection dropped during chat creation. Use the original request, workspace and chat IDs for a dry run. Show me the evidence before changing anything. |

## Feedback

[Ask a question](https://github.com/Alexish-AI/alexish-mcp-desktop/discussions) · [Report a bug](https://github.com/Alexish-AI/alexish-mcp-desktop/issues/new) · [Email](mailto:contact@alexish.ru) · [Release notes](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/tag/v0.7.2)

For a useful bug report, include the Desktop version, Windows version, steps to reproduce, expected result and actual result. Remove API keys, personal data and confidential output.
