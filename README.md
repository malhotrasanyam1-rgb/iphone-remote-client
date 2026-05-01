# iPhone Remote Client

Control your MacBook from any browser on your phone.

## What This Does

This is a web app that streams your Mac screen to your phone and lets you control it remotely. Tap to click, type text, scroll, and use keyboard shortcuts — all from your phone browser.

## Features

- Live Mac screen streaming
- Tap to click, right click, double click
- Keyboard input
- Scroll up and down
- Spotlight, Escape, Tab, Enter shortcuts
- Quit any app remotely
- Password protected

## Setup

Requires the Mac agent to be running locally. See the mac-remote-relay repo for full system architecture.

## Part Of The Mac Remote System

- **mac-remote-relay** — cloud WebSocket relay
- **iphone-remote-client** — this repo
- **iphone-remote** — Mac agent
