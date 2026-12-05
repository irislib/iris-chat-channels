# Iris Chat for nanobot

Connect nanobot to [Iris Chat](https://irischat.org), Signal-like messaging over Nostr Double Ratchet without phone numbers or signup.

[Download Iris Chat](https://irischat.org/) on your phone or computer. Open the app, copy your public user ID, and create an invite link. Enter both during setup on the computer running nanobot.

Install into the same Python environment as nanobot:

```sh
python -m pip install 'https://github.com/irislib/iris-chat-channels/releases/download/v0.2.1/iris_nanobot-0.2.1-py3-none-any.whl#sha256=58ddeecf92173aa26209e09249e1842153608aaa321315a118f1f4b46348a06b'
python -m nanobot.channels.iris.setup --state "$HOME/.local/share/iris-channels/nanobot"
```

Add to your nanobot configuration, using the absolute state path printed by setup:

```json
{"channels": {"iris": {"enabled": true, "stateDir": "/absolute/path/to/iris-profile", "streaming": false}}}
```

Start or restart `nanobot gateway --foreground`. The channel is discovered natively; no core patch is required. Requires nanobot 0.4.0, its supported Python version, macOS/Linux (or WSL). Setup reuses the Iris CLI or offers to install the tested CLI release for you, with no administrator access or PATH changes. Automatic installation supports Apple Silicon/Intel Macs and x86_64 Linux; other systems need a compatible [Iris CLI](https://irischat.org/#command-line-interface).

Keep Iris online for first contact; never enter your personal secret key. Only the paired contact can send tasks or receive replies. The channel supports text, seen receipts, and typing while busy. Incoming messages are processed one at a time. Remote tool approval and cancellation while a turn is running are not supported; use nanobot's normal controls.

Preserve the private state directory across updates. One gateway may use each profile. Interrupted turns are reported without rerunning tools. Iris stores its own keys and history locally; nanobot and its configured model receive plaintext prompts. This channel does not isolate agent tools from your computer. No groups, attachments, telemetry, or automatic plugin downloads.

Only message text reaches the agent. To request a file inspection, paste the Hashtree link in the message body. A separate attachment is omitted. An agent with authorized local tools can follow the [file inspection procedure](https://github.com/irislib/iris-chat-rs/blob/main/docs/agents.md#read-a-hashtree-attachment).

[Source and releases](https://github.com/irislib/iris-chat-channels) · [Iris Chat](https://irischat.org)

During setup only, an approved CLI download comes from a tagged GitHub release and is checked against a bundled SHA-256. The CLI location is saved in the channel folder for future starts. Existing identities and installations are preserved; runtime never downloads software.
