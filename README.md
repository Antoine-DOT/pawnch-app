<p align="center"><img src="docs/icon.png" width="96" alt="Pawnch app icon"></p>

# Pawnch 貓拳

**Daily affirmations in traditional Chinese, made for Taiwan.** Pawnch is an
iPhone app that puts short, positive phrases in the app, on Home and Lock
Screen widgets, and in notifications.

→ [Download on the App Store (Taiwan)](https://apps.apple.com/tw/app/id6836873362) · [case study on my site](https://antoineleflon.com/en/projects/pawnch)

This repository is a showcase. The source code is private; this page explains
what the app does and how it is built.

<p align="center">
  <img src="docs/screenshots/1-today.jpg" width="18%" alt="Today's affirmation">
  <img src="docs/screenshots/2-widgets.jpg" width="18%" alt="Widgets on the Home Screen">
  <img src="docs/screenshots/3-lock.jpg" width="18%" alt="Widget on the Lock Screen">
  <img src="docs/screenshots/4-themes.jpg" width="18%" alt="Choosing themes">
  <img src="docs/screenshots/5-picker.jpg" width="18%" alt="Picking an affirmation">
</p>

<p align="center"><sub>Today · Home Screen widgets · Lock Screen · Themes · Picker (screenshots from the Taiwan App Store version)</sub></p>

## What it does

- **Discover**: affirmations picked from the topics and preferences chosen
  during onboarding.
- **Keep**: save a phrase as a favourite, or share it as a square or vertical
  image.
- **Return**: Home and Lock Screen widgets, then local notifications, bring
  the phrases back into the day.

The free version keeps affirmations, widgets, notifications and sharing. An
optional subscription opens the rest of the content.

## Product choices

- **Traditional Chinese first.** The app is written for Taiwan, with local
  references and a positive, direct, sometimes playful tone. It is not a
  translation from simplified Chinese.
- **The widget is the product.** The phrase should stay visible without
  opening the app.
- **No account.** The profile, favourites and settings stay on the iPhone.
  Pro access is managed anonymously.

## How it is built

| Layer | Choice |
| --- | --- |
| App | Native iOS, SwiftUI |
| Widgets | WidgetKit (Home Screen and Lock Screen) |
| Content | Affirmations in a bundled JSON file, versioned with the code |
| Subscription | RevenueCat on top of the App Store, with purchase restore |
| Analytics | PostHog, anonymous events |
| Backend | None |

Flows are checked in the iOS simulator, then purchases, widgets and release
candidates go through TestFlight on a real iPhone before each App Store
submission.

As with [Malun](https://github.com/Antoine-DOT/malun), most of the code is
written with AI coding agents (Claude Code and Codex). I own the product, the
content, the design and the reviews.

## Status

Version 1.0 has been live on the
[Taiwan App Store](https://apps.apple.com/tw/app/id6836873362) since
3 December 2026.

---

Built by [Antoine Leflon](https://antoineleflon.com).
