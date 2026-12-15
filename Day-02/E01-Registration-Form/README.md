# Registration Form

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

An event-driven WPF form example that enables submission only after its implemented field checks pass.

Individual ITI WPF course example · Day 02, example 01.

## What It Does

- Collects name, email, password, birth date, gender, country and terms acceptance.
- Re-evaluates validity as controls change and displays a completion message on Submit.

## How It Works

1. Complete the form fields and accept the terms.
2. Submit becomes available when the implemented checks pass.

## Technical Highlights

- Control events
- Code-behind validation
- Button enabled state

## Scope and Limitations

- Completion displays a message; it does not register an account or save a record.
- Email validation is basic, the password minimum is six characters, and no age or future-date rule is applied.

**Model or data impact:** Uses form state in memory without server submission.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![Filled form with the message Registration completed successfully!](evidence/screenshots/registration-submitted.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
