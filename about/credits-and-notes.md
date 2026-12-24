---
description: Who makes Fuzzy Macro, what it is built on, supported systems and how versions are numbered.
---

# Credits and notes

## Credits

### Macro Inspiration:

* [Natro Macro](https://github.com/NatroTeam/NatroMacro)
* [Stumpy Macro](https://github.com/alaninnovates/bss-macro)
* [Existance Macro](https://github.com/existancepy/bss-macro-py)
* Developers: [Logan](https://github.com/LaganYT)
  * Based off code written by: [Existance](https://github.com/existancepy/bss-macro-py)
* Pattern Makers: Existance, NatroTeam, tvojamamkajenic, sev, dully176, chillketchup, Electro

## Notes

* This Macro runs on macOS and Windows (Windows is in beta). Linux support is not planned, for Linux use [BeeTuxMacro](https://github.com/painvision/BeeTuxMacro).
* Fuzzy Macro is built on top of Existance Macro, meaning you can easily transition to Fuzzy Macro. The settings and config works the same, think of Fuzzy Macro as a continuation project of Existance Macro. See [how they compare](fuzzy-vs-existance.md) and [how to migrate](../getting-started/migrating-from-existance-macro.md).
* The macro backend is written in Python while the frontend uses HTML/CSS/JS with eel as a communication layer.
* Version system uses the format Major.Minor.Bugfix, with an optional letter at the end for test versions. (Ex: 1.1.0 is newer than 1.1.0a - 1.1.0a is a beta version in this case)
