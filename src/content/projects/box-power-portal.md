---
order: 5
title: Box power portal
tagline: 'A small Windows app that turns a folder of PowerShell scripts into Start and Stop buttons for our cloud servers.'
summary: 'A Windows app that turns PowerShell scripts into Start and Stop buttons, with a live status light per server.'
when: '2026'
role: Designed and built it with Claude Code, from my manager's sketch
stack: [Node.js, HTML, CSS, JavaScript, PowerShell, AWS CLI]
metrics:
  - { value: '1', label: 'exe file, no installer' }
  - { value: '0', label: 'npm dependencies' }
  - { value: '15 s', label: 'status refresh' }
flowTitle: From script to button
flow:
  - { step: Drop a script, note: 'Any .ps1 file, on the shared section or your own' }
  - { step: The name decides, note: 'start and stop in two file names become one row with two buttons' }
  - { step: Click, note: 'The script runs as it would in PowerShell, with your own AWS keys' }
  - { step: Status light, note: 'The server state is read from AWS every 15 seconds' }
template: true
cover: /media/box-power-portal/portal.webp
coverAlt: 'The portal with a shared section and a personal section, one system running and one stopped'
shots:
  - { src: /media/box-power-portal/failure-and-stop.webp, alt: 'A failed run with its output open, and the question before a stop' }
  - { src: /media/box-power-portal/drop.webp, alt: 'Dragging a script onto the personal section' }
---

## What it does

- Start and stop cloud servers from one page instead of hunting for scripts.
- Drop a PowerShell script on the page and it gets its own buttons. No config.
- A shared section that is the same for everybody, and a personal one per laptop.
- A light per server shows running or stopped, so nobody leaves one on by accident.

## How it was built

- One Node file and one HTML page, packed into a single Windows exe. No framework.
- Existing scripts run unchanged, with each person's own AWS keys.
- It runs scripts, so it is locked down: local only, and only its own page can call it.
