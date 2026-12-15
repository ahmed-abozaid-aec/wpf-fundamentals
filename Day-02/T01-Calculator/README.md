# Calculator

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

A WPF desktop calculator exercise combining button-driven arithmetic and keyboard input.

Individual ITI WPF course task · Day 02, task 01.

## What It Does

- Supports addition, subtraction, multiplication and division.
- Provides decimal entry, sign reversal, Clear and Clear Entry.
- Displays the pending operation and handles common numeric and editing keys.

## How It Works

1. Enter the first value, choose an operator and enter the second value.
2. Calculate the result using the buttons or supported keyboard controls.

## Technical Highlights

- UI event handling
- Operand state
- Keyboard input
- Numeric formatting

## Scope and Limitations

- Uses immediate two-operand calculations rather than a full expression parser.
- Keyboard chaining differs from button chaining; division-by-zero and repeated-operation behaviour are limited to the exercise implementation.

**Model or data impact:** Performs in-memory arithmetic without a calculation-history store.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![125 × pending above the display](evidence/screenshots/calculator-pending.png)

![The result 1000](evidence/screenshots/calculator-1000.png)

![Error after 9 ÷ 0](evidence/screenshots/calculator-error.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
