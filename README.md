# ggrp-agent

The program [Grandt Gruppe](https://www.grandtgruppe.com/) installs on each machine it watches. One small file written in Go, with nothing else to install.

## What it does
- Checks disks, memory, processor, services, databases, backups, websites, certificates and devices on the local network.
- Runs any Nagios plugin, reads any Prometheus exporter, and runs checks written for one client.
- Checks every minute. Reports every ten minutes when all is well, and at once when something fails.
- Saves its reports when the internet is down and sends them later.

## How it stays safe
- It opens no ports. It calls the server; nothing can call it.
- Each machine makes its own ID and its own Fernet key. Everything is sealed with that key and sent over HTTPS.
- The server can change how often it reports and which of our addresses it uses. It can't make it run anything.
- The owner can open a support session, for four hours at most. We can then ask from a fixed list of read-only questions, and every one is logged on the machine.

## Platforms
Linux packages (deb, rpm, pacman) are in use. Windows and Mac versions are being tested. Phones are planned.

## Source code
This project is private and the source isn't published here. This page exists to say what it is.

Part of [Grandt Gruppe](https://github.com/grandtashworth/grandtgruppe).

Copyright 2026 Grandt Ashworth. All rights reserved.
