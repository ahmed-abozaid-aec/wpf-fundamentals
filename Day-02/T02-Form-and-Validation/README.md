# Form and Validation

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

A WPF form task practising validation-driven interaction across several control types.

Individual ITI WPF course task · Day 02, task 02.

## What It Does

- Combines text, password, date, radio-button, country and terms controls.
- Keeps Submit disabled until the implemented checks pass and shows a success message when invoked.

## How It Works

1. Enter the required fields and accept the terms.
2. Use the enabled Submit button to display the completion message.

## Technical Highlights

- Form events
- Validation conditions
- Control state

## Scope and Limitations

- No record is persisted and no account is created.
- Invalid fields disable Submit rather than presenting field-specific explanations; no age or email-ownership checks are included.

**Model or data impact:** Updates interface state only.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![Filled form with the message Form Submitted Successfully!](evidence/screenshots/form-submitted.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
