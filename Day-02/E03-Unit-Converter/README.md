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

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
