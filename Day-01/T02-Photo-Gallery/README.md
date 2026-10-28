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

- The current layout uses one local image path and eleven external image URLs, so image availability depends on those locations.
- It does not enumerate the supplied image folder or implement image selection, navigation or download.

**Model or data impact:** Displays configured images; no image-management operations are implemented.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
