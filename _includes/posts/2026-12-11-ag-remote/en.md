> Project: [GXGLoveYoimiya/AG-Remote](https://github.com/GXGLoveYoimiya/AG-Remote)

## Why I Made This

Agents in Antigravity often run for a long time and frequently pause to ask for command approval or answers to questions. When I'm away from my PC, all I could do was wait. AG Remote lets me keep using Antigravity on my PC from my phone: watching the agent work, sending messages, handling approvals, and switching models, much as if I were sitting at my desk.

It has two parts:

- **Android app**: A native Compose UI, not a web wrapper.
- **PC service**: A small Node.js program that turns Antigravity's local API into something easy to use on a phone.

The phone and PC connect directly over [Tailscale](https://tailscale.com/), without passing through any third-party servers.

## Features

- **Conversations**: View, start, and continue conversations with live progress; supports Markdown, code blocks, tables, and math formulas.
- **Approvals**: Approve or deny the agent's commands and permission requests, and answer its questions.
- **Undo, side questions, sub-agents**: Optionally revert file changes when undoing a message; ask a separate question with the current context; view and stop sub-agents.
- **Input**: Camera, gallery, file attachments, `@` mentions, `/` slash commands, voice input, and live voice calls with Antigravity.
- **Models and permissions**: Switch models, thinking levels, and permission presets with two-way sync with the PC; check quota usage anytime.
- **Sidebar**: Matches the PC layout of pinned items, projects, and conversations; manage projects, automations (scheduled tasks), and plugins.
- **Built-in browser**: Multi-tab browsing, with the option to route traffic through the PC's network or the phone's.
- **PC live view**: Watch Antigravity's browser on the PC as a video stream and control it with a virtual mouse.
- **Notifications**: Push notifications when the agent finishes or needs confirmation.
- The UI supports 11 languages and offers multiple theme styles.

## Security

- The service only accepts connections from localhost and Tailscale addresses; the phone first exchanges a 6-digit pairing code for a token.
- The pairing page can only be opened locally on the PC.

## Requirements

- Windows 10/11 with Antigravity installed
- Android 10 or higher
- Tailscale installed on both PC and phone, signed in to the same account

## Download

Download the PC installer package and the app from [Releases](https://github.com/GXGLoveYoimiya/AG-Remote/releases). Extract the PC package, double-click `install.cmd`, and enter the address and pairing code from the pairing page in the phone app.

This is an unofficial project, not affiliated with Google, intended only for remotely controlling Antigravity on your own PC.
