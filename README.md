# Coreaudio Repair Utility

Coreaudio Repair Utility is a native macOS menu bar app that fixes intermittent crackling audio by restarting the Core Audio daemon with a single click.

## Problem

On some Macs, system audio occasionally becomes distorted or crackly. The manual fix is to open Terminal, remember the command, and run:

```sh
sudo killall coreaudiod
```

That works, but it is slower and more annoying than it should be, especially when the problem is recurring.

## Proposed Solution

Build a small redistributable macOS utility that lives in the menu bar and lets the user restart Core Audio immediately from a menu item.

The app should:

- Be a native macOS app written in Swift.
- Run primarily as a menu bar utility.
- Repair audio with one click.
- Support launch at login.
- Use a privilege model that does not require the user to type their password every time they trigger the repair action.

## Product Definition

The first version of Coreaudio Repair Utility is intentionally narrow in scope. It exists to do one job well: restart `coreaudiod` quickly and reliably from the macOS menu bar.

This project is being defined as a redistributable utility, not a one-off local script. That means the implementation should favor macOS-native patterns, predictable behavior, and a permission model suitable for end users.

## Core Requirements

- Single-click repair from the menu bar.
- Native Swift implementation for macOS.
- Launch-at-login support.
- Persisted authorization approach so the user is not repeatedly prompted for admin credentials.
- Clear success or failure handling for the repair action.

## Non-Goals

The initial project definition does not include:

- Keyboard shortcuts.
- Crackling detection or automatic repair triggers.
- Extra diagnostics, logging dashboards, or repair history.
- Broader audio troubleshooting features beyond restarting `coreaudiod`.

## Technical Direction

Because restarting `coreaudiod` requires elevated privileges, the app should not depend on repeated interactive `sudo` prompts. The project should instead be designed around a more durable macOS-native privileged execution approach appropriate for a redistributable app.

At a high level, the app will consist of:

- A lightweight menu bar UI.
- A repair action that triggers a privileged restart of `coreaudiod`.
- Launch-at-login integration.

## Platform

- Target platform: macOS.
- Initial support target: the latest stable macOS release available at implementation time.

## Success Criteria

The project succeeds if a user can install the app, allow the required privileged setup once, and thereafter fix crackling audio from the menu bar without needing to look up or retype the Core Audio restart command.

## Working Name

`Coreaudio Repair Utility` is the current project name.
