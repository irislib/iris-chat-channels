# Iris Chat for OpenCode

Control a dedicated OpenCode session from [Iris Chat](https://irischat.org): Signal-like messaging over Nostr Double Ratchet, without phone numbers or signup.

[Download Iris Chat](https://irischat.org/) on your phone or computer. Open the app, copy your public user ID, and create an invite link. Enter both during setup on the computer running OpenCode.

```sh
npm install --prefix "$HOME/.config/opencode" @irislib/opencode-iris-chat@0.2.2
"$HOME/.config/opencode/node_modules/.bin/iris-opencode-setup" /path/to/project
```

Copy the plugin JSON printed by setup into that project's `opencode.json`, then start OpenCode there. Review the [release checksums](https://github.com/irislib/iris-chat-channels/releases/tag/v0.2.2) before installation. The same package is available as a [release archive](https://github.com/irislib/iris-chat-channels/releases/download/v0.2.2/iris-opencode-0.2.2.tgz).

Requires OpenCode 1.19.5, Node 22+, Python 3.9+, macOS/Linux (or WSL). Setup reuses the Iris CLI or offers to install the tested CLI release for you, with no administrator access or PATH changes. Automatic installation supports Apple Silicon/Intel Macs and x86_64 Linux; other systems need a compatible [Iris CLI](https://irischat.org/#command-line-interface). No personal secret key is needed. Keep Iris online for first contact.

Only the paired project and contact can start tasks. OpenCode retains its model and tool permissions. Use Reply on the permission message and type `allow once` or `deny`. `/stop` cancels the current Iris task. Other OpenCode sessions are not forwarded.

Text, seen receipts, and typing while busy are supported. Interrupted tasks are reported without automatically repeating tools. Preserve `~/.local/share/iris-channels/opencode` across updates. For another project, choose a separate `IRIS_OPENCODE_STATE_DIR` during both setup and OpenCode startup; one process may own each profile.

The plugin runs the installed Iris CLI and a Python transport. Iris holds its own identity and history in the selected profile. Messages are decrypted for OpenCode and its configured model provider; encryption does not hide prompts from that provider. The plugin does not isolate agent tools from your computer. Use a separate container or machine when needed. No groups, attachments, telemetry, or automatic plugin downloads.

Only message text reaches the agent. To request a file inspection, paste the Hashtree link in the message body. A separate attachment is omitted. An agent with authorized local tools can follow the [file inspection procedure](https://github.com/irislib/iris-chat-rs/blob/main/docs/agents.md#read-a-hashtree-attachment).

[Source and releases](https://github.com/irislib/iris-chat-channels) · [Iris Chat](https://irischat.org)

During setup only, an approved CLI download comes from a tagged GitHub release and is checked against a bundled SHA-256. The CLI location is saved in the channel folder for future starts. Existing identities and installations are preserved; runtime never downloads software.
