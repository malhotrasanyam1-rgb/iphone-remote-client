# iPhone Remote Client

Control your MacBook from your iPhone from anywhere in the world using just Safari.

## How It Works

1. Mac agent runs on your MacBook serving the screen on port 8000
2. iPhone opens this web app in Safari
3. Screen updates every 500ms via HTTP polling
4. Commands like clicks, keyboard, scroll go through the cloud relay

## How To Use

1. Open Terminal on your Mac and run: cd ~/iphone-remote && python3 server.py
2. Find your Mac IP by running: ipconfig getifaddr en0
3. Open Safari on iPhone and go to: http://YOUR_MAC_IP:8000
4. Enter password and start controlling your Mac

## Features

- Live screen streaming
- Tap to click anywhere on screen
- Right click and double click
- Keyboard input via Type button
- Scroll up and down
- Spotlight search shortcut
- Tab, Enter, Escape keys
- Quit any app remotely
- Password protection

## Default Password

MacRemote2026!

Change it in config.js

## Tech Stack

- Vanilla HTML CSS JavaScript
- HTTP polling for screen frames
- WebSocket for commands via relay
- FastAPI on Mac serves screen and static files

## Part Of The Mac Remote System

- mac-remote-relay — cloud WebSocket relay
- iphone-remote-client — this repo, iPhone web app
- iphone-remote — Mac agent runs locally on MacBook
