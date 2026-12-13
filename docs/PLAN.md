# NIC Manager: plan

A small tray tool for switching network adapter settings and watching a
list of hosts, rewritten in C++ against the plain Win32 API.

## 1. GUI sketch

300 px wide (scaled with DPI). The window grows with its content and only
scrolls when it would be taller than the desktop work area. It sits next
to the tray, grows upwards, and remembers where you dragged it.

```
┌──────────────────────────────┐
│ NIC Manager               ✕  │  title strip (drag to move, ✕ hides to tray)
│ ADAPTERS                     │
│▌Ethernet                  ›  │  green bar = connected
│▌192.168.1.57                 │
│▌Lab USB                   ⌄  │  expanded entry (only one at a time)
│▌10.10.0.5 (...)              │  "(...)" = more than one address
│   Enabled              [●━]  │  switch
│   Device                     │
│    USB 3.0 Gigabit Ether…    │
│   DHCP                 [━○]  │
│   IP address / subnet     +  │  + only while DHCP is off
│    10.10.0.5/16           ✎  │  double-click or ✎ edits inline
│    172.16.4.20/24      ✎  🗑  │  first address can't be removed
│   Auto DNS             [━○]  │  only switchable while DHCP is on
│   DNS servers                │
│    10.10.0.1           ✎  🗑  │
│    1.1.1.1             ✎  🗑  │
│   Gateways                +  │
│    10.10.0.1           ✎  🗑  │
│▌WiFi                      ›  │  red bar = not connected
│▌Not connected                │
│▌Bluetooth                 ›  │  grey + dimmed text = disabled
│▌Disabled                     │
│ HOSTS                     +  │
│▌10.0.0.5        +  ✎  🗑   ⌄  │  icons appear on hover; green = ping ok
│   ▶ RDP admin@10.0.0.5  ✎ 🗑  │  click runs the action
│▌nas.local                    │  red = ping failed
├──────────────────────────────┤
│ [net] [dns] [dhcp]  ◌ Apply… │  shortcuts + busy spinner / status
└──────────────────────────────┘
```

Right-click on an adapter: **Save IPv4 config as preset…**, **Apply preset ▸**, **Refresh**.

Tray icon: left click shows/hides. Right click opens **Show/Hide**, **Edit IPv4 presets…**, **Ping cycle ▸** (100 ms … 10 s, Custom 1–10000 ms), **Always on top**, **Minimize to tray**, **Exit**.

Bottom bar: open the classic Network Connections window (`control ncpa.cpl`), flush the DNS cache (`ipconfig /flushdns`), and renew DHCP (`ipconfig /renew`, for the expanded adapter or for all of them).

Run `NicManager.exe --demo` to see the real UI with sample adapters.

### Colour theme (flat dark)

| Role | Hex |
|---|---|
| Window background | `#1E1F22` |
| List row | `#27292D` (hover `#32353A`) |
| Expanded detail area | `#222427` |
| Edit fields | `#161719` |
| Border / separators | `#3A3D42` |
| Text / secondary / disabled | `#E6E6E6` / `#9AA0A6` / `#5F6368` |
| Accent (switch on, spinner) | `#4C9AFF` |
| Connected / ping ok | `#3FB950` (row tint `#223327`) |
| Not connected / ping failed | `#F85149` (row tint `#382526`) |
| Disabled | `#6E7681` |

All colours live in `src/theme.h`. The font is Segoe UI, and the icons come from Segoe MDL2 Assets, which ships with every Windows 10 and 11 install, so there are no image files.

## 2. C++ or Rust?

**C++.** Both compile to native code that is equally fast for this job. The
speed you will notice comes from the design, not the language: the UI
thread never waits on the network, and every slow call runs on a worker.

C++ wins on practical grounds:

- Win32, IP Helper, SetupAPI and the shell APIs are C APIs. In C++ you call them directly, and every Microsoft sample and doc applies one to one. In Rust (`windows-rs`) you would write the same calls inside `unsafe` blocks, with more ceremony and a heavier build.
- An owner-drawn Win32 window is mostly straightforward GDI code, where Rust's safety guarantees add little.
- The result is a single exe of about 1.3 MB, with no runtime and no dependencies beyond Windows' own DLLs.

Rust would be the better choice if the tool grew a lot of parsing or concurrent logic. For a small GUI tool that wraps system calls, it is not.

## 3. VS Code

VS Code works well for this. It edits, builds through CMake Tools, and debugs. The default presets use the MSYS2 GCC toolchain in `C:\msys64`. MSVC presets are there too, if you ever install the Visual Studio Build Tools.

1. In an **MSYS2 UCRT64** shell, install CMake, Ninja and gdb next to the g++ you already have:
   `pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja mingw-w64-ucrt-x86_64-gdb`
   For 32-bit builds, also install `mingw-w64-i686-gcc mingw-w64-i686-ninja`, which go into `C:\msys64\mingw32`.
2. In VS Code, install **C/C++** (`ms-vscode.cpptools`) and **CMake Tools** (`ms-vscode.cmake-tools`). `.vscode/settings.json` points CMake Tools at `C:/msys64/ucrt64/bin/cmake.exe`.
3. Open the folder and run **CMake: Select Configure Preset**:
   - `mingw-x64-debug` / `mingw-x64-release`: 64-bit builds.
   - `mingw-x86-release`: 32-bit build, for Windows 10 32-bit.
   - `mingw-x64-noadmin`: a build that doesn't request elevation, for debugging the UI.
   - `msvc-x64` / `msvc-x86`: only if VS 2022 Build Tools are installed.
4. Build with **F7** (or *CMake: Build*). Debug with **F5**, which uses gdb from MSYS2.

The normal build's manifest uses `highestAvailable`: administrators get the UAC prompt (netsh needs elevation to change adapters), standard users start without one. To debug that build elevated, start VS Code as administrator. Otherwise, use the `mingw-x64-noadmin` preset (`asInvoker`): the UI, ping list and presets all work, and the adapter settings are read-only.

At start `netcmd::CurrentRights()` sorts the process into three levels. *User*: not elevated; adapter toggles, edit buttons, "Renew DHCP", "Apply preset" and "Trust signing certificate" are disabled. *Elevated*: elevated, but the token's account differs from the session user (`WTSQuerySessionInformation`), as with Intune EPM, which elevates under a virtual account; everything works except the start task, since schtasks would register it for that account and fails on the principal. *Admin*: the session user's own elevated token; everything, including the start task and its upgrade at start. Running `NicManager.exe --demo` shows sample adapters and only simulates commands, which is handy for UI work.

From a terminal:

```
cmake --preset mingw-x64-release
cmake --build --preset mingw-x64-release
build\mingw-x64-release\NicManager.exe
```

## 4. Frameworks and libraries

**No framework and no third-party code.** Everything comes from the Windows SDK:

| Need | API / library |
|---|---|
| Window, drawing, menus, tray | user32, gdi32, shell32 (`Shell_NotifyIcon`) |
| Tooltips, inline edit subclassing | comctl32 v6 |
| Dark title bar / controls, Win11 corners | dwmapi, uxtheme |
| Adapter list incl. disabled ones | SetupAPI + cfgmgr32 (`CM_Get_DevNode_Status`) |
| Addresses, gateways, DNS, DHCP server, change notifications | iphlpapi (`GetAdaptersAddresses`, `NotifyIpInterfaceChange`, …) |
| Ping | iphlpapi `IcmpSendEcho`, ws2_32 `GetAddrInfoW` |
| Changing settings | `netsh.exe` / `ipconfig.exe` child processes with a timeout |
| Settings | advapi32 registry, crypt32 DPAPI for stored passwords |
| Preset files | small built-in JSON reader and writer (`src/json.cpp`) |
| Open/save dialogs | comdlg32 |

I thought about a GUI framework (Qt, wxWidgets, Dear ImGui) and decided
none is needed. The flat look is easier to get exactly right with
owner-drawing, and a framework would add 10 to 30 MB and a deployment
step. One visual compromise: the few modal dialogs (action editor, preset
list, name prompt) use standard controls with a dark theme applied. On
Windows 10 builds older than 1809 their buttons stay light. If you want
those dialogs fully custom-drawn too, that's the one place I'd discuss
doing more.

## 5. Implementation notes

### Threads

- **UI thread:** layout, painting and input. It never blocks.
- **Adapter monitor:** one thread. It wakes on IP interface, address and route change notifications, and polls every 2 s to catch enable/disable and cable changes. It posts a new snapshot only when something changed, and posts nothing while you are editing a field, so rows don't move under the cursor.
- **Pinger:** one thread per host. Each one resolves the name (cached for 30 s), sends `IcmpSendEcho` with a 1 s timeout, posts the result, then waits for the ping cycle. A down host never delays the others.
- **Exit:** after the message loop, `main` ends the process with `TerminateProcess`, so no worker thread (job, ping, DNS lookup, adapter query) can keep it alive. Child processes started by `RunProcess` (netsh, ipconfig, schtasks) sit in a kill-on-close job object and die with it. Clients started by actions (mstsc, ssh, VNC, browser) are not in that job and stay open.
- **Command job:** one worker at a time. While it runs, the spinner shows and other commands are refused. A single netsh/ipconfig call is killed after 20 s, and a whole job after 60 s.

### How changes are applied

Each edit builds the complete new IPv4 configuration and applies it with netsh:

```
netsh interface ipv4 set address name="X" source=static address=A mask=M gateway=G1 gwmetric=0
netsh interface ipv4 add address name="X" address=A2 mask=M2            (more addresses)
netsh interface ipv4 add route prefix=0.0.0.0/0 interface="X" nexthop=G2 store=persistent   (more gateways)
netsh interface ipv4 set dnsservers name="X" source=static address=D1 register=primary validate=no
netsh interface ipv4 add dnsservers name="X" address=D2 index=2 validate=no
netsh interface ipv4 set address name="X" source=dhcp / set dnsservers ... source=dhcp
netsh interface set interface name="X" admin=enabled|disabled
```

The commands are not localized. Only their output is, and the tool shows that output only when something fails.

Behaviour I chose where your list left it open:

- Switching DHCP off keeps the currently assigned address, gateway and DNS as the static configuration. If there is no address, it asks for one inline first.
- Switching DHCP on also switches DNS back to automatic. Auto DNS off keeps the current DNS servers as static ones.
- Your list gave the DNS rows a switch and a trash icon. I read the switch as a pencil, so DNS servers are edited like IPs, and only while Auto DNS is off.
- Gateways get a trash icon too, because a gateway is optional. Each list has a + in its caption to add an entry, shown only while that list is editable. DNS is limited to two servers.
- Presets also have **Apply preset ▸** in the adapter context menu, because saving them is only half the job. Hovering an entry shows the preset's configuration in a tooltip (menus have none of their own: a tracking tooltip follows `WM_MENUSELECT`).
- Address input accepts `10.0.0.5/16`, `10.0.0.5 255.255.0.0` or `10.0.0.5` (which means /24).
- Hosts accept a plain IPv4 address or an RFC 1123 host name: a single label (`nas01`) or a domain name whose top-level label starts with a letter (`srv.example.com`). `10.0.0`, `010.0.0.1`, `192.168.1.5a`, `a..b` and `bad_host` are rejected. Hosts saved by earlier versions are loaded with the older, looser rule so none is lost.

### Storage (`HKCU\Software\NicManager`)

| Value | Type | Content |
|---|---|---|
| `PingCycleMs` | DWORD | 100–30000, default 5000 |
| `WindowX`, `WindowY` | DWORD | last position |
| `AlwaysOnTop` | DWORD | 0/1 |
| `TightVncPath` | SZ | tvnviewer.exe path, edited in the VNC action dialog |
| `CerhostPath` | SZ | cerhost.exe path, edited in the cerhost action dialog |
| `MinimizeToTray` | DWORD | 1 (default): tray only, minimize hides; 0: taskbar button too |
| `ExpandedAdapter` | SZ | GUID of the expanded adapter, expanded again at the next start if it still exists |
| `HiddenAdapters` | SZ | GUIDs of hidden adapters, `;`-separated (adapter context menu "Hidden") |
| `ShowHidden` | DWORD | 0/1, bottom bar eye button: list hidden adapters anyway, dimmed |
| `Design` | DWORD | tray menu Design: 0 Standard (green/red), 1 Color-blind friendly (blue/orange) |
| `HostGroups` | SZ | JSON: host groups (name, ping on/off, expanded); hosts refer to them by index |
| `Hosts` | SZ | JSON: hosts (name, address, ping on/off, group index) and their actions, which connect to the host address; passwords DPAPI-encrypted (`"dpapi:…"`) |
| `Presets` | SZ | JSON, the same format as the export file |

Preset export file:

```json
{
  "format": "nic-manager-ipv4-presets",
  "version": 1,
  "presets": [
    { "name": "Lab", "dhcp": false, "autoDns": false,
      "addresses": [{ "ip": "10.10.0.5", "prefix": 16 }],
      "gateways": ["10.10.0.1"], "dns": ["10.10.0.1", "1.1.1.1"] }
  ]
}
```

Import (preset dialog, or tray menu Import > Presets) validates every address and replaces presets that have the same name. In the preset dialog a click toggles a preset; Export takes the selected ones, or all when none is selected.

Host export file (right-click on the HOSTS header, a group or a host > Export):

```json
{
  "format": "nic-manager-hosts",
  "version": 1,
  "groups": [{ "name": "Office", "ping": true, "expanded": true }],
  "hosts": [
    { "name": "NAS", "address": "nas.lan", "ping": true, "group": 0,
      "actions": [{ "type": "browser", "url": "https://nas.lan:5001" }] }
  ]
}
```

`group` is an index into `groups`, -1 for the top level. A single-host export has no `groups` and no `group`. Passwords stay DPAPI-encrypted, so they only decrypt for the same Windows user on the same PC. Import (tray menu Import > Hosts) replaces groups and hosts with the same name (case-insensitive) by the file's version; a host without `group` keeps the group it already has.

Full backup (tray menu Export > All, Import > All):

```json
{ "format": "nic-manager-backup", "version": 1,
  "settings": { "pingCycleMs": 5000, "alwaysOnTop": false, "minimizeToTray": true, "design": 0,
                "tightVncPath": "", "cerhostPath": "" },
  "groups": [ ... ], "hosts": [ ... ], "presets": [ ... ] }
```

`groups`, `hosts` and `presets` have the same form as in the host and preset files, so Import > Hosts and Import > Presets also read a backup. Import > All merges hosts, groups and presets by name like those imports, and takes the options from the file; a program path is only taken when the file has one. Window position and hidden adapters belong to the PC and are not part of the backup.

### Subnet scans

Each adapter IP address row has a scan button (magnifier) that offers ARP, ping or a TCP port check of that address's subnet, limited to /20 or smaller (larger subnets show a hint instead; /23 to /20 show a note that the scan takes longer, and get 256 parallel probes and a 10 minute limit instead of 3). `src/scan.cpp` needs no external tool, no Npcap and no administrator rights. It probes 64 addresses at a time, one try each:

| Scan | Probe per address |
|---|---|
| ARP | `SendARP` from the row's own address (local subnet only, gives the MAC) |
| Ping | `IcmpSendEcho`, 1 s timeout |
| TCP port | non-blocking `connect`, 1 s timeout; only open ports count |

After the probes, ping and TCP hits get their MAC from the ARP table (`GetIpNetTable2`), every MAC gets a vendor from the embedded IEEE OUI table (`res/oui.bin`, built by `tools/make-oui.py`; locally administered MACs show "(random MAC)"), and names come from `GetNameInfoW` (DNS, NetBIOS, LLMNR), 16 lookups at a time.

The bottom bar counts the addresses done ("37/254"). While a scan runs, its scan button turns into X, which stops it. Stopping, or the 3-minute limit, still opens the list with the hosts found so far, sorted by address. The list's "Add selected to ping list" and "Add all to ping list" buttons add hosts (name = reverse DNS name if any) and skip addresses already listed.

### Actions

`src/actions.cpp` starts the clients and returns at once:

- **RDP:** writes `%TEMP%\NicManager\<host>.rdp` (UTF-16, only clipboard redirection, password as a DPAPI blob in `password 51:b:`), starts `mstsc` with it and deletes the file after 30 s.
- **SSH:** opens a console with Windows OpenSSH (`ssh -p <port> user@host`). Before each connect, `ssh-keygen -R` removes the host's stored key, so a reinstalled device with a new key connects (accept-new stores the new key) instead of failing with "REMOTE HOST IDENTIFICATION HAS CHANGED". The password reaches ssh through `SSH_ASKPASS`, which points to NIC Manager itself (OpenSSH 8.4 or later).
- **VNC:** `tvnviewer -host= -port= -password=` with the TightVNC path from the settings.
- **Browser:** the URL in the default browser (`http://` is added when no scheme is given).
- **cerhost:** `"<CerhostPath>" "<host>"`. The stored password is not passed; right-click the action > **Copy password** to paste it.

Right-click on an action with a stored password: **Copy password** (clipboard formats `CanIncludeInClipboardHistory` and `CanUploadToCloudClipboard` set to 0, so it stays out of Win+V history and cloud sync).

### Source map

| File | Purpose |
|---|---|
| `src/main.cpp` | entry point, single instance, `--demo` switch |
| `src/mainwindow.*` | owner-drawn window, layout, input, inline editing, tray, menus |
| `src/netinfo.*` | adapter enumeration and change monitor |
| `src/netcmd.*` | netsh/ipconfig runner with timeouts |
| `src/pinger.*` | per-host ping threads |
| `src/settings.*` | registry, DPAPI, JSON mapping, file I/O |
| `src/dialogs.*` | action editor, preset manager, text prompt |
| `src/ipaddr.*`, `src/json.*` | validation and JSON |
| `src/actions.*` | RDP (temp .rdp + mstsc), SSH (Windows OpenSSH + askpass), TightVNC, Browser, cerhost |
| `src/scan.*` | subnet scans (ARP, ping, TCP port), MAC vendors, names |
| `src/theme.h`, `src/model.h` | colours, data types |
| `res/` | dialog templates, manifest (elevation, DPI, common controls v6) |

## 6. What was verified, and what wasn't

- **Verified:** the code compiles without warnings for 64-bit and 32-bit Windows (MinGW-w64 GCC 13, `-Wall -Wextra`). The exe links only Windows system DLLs. Unit checks for address, host name and JSON parsing, and for the preset round-trip, pass. Under Wine, the window, tray icon, host add/validate/edit, ping colouring, the action dialog, registry persistence, the expanded adapter view (demo data), inline IP editing and the busy spinner all work.
- **Not verified:** a real Windows run, an MSVC build, and the actual netsh changes against real adapters. Neither was possible from here. Those need a first run on your machine, ideally against a spare or USB adapter. MSVC is stricter about some things and may raise a few `/W4` warnings. Please send me any build errors and I'll fix them.
