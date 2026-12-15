# Unit Converter

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

An interactive WPF converter for a defined set of length, weight and temperature units.

Individual ITI WPF course example · Day 02, example 03.

## What It Does

- Supports metres, kilometres and centimetres; grams, kilograms and pounds; Celsius, Fahrenheit and Kelvin.
- Updates available units when the conversion type changes.
- Displays input-validation feedback and the calculated result.

## How It Works

1. Choose a conversion category and its source and target units.
2. Enter a numeric value and press Convert.

## Technical Highlights

- Selection events
- Numeric parsing
- Conversion functions

## Scope and Limitations

- Supports the listed units only and does not persist values.
- No physical-range validation, such as an absolute-zero temperature check, is implemented.

**Model or data impact:** Calculates and displays results in memory.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![100 Celsius = 212 Fahrenheit](evidence/screenshots/converter-100c.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
