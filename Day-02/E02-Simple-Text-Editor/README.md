# Simple Text Editor

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

A small WPF plain-text editor with file dialogs and live document statistics.

Individual ITI WPF course example · Day 02, example 02.

## What It Does

- Creates, opens and saves text documents through menu and toolbar actions.
- Displays character count, whitespace-separated word count and the current file path.

## How It Works

1. Create a document or open a text file.
2. Edit the text and inspect the live counts.
3. Save to the current path or select a destination.

## Technical Highlights

- File dialogs
- TextChanged events
- File I/O
- Code-behind state

## Scope and Limitations

- New, Open and Exit do not prompt to save unsaved edits.
- File I/O errors have no custom recovery interface; rich-text editing and explicit encoding selection are outside the scope.

**Model or data impact:** Reads and writes local text files.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
