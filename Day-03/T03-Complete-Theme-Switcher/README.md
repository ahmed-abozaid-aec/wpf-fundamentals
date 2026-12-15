# Complete Theme Switcher

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

A styled WPF registration-form exercise with an in-session light/dark palette toggle.

Individual ITI WPF course task · Day 03, task 03.

## What It Does

- Applies shared templates across the form controls.
- Updates six brush resources dynamically when the theme toggle is used.
- Keeps the validation-driven Submit workflow.

## How It Works

1. Switch between the light and dark palettes.
2. Complete the required form fields and invoke Submit.

## Technical Highlights

- DynamicResource
- Shared templates
- Resource precedence
- UI state

## Scope and Limitations

- The selected theme is not saved between sessions.
- The active implementation replaces brushes in memory; other supplied dictionaries are not the toggle's active mechanism.
- Submitting the form displays a message without registration or persistence.

**Model or data impact:** Updates the current window's appearance and form state.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![Filled form in light mode](evidence/screenshots/theme-light.png)

![The same form in dark mode](evidence/screenshots/theme-dark.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
