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

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
