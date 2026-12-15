# Events Experiment

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

A routed-event scaffold connecting mouse events on a WPF Grid and its child Button.

Individual ITI WPF course task · Day 02, task 03.

## What It Does

- Wires preview (tunnelling) and bubbling mouse-event handlers on a Grid and its Button, plus the Button Click.
- Writes one line per handler to an on-screen event log, so the order is visible (log added on 15 Dec 2026).
- Keeps the commented `e.Handled = true` line as a teaching example.

## How It Works

1. Click the button with the left or right mouse button, or click the Grid around it.
2. Read the log: a left click ends in Button Click because the Button handles MouseDown itself; a right click bubbles from the Button up to the Grid.

## Technical Highlights

- Tunnelling
- Bubbling
- Handled events

## Scope and Limitations

- The log covers mouse-down and Click only; it is a learning tool, not a full event monitor.

**Model or data impact:** None; the log is held in memory.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![Event log after a left click, a right click and a click on the Grid](evidence/screenshots/events-log.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
