# Photo Gallery

**C# · WPF · XAML**

[Back to the course index](../../README.md)

## Overview

A scrolling WPF image-layout exercise demonstrating wrapped tiles and consistent image presentation.

Individual ITI WPF course task · Day 01, task 02.

## What It Does

- Defines twelve 150-by-150 image tiles.
- Combines wrapping, scrolling, borders and UniformToFill image stretching.

## How It Works

1. Open the window and inspect how the tiles wrap within the scrollable area.

## Technical Highlights

- ScrollViewer
- WrapPanel
- Image sizing and stretching

## Scope and Limitations

- One picture ships inside the app (`Images/`, built in as a resource since 15 Dec 2026); the other eleven load from picsum.photos, so they need internet.
- It does not enumerate the supplied image folder or implement image selection, navigation or download.

**Model or data impact:** Displays configured images; no image-management operations are implemented.

## Validation and Evidence

Built with .NET 10 on 15 Dec 2026: 0 warnings, 0 errors. The app was run and used live for the course walkthrough video; the screenshots below come from that run (made-up input only).

![Twelve photo tiles in three rows of four](evidence/screenshots/gallery.png)

![The same tiles wrapped into three columns in a narrower window](evidence/screenshots/gallery-narrow.png)

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
