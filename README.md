# Aardarch

**Aardarch builds focused Android apps and developer tools.**

Our work includes custom live wallpapers and home-screen widgets, cross-platform code editing,
browser-based editing utilities, and the documentation and reference site for the projects.

## Apps

### Aardflex

[Aardflex](https://aardarch.github.io/aardflex/) is an Android app for creating custom live
wallpapers and home-screen widgets. It supports real-time weather, astronomy, clocks, countdowns,
custom data feeds, themes, fonts, icons, templates, effects, and XML-based definitions.

- [Join the open beta on Google Play](https://play.google.com/apps/testing/com.aardarch.aardflex)
- Android app source: [aardflex](https://github.com/aardarch/aardflex)
- Browser editor: [aardflex-web-app](https://github.com/aardarch/aardflex-web-app)
- [Aardflex documentation and references](https://aardarch.github.io/aardflex/)

The Android app uses Aardink for its code editing experience and can work with local or connected
folders. Aardflex also provides `.aardwp`, `.aardwg`, `.aardtheme`, and `.aardcmp` file types for
wallpapers, widgets, themes, and components.

## Developer tools

### Aardink

[Aardink](https://aardarch.github.io/aardink/) is an open-source code editor built with Compose
Multiplatform. It runs on Android, desktop (JVM), and the browser (Wasm), with VS Code-style
keyboard shortcuts and a Monaco-shaped API.

It includes syntax highlighting, multiple cursors, folding, find and replace, diagnostics,
completions, hover, formatting, inlay hints, code lenses, semantic highlighting, inline ghost text,
language servers, themes, a minimap, sticky scroll, and diff editing.

- Source: [aardink](https://github.com/aardarch/aardink)
- Maven Central: `com.aardarch:aardink`
- npm: [`@aardarch/aardink-web`](https://www.npmjs.com/package/@aardarch/aardink-web)
- Documentation: [aardarch.github.io/aardink](https://aardarch.github.io/aardink/)

### Aardflex web editor

The [Aardflex web app](https://github.com/aardarch/aardflex-web-app) is a client-side browser editor
for designing and previewing Aardflex wallpaper XML. It shares Aardflex-aware highlighting,
completions, hover information, diagnostics, and an Aardink-powered editing experience with the
Android app.

The app supports local folders, Google Drive, and OneDrive when configured, and runs entirely in
the browser for editing and previewing.

### Aardflex for Visual Studio Code

[aardflex-vscode](https://github.com/aardarch/aardflex-vscode) is the dedicated Visual Studio Code
editor extension project for Aardflex.

### Aardflex utilities

The [aardflex](https://github.com/aardarch/aardflex) repository also contains supporting tools:

- **Asset catalog**: builds and signs downloadable fonts, icon sets, and image resources.
- **Development file server**: serves local Aardflex files for development and testing.
- **Reference, sample, grammar, and release tools**: keep Android editor intelligence, documentation,
  templates, and release artifacts in sync.

## Website

[aardarch.github.io](https://aardarch.github.io/) is the public Aardarch website. Its Astro source
in [aardarch.github.io](https://github.com/aardarch/aardarch.github.io) covers:

- the Aardarch and Aardflex product pages;
- Aardflex open-beta information;
- Aardflex wallpaper and reference documentation;
- Aardink guides, API reference, migration guides, and change history;
- privacy, terms, and support information.

## Repositories

| Repository | Purpose |
| --- | --- |
| [aardflex-vscode](https://github.com/aardarch/aardflex-vscode) | Visual Studio Code extension |
| [aardink](https://github.com/aardarch/aardink) | Cross-platform code editor library |

## Contact

- Website: [aardarch.github.io](https://aardarch.github.io/)
