# WPF Exercises

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square)
![WPF / XAML](https://img.shields.io/badge/WPF-XAML-5C2D91?style=flat-square)
![12 apps](https://img.shields.io/badge/apps-12-0a357f?style=flat-square)

Twelve small WPF apps, from desktop layouts to events and form checks, then reusable styles, control templates and a light and dark theme.

*Individual coursework. ITI BIM Automation Development Track, three-day WPF course. .NET 10.*

![Four of the 12 apps running: the photo gallery, the calculator, the button library and the form that switches to a dark theme](evidence/screenshots/wpf-exercises-demo.gif)

**[▶ Watch the 3-minute walkthrough on YouTube](https://youtu.be/ZcCeFdthwig)**: all 12 apps running live.

**[Read the full case study](https://ahmed-abozaid-aec.github.io/wpf-exercises/)** on the portfolio website.

## Exercises

### Day 01 — Desktop layout composition

| Exercise | What it demonstrates |
|---|---|
| [Task 01: Login Page Layout](Day-01/T01-Login-Page-Layout/README.md) | XAML layout, Grid and StackPanel, PasswordBox |
| [Task 02: Photo Gallery](Day-01/T02-Photo-Gallery/README.md) | ScrollViewer, WrapPanel, Image sizing and stretching |
| [Task 03: Application Shell](Day-01/T03-Application-Shell/README.md) | DockPanel, Menus and toolbars, Desktop UI composition |

### Day 02 — Events, form checks and interactive tools

| Exercise | What it demonstrates |
|---|---|
| [Example 01: Registration Form](Day-02/E01-Registration-Form/README.md) | Control events, Code-behind validation, Button enabled state |
| [Example 02: Simple Text Editor](Day-02/E02-Simple-Text-Editor/README.md) | File dialogs, TextChanged events, File I/O |
| [Example 03: Unit Converter](Day-02/E03-Unit-Converter/README.md) | Selection events, Numeric parsing, Conversion functions |
| [Task 01: Calculator](Day-02/T01-Calculator/README.md) | UI event handling, Operand state, Keyboard input |
| [Task 02: Form and Validation](Day-02/T02-Form-and-Validation/README.md) | Form events, Validation conditions, Control state |
| [Task 03: Events Experiment](Day-02/T03-Events-Experiment/README.md) | Tunnelling, Bubbling, Handled events |

### Day 03 — Reusable styles, templates and theme resources

| Exercise | What it demonstrates |
|---|---|
| [Task 01: Modern Button Library](Day-03/T01-Modern-Button-Library/README.md) | ResourceDictionary, ControlTemplate, Style inheritance |
| [Task 02: Form Styles](Day-03/T02-Form-Styles/README.md) | Control templates, Reusable resources, Placeholder triggers |
| [Task 03: Complete Theme Switcher](Day-03/T03-Complete-Theme-Switcher/README.md) | DynamicResource, Shared templates, Resource precedence |

## How it was checked

On 15 December 2026 all twelve were built with .NET 10 (0 warnings, 0 errors) and used live in the walkthrough video. Each exercise page shows screenshots from that run.

## Limits

- Course exercises, one skill each: the logic is in code-behind, with no MVVM and no tests. The MVVM work is in [Building Inspection Tracker](https://github.com/ahmed-abozaid-aec/wpf-building-inspection-tracker) and [Contact Manager](https://github.com/ahmed-abozaid-aec/wpf-contact-manager).
- The forms check the input and show a message; they do not save anything.
- Each exercise page states its own limits.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
