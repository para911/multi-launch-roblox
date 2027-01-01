# VVC Multi Launch

A Windows launcher for managing multiple Roblox accounts from one app. Each account gets its own browser session, so logging into one account does not overwrite another.

Farm Mode is included for lowering Roblox CPU, GPU, and memory usage during long sessions.

## Features

- Store multiple Roblox accounts with separate sessions
- Detect username, display name, avatar, and account status
- Launch one or several accounts at once
- Remove accounts and their local login sessions
- Real-time Farm Mode settings
- Headless Mode
- Resource saving presets: Balanced, High, Max, Custom
- Anti-AFK
- Auto Rejoin
- Restore Roblox settings when Farm Mode is turned off

## Requirements

- Windows 10 or Windows 11, 64-bit
- .NET Framework 4.8
- Microsoft Edge WebView2 Runtime x64
- Roblox Player with the `roblox-player:` protocol registered

`VVC-Setup.exe` checks and installs .NET Framework 4.8 and WebView2 automatically if they are missing.

## Install

1. Run `VVC-Setup.exe`.
2. Allow the UAC prompt.
3. Wait if Setup needs to download and install .NET or WebView2.
4. Choose an install folder, or keep the default `C:\Program Files\VVC Multi Launch`.
5. Setup creates a desktop shortcut and opens VVC.

If Windows asks for a restart after installing .NET Framework, restart first, then open `VVC Multi Launch.exe`.

To update, run the newer `VVC-Setup.exe`. Setup updates the same folder without removing accounts, profiles, or login history.

## How to Use

### Add an account

1. Click **Add account**.
2. Sign in to your Roblox account in the window that opens.
3. Wait for the username to be detected.
4. Click **Save account**.

### Launch a game

1. Check the accounts you want to use, or click **Launch** on an account card.
2. The Roblox home window opens.
3. Click **Play** on the game you want.
4. VVC matches the account with the new Roblox process.

To open multiple accounts, select several accounts and click **Launch selected**.

### Remove an account

Click **×** on the account card. The account and its local login session are removed.

## Farm Mode

Open **Farm settings**. Every change applies immediately, there is no Save button.

### Settings

- **Farm mode**: enables CPU, GPU, and memory saving for tracked Roblox processes
- **Headless mode**: hides the Roblox window and the white screen; Roblox keeps running in the background
- **Balanced / High / Max / Custom**: selects the resource saving level
- **Trim working set**: reduces memory held by Roblox periodically
- **Anti-AFK**: sends periodic input so the account is not marked as AFK
- **Auto Rejoin**: tries to rejoin if the game disconnects or the Roblox process closes

### Resource saving presets

| Preset | Effect |
| --- | --- |
| Balanced | Light saving, Roblox stays responsive |
| High | Stronger saving |
| Max | Strongest saving, Roblox runs slowest |
| Custom | Set FPS and other options manually |

With Farm mode on, the Roblox window is hidden and covered by a white screen. With **Headless mode** on, the white screen is hidden too and Roblox runs fully in the background.

Turning Farm mode off restores the Roblox window and normal CPU, GPU, and memory usage.

## Anti-AFK

Anti-AFK runs automatically when Farm mode and the Anti-AFK toggle are enabled. VVC sends periodic mouse movement and Space key presses to Roblox.

To check whether Anti-AFK is running, open:

```text
%LOCALAPPDATA%\VVC\VVC Multi Launch\logs\farm-inject.log
```

Example line:

```text
AntiAfk pid=1234 tick=1 key=SPACE posted=4 input=2
```

`posted` and `input` show whether Roblox and Windows accepted the input.

## Auto Rejoin

Auto Rejoin is active when Farm mode and the Auto Rejoin toggle are enabled. VVC will:

- relaunch the game if the Roblox process exits
- rejoin if the account is no longer in game while the Roblox process is still running

If Auto Rejoin or Farm mode is turned off, VVC stops relaunching the game.

## Account Data

Accounts, login profiles, avatars, and farm settings are stored in:

```text
%LOCALAPPDATA%\VVC\VVC Multi Launch
```

This data is kept when VVC is updated or reinstalled.

Useful logs:

```text
logs\farm-inject.log     Farm mode, Anti-AFK, Auto Rejoin log
logs\crash.log           VVC error log
```

## Notes

- Run VVC and Roblox at the same user permission level. Do not run Roblox as Administrator while VVC is not.
- Anti-AFK needs an active Windows desktop, not a locked screen.
- If a game has its own AFK system that ignores keyboard/mouse input, external Anti-AFK may not affect it.
- VVC does not inject scripts or DLLs into Roblox.
- VVC is unsigned, so Windows SmartScreen may warn on first launch.
- VVC is not an official Roblox product.
