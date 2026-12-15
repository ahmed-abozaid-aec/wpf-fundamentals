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

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![Two lines of notes; the status bar reads Chars: 124, Words: 24](evidence/screenshots/editor-typed.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
