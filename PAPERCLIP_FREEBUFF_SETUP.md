# Connect Paperclip to Freebuff (Custom MCP)

This guide lets Buffy (Freebuff) create and read Paperclip tasks through Paperclip's MCP server. Replace every `YOUR-PAPERCLIP-HOST` with your real Paperclip host (for example `https://paperclip.example.com`).

## 1. Paperclip side

1. **Reachable HTTPS URL.** Set the canonical public URL (no path, no trailing slash, no query or fragment):

   ```
   PAPERCLIP_PUBLIC_URL=https://YOUR-PAPERCLIP-HOST
   ```

   Restart Paperclip. HTTP is allowed only for localhost/loopback. A private self-hosted host must be reachable directly from your Freebuff machine.

2. **Authenticated accounts.** The instance needs authenticated user accounts and an organization membership. Anonymous or local-only access cannot approve the connection. If you onboarded in trusted local loopback mode, switch to authenticated mode (re-run onboarding with `--bind lan` or `--bind tailnet`, or use `paperclipai configure`).

3. **Enable assistant connections.** Newer versions: always on, nothing to toggle. Find setup under **Plugins -> Add -> Assistant connection**. Older versions: **Settings -> Experimental -> Assistant connections (MCP)** toggle (default off). Also turn on `enablePublicMcp` if your version exposes it.

4. **Create the connection.** Open **Plugins -> Add -> Assistant connection**, select the organization, then **Copy invitation** and paste it into a Freebuff chat, asking Buffy to call `paperclip_connection`. Or use **Set up manually** for client-specific instructions.

5. **Choose scopes.** Request `paperclip:read` (required), `paperclip:write` (create/edit tasks, comments, documents), `paperclip:configure` (agent/project/skill settings), and `offline_access` (rotating refresh token). The "Write all of your Paperclip data" checkbox approves write + configure together if your role permits. Your org permissions still apply to every call.

6. **Install the Paperclip CLI on the Freebuff machine.** Freebuff's Custom MCP screen only takes a URL plus an optional bearer token; it cannot run Paperclip's OAuth browser flow. Use the stdio proxy bridge instead:

   ```
   npm install -g paperclipai
   ```

   Verify with `paperclipai -v`.

7. **Device-login once.** Run and keep it running:

   ```
   paperclipai mcp login --device --url https://YOUR-PAPERCLIP-HOST/mcp/paperclip
   ```

   Add `--company <org-uuid>` to lock it to one organization. Open the printed URL, sign in, compare the verification code, review the organization and permissions, then approve. Credentials are saved under `~/.paperclip/mcp` (or `$PAPERCLIP_HOME/mcp`).

## 2. Freebuff side

1. **Open Custom MCP.** In the Freebuff Desktop app: left rail -> **Integrations** (icon between Sites and Settings) -> **Custom**. This is the MCP entry point; it is not under Settings. In the CLI, edit `~/.agents/mcp.json` (global, trusted, applies everywhere) or a project's `.agents/mcp.json`.

2. **Add the server.** Use the stdio (local process) transport so the proxy handles auth:

   - Desktop: Name `paperclip`, command `paperclipai`, arguments `mcp`, `proxy`, `--url`, `https://YOUR-PAPERCLIP-HOST/mcp/paperclip`.
   - Config file:

     ```json
     {
       "mcpServers": {
         "paperclip": {
           "command": "paperclipai",
           "args": ["mcp", "proxy", "--url", "https://YOUR-PAPERCLIP-HOST/mcp/paperclip"]
         }
       }
     }
     ```

   Use the absolute path to the `paperclipai` binary if it is not on `PATH` (test the command in your own terminal first).

3. **Approve it.** Desktop shows the server as **Needs approval**. Open **Review**, then choose **Run it and show me its tools**. Nothing starts until you do. Then pick which tools Buffy may use. "Safe only" hides mutating tools, so to create and read tasks you must manually enable at least: `paperclip_connection`, `paperclip_list_agents`, `paperclip_list_projects`, `paperclip_search_tasks`, `paperclip_read_task`, `paperclip_create_task`, `paperclip_add_comment`, `paperclip_update_task`. Approvals are per tool.

4. **Trust note (CLI).** A project-level `.agents/mcp.json` prompts for trust before starting; `~/.agents/mcp.json` is trusted and never prompts. Declining skips that directory for the session. Non-interactive runs skip untrusted directories unless you pre-approve.

5. **Cloud note.** Browser/Cloud sessions do not see connectors configured on your desktop. Use the Desktop app or the CLI.

## 3. Use it

- Ask Buffy: "call `paperclip_connection` to verify the account, organization, and scopes."
- Then: "list agents and open tasks" -> "create a task titled ... assigned to agent X, priority Y."
- Buffy reaches tools via `search_mcp_tools` and `call_mcp_tool`; each call re-checks permission, connection state, and arguments.
- In Freebuff plan mode, only tools the server marks read-only are reachable, so creation requires normal mode.
- Writes: use a new UUID `requestId` per mutation; reuse it with identical arguments on retry.

## 4. Revoke

- Paperclip: **Connectors -> Assistant Connection (MCP)** or `/assistant-connections` -> Revoke. Blocks future calls; delegated work continues.
- Freebuff: remove the server in Integrations -> Custom; Desktop also removes it from `~/.agents/mcp.json`.

## Notes

- Freebuff stores desktop approvals in `~/.freebuff/mcp.json` and the server definition in `~/.agents/mcp.json`; removing in Desktop keeps the two in sync.
- Never paste tokens into `mcp.json` or chat; the proxy uses the credentials from device login.
- Connecting alone does not subscribe to task events; monitoring needs an explicit subscription, and clients without Events support (including the stdio proxy) can poll the read tools.
- Direct instance MCP exposes 38 tools; a hosted directory broker has a smaller catalog.

Tell me your Paperclip version and whether it is self-hosted or Cloud, and I can tailor the "enable assistant connections" step.
