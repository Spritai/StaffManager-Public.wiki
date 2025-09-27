# StaffManagerMC

**StaffManagerMC** is a Minecraft plugin for Spigot/Paper servers that helps manage and monitor staff activity. It tracks playtime, messages sent, and provides an HTTP API for remote data access.

---

## Features

- Track all staff members (online or offline)
- Record daily playtime per staff
- Keep a log of messages sent by staff
- HTTP API endpoints returning JSON:
  - `/staffs` : list all staff with status, UUID, total connections, average time, and active days
  - `/staffs/messages` : all messages sent by staff
  - `/staffs/playtime` : daily playtime for each staff
- Built-in commands:
  - `/staffmanager list` : shows currently online staff
  - `/staffmanager purge` : clears all staff data (messages + playtime)

---

## Installation

1. Place the `.jar` file into your server's `plugins` folder.
2. Start the server to generate configuration and data files (`messages.json`, `playtime.json`, `staffs.json`).
3. You need to configure the .env 

``API_URL=http://127.0.0.1:8080/staffs/``
``API_KEY_MINECRAFT=MON_SUPER_SECRET``

_Change the URL not yours_

4. Set your API token in `config.yml`:

   ```yaml
   api-token: "MY_SUPER_SECRET"



**Example of stored json code**

   ```json
[
  {
    "activeDays": 1,
    "averageTime": 15.0,
    "totalConnections": 1,
    "name": "Spritai",
    "online": true
  }
]