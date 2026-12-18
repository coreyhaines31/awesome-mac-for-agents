# Awesome Mac for Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A hand-curated list of native Mac apps that keep your Mac healthy and ready for AI agents like Claude Code, Codex, and Amp.

AI coding agents run long, use a lot of memory and disk, and need a Mac that stays awake, cool, and online. This list collects native Mac apps for that job, plus utilities that agents and scripts can drive. Tools are grouped by what they do and listed alphabetically within each category.

Each entry shows the license (Open source, Source-available, Free, Freemium, or Paid), the control surfaces the app documents for scripts and agents (CLI, MCP, Shortcuts, AppleScript, URL scheme), and a Homebrew install line when an official cask exists. Control surfaces are listed only when the maker's docs or source confirm them. Apps without an install line are not on Homebrew. Free means free and closed source, and Freemium means a free tier plus paid features.

Before installing anything, remember what macOS already ships with: `caffeinate` and `pmset` for sleep, `powermetrics` for power and thermals, and Activity Monitor for processes.

## Contents

- [Stay Awake](#stay-awake)
- [Disk and Storage](#disk-and-storage)
- [Memory and CPU](#memory-and-cpu)
- [Battery and Thermals](#battery-and-thermals)
- [Network](#network)
- [AI Usage and Spend](#ai-usage-and-spend)
- [Agent and Process Monitoring](#agent-and-process-monitoring)
- [Automation and Control](#automation-and-control)
- [Sandboxes and Virtual Machines](#sandboxes-and-virtual-machines)
- [Disclosure](#disclosure)

## Stay Awake

- [Amphetamine](https://apps.apple.com/us/app/amphetamine/id937984704) - Keeps your Mac awake with timed sessions and trigger-based rules. Free. Controls: AppleScript.
- [Clamshell](https://clamshell.dev) - Keeps a MacBook awake with the lid closed and no external display. Paid. Controls: Shortcuts. Install: `brew install --cask clamshell`.
- [Keep Mac Awake](https://keepmacawake.com) - Runs timed awake sessions, with a watchdog that restores normal sleep. Paid. Controls: CLI. Requires Apple silicon and macOS 26 or later.
- [KeepingYouAwake](https://keepingyouawake.app) - Menu bar wrapper around caffeinate that prevents sleep with one click. Open source. Install: `brew install --cask keepingyouawake`.
- [Lungo](https://sindresorhus.com/lungo) - Keeps your Mac awake from the menu bar, with timers. Paid. Controls: Shortcuts, URL scheme. Requires macOS 26 or later.
- [Midnight Oil](https://midnightoil.app) - Keeps your Mac awake so AI agents, builds, and downloads can finish (by Corey). Source-available. Controls: CLI. Install: `brew install --cask coreyhaines31/tap/midnightoil`.

## Disk and Storage

- [AppCleaner](https://freemacsoft.net/appcleaner/) - Uninstalls apps together with their leftover files. Free. Install: `brew install --cask appcleaner`.
- [CleanMyMac](https://macpaw.com/cleanmymac) - Removes junk files, caches, and unused apps to free disk space. Paid. Install: `brew install --cask cleanmymac`.
- [DaisyDisk](https://daisydiskapp.com) - Maps disk usage visually so you can find and delete large files. Paid. Install: `brew install --cask daisydisk`.
- [DevCleaner for Xcode](https://github.com/vashpan/xcode-dev-cleaner) - Reclaims storage used by Xcode caches, derived data, and device symbols. Open source. Install: `brew install --cask devcleaner`.
- [DiskForecast](https://diskforecast.com) - Forecasts when your disk fills up and reclaims space safely (by Corey). Source-available. Controls: CLI, MCP. Install: `brew install --cask coreyhaines31/tap/diskforecast`.
- [GrandPerspective](https://grandperspectiv.sourceforge.net) - Shows disk usage as nested rectangles to reveal large files. Open source. Install: `brew install --cask grandperspective`.
- [OmniDiskSweeper](https://www.omnigroup.com/more) - Lists files by size so you can find and delete the largest. Free. Install: `brew install --cask omnidisksweeper`.
- [OnyX](https://www.titanium-software.fr/en/onyx.html) - Runs maintenance tasks, clears caches, and verifies the system file structure. Free. Install: `brew install --cask onyx`.
- [Pearcleaner](https://github.com/alienator88/Pearcleaner) - Uninstalls apps and removes leftover files, with deep link automation. Source-available. Controls: CLI, URL scheme. Install: `brew install --cask pearcleaner`.

## Memory and CPU

- [iStat Menus](https://bjango.com/mac/istatmenus/) - Menu bar monitors for CPU, memory, disks, network, sensors, and battery. Paid. Install: `brew install --cask istat-menus`.
- [MenuMeters](https://github.com/yujitach/MenuMeters) - Menu bar meters for CPU, memory, disk, and network activity. Open source. Install: `brew install --cask menumeters`.
- [Spare](https://spareformac.com) - Shows CPU and memory use by app, project, and AI agent (by Corey). Open source. Controls: CLI, MCP. Apple silicon only. Install: `brew install --cask coreyhaines31/tap/spare`.
- [Stats](https://github.com/exelban/stats) - System monitor for the menu bar covering CPU, memory, disks, network, and sensors. Open source. Install: `brew install --cask stats`.

## Battery and Thermals

- [AlDente](https://apphousekitchen.com) - Limits the maximum battery charge percentage to protect battery health. Freemium. Controls: Shortcuts. Install: `brew install --cask aldente`.
- [coconutBattery](https://www.coconut-flavour.com/coconutbattery/) - Shows battery health, capacity, and charge cycle information. Freemium. Install: `brew install --cask coconutbattery`.
- [Macs Fan Control](https://crystalidea.com/macs-fan-control) - Monitors temperatures and controls fan speeds on Apple computers. Freemium. Install: `brew install --cask macs-fan-control`.
- [TG Pro](https://www.tunabellysoftware.com/tgpro/) - Monitors temperatures and controls fans, with command-line options for deployment. Paid. Controls: CLI. Install: `brew install --cask tg-pro`.

## Network

- [Little Snitch](https://www.obdev.at/products/littlesnitch/index.html) - Application firewall that shows and controls outgoing connections. Paid. Controls: CLI. Install: `brew install --cask little-snitch`.
- [LuLu](https://objective-see.org/products/lulu.html) - Firewall that blocks unknown outgoing connections. Open source. Install: `brew install --cask lulu`.
- [Proxyman](https://proxyman.com) - Captures and inspects HTTP and HTTPS traffic through a debugging proxy. Freemium. Controls: CLI, MCP. Install: `brew install --cask proxyman`.
- [Radio Silence](https://radiosilenceapp.com) - Network monitor and firewall that blocks apps from connecting. Paid. Install: `brew install --cask radio-silence`.
- [Tailscale](https://tailscale.com) - Connects your devices over a private WireGuard-based mesh network. Freemium. Controls: CLI. Install: `brew install --cask tailscale-app`.
- [WiFi Explorer](https://www.intuitibits.com/products/wifi-explorer/) - Scans, monitors, and troubleshoots nearby Wi-Fi networks. Paid. Install: `brew install --cask wifi-explorer`.
- [WiFi or ISP](https://wifiorisp.com) - Tells you whether slow internet is your Wi-Fi or your ISP (by Corey). Source-available. Controls: CLI, MCP. Install: `brew install --cask coreyhaines31/tap/wifiorisp`.

## AI Usage and Spend

- [Claude Usage Tracker](https://claudetracker.com) - Shows Claude session and weekly limits and API spend in the menu bar. Open source. Install: `brew install --cask hamed-elfayome/claude-usage/claude-usage-tracker`.
- [ClaudeBar](https://claudebar.tddworks.com) - Monitors usage quotas for Claude Code, Codex, and other AI coding assistants. Open source. Controls: URL scheme. Install: `brew install --cask claudebar`.
- [CodexBar](https://codex.bar) - Shows Codex and Claude Code usage limits and reset times in the menu bar. Open source. Controls: CLI. Install: `brew install --cask codexbar`.
- [Fuel Gauge](https://fuelgauge.app) - Forecasts when you will hit your Claude Code and Codex limits (by Corey). Source-available. Controls: CLI, MCP. Install: `brew install --cask coreyhaines31/tap/fuelgauge`.
- [Kill Cord](https://killcord.app) - Tracks API spend and enforces native spend caps from the menu bar (by Corey). Source-available. Install: `brew install --cask coreyhaines31/tap/killcord`.

## Agent and Process Monitoring

- [Agent Sessions](https://jazzyalex.github.io/agent-sessions/) - Browses, searches, and resumes Codex, Claude Code, and other agent sessions. Open source. Install: `brew install --cask jazzyalex/agent-sessions/agent-sessions`.
- [Clearpane](https://getclearpane.app/) - Explains every running process and answers "Safe to quit?" for each one. Freemium. Controls: CLI, MCP. Install: `brew install --cask telman03/tap/clearpane`.
- [cmux](https://cmux.com) - Ghostty-based terminal with vertical tabs and notifications for coding agents. Open source. Controls: CLI. Install: `brew install --cask cmux`.
- [Mac Monitor](https://github.com/Brandon7CC/mac-monitor) - Streams process, file, and network events from Endpoint Security. Open source. Controls: CLI. Install: `brew install --cask mac-monitor`.
- [ProcessSpy](https://process-spy.app) - Process monitor with command lines, environment variables, and finished-process history. Freemium. Install: `brew install --cask processspy`.
- [Sloth](https://sveinbjorn.org/sloth) - Lists open files, ports, and sockets for every running process. Open source. Install: `brew install --cask sloth`.

## Automation and Control

- [BetterDisplay](https://github.com/waydabber/BetterDisplay) - Manages displays and creates virtual screens, including on headless Macs. Freemium. Controls: CLI, Shortcuts. Install: `brew install --cask betterdisplay`.
- [BetterTouchTool](https://folivora.ai) - Customizes input devices and chains actions to automate your Mac. Paid. Controls: AppleScript, URL scheme, CLI. Install: `brew install --cask bettertouchtool`.
- [Ghostty](https://ghostty.org) - Fast terminal emulator with a native macOS interface. Open source. Controls: AppleScript. Install: `brew install --cask ghostty`.
- [Hammerspoon](https://www.hammerspoon.org) - Automates macOS with Lua scripts. Open source. Controls: CLI, URL scheme. Install: `brew install --cask hammerspoon`.
- [iTerm2](https://iterm2.com) - Terminal emulator with split panes, search, and a Python scripting API. Open source. Controls: AppleScript, URL scheme. Install: `brew install --cask iterm2`.
- [Karabiner-Elements](https://karabiner-elements.pqrs.org) - Remaps keyboard keys and mouse buttons, configured with JSON rules. Open source. Controls: CLI. Install: `brew install --cask karabiner-elements`.
- [Keyboard Maestro](https://www.keyboardmaestro.com) - Automates tasks with macros triggered by hotkeys, events, and scripts. Paid. Controls: AppleScript, URL scheme. Install: `brew install --cask keyboard-maestro`.
- [Raycast](https://www.raycast.com) - Launcher with extensions, script commands, and quick actions. Freemium. Controls: URL scheme. Install: `brew install --cask raycast`.
- [SwiftBar](https://swiftbar.app) - Builds menu bar items from scripts in any language. Open source. Controls: Shortcuts, URL scheme. Install: `brew install --cask swiftbar`.

## Sandboxes and Virtual Machines

- [OrbStack](https://orbstack.dev) - Runs Docker containers and Linux machines on macOS. Freemium. Controls: CLI. Install: `brew install --cask orbstack`.
- [Parallels Desktop](https://www.parallels.com/products/desktop/) - Runs Windows, Linux, and macOS virtual machines on a Mac. Paid. Controls: CLI. Install: `brew install --cask parallels`.
- [UTM](https://mac.getutm.app) - Runs virtual machines on macOS with QEMU or Apple virtualization. Open source. Controls: Shortcuts, AppleScript, CLI. Install: `brew install --cask utm`.
- [VirtualBuddy](https://github.com/insidegui/VirtualBuddy) - Runs macOS virtual machines on Apple silicon. Open source. Install: `brew install --cask virtualbuddy`.
- [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) - Runs virtual machines on a Mac, with a vmrun command-line utility. Free. Controls: CLI.

## Disclosure

Entries marked "(by Corey)" are Corey Haines' own apps. There are no affiliate, referral, or tracking links anywhere in this list. Listings cannot be bought, and placement is alphabetical.

## Contributing

Contributions are welcome. Read the [contributing guidelines](CONTRIBUTING.md) before opening a pull request.

---

Maintained by [Corey Haines](https://corey.co).
