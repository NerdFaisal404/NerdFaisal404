<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Faisal Ahmed. AI-Native Product Engineer. Mobile-first, full-stack, Certified Scrum Product Owner." src="assets/banner-light.svg" width="100%">
</picture>

I build products end to end. I start with the customer and the business case, decide what is worth building, then build and ship it myself across mobile, web and backend. AI agents do a lot of the typing; I own the decisions.

10+ years of production mobile work (POS, payments, consumer apps) · Certified Scrum Product Owner · 25+ products and tools built in 2026 · 6 apps live on Google Play · 100 pull requests to projects I don't own, including Flutter · 2,100+ contributions in the last year

![CSPO](https://img.shields.io/badge/Scrum_Alliance-CSPO-8250DF?style=flat-square)
![A-CSD](https://img.shields.io/badge/Scrum_Alliance-A--CSD-8250DF?style=flat-square)
![CSD](https://img.shields.io/badge/Scrum_Alliance-CSD-8250DF?style=flat-square)
![Google Associate Android Developer](https://img.shields.io/badge/Google-Associate_Android_Developer-1A7F37?style=flat-square)
[![Open to remote roles](https://img.shields.io/badge/Open_to-remote_roles-0969DA?style=flat-square)](https://www.linkedin.com/in/imdevfaisal)

## What I bring

<table>
<tr>
<td width="33%" valign="top">

**🧭 Product**

I start from the customer's problem, write the PRD and acceptance criteria, and own the backlog through to the release.

I think about the business too: pricing and paywalls, store listings in several languages, and which markets actually install.

</td>
<td width="33%" valign="top">

**🛠️ Engineering**

Mobile-first (Flutter, Swift, Kotlin) and full-stack (TypeScript, Next.js, Node.js, Python, MySQL, Firebase), from UI to API to store release.

10+ years in production: POS terminals, kiosks, payments, chat, offline sync.

</td>
<td width="33%" valign="top">

**🤖 AI-native**

I design how agents work on a codebase: AGENTS.md, skills, evals in CI, and risk tiers that keep a person in charge of payments, auth and data changes.

I pair-program every day, with people and with Claude Code, Codex and Cursor.

</td>
</tr>
</table>

## How I take ownership of a product

1. **Find the job to be done.** Who is stuck, what they do today, what they would pay for. [Boli](#what-ive-built-in-2026) started as a PRD, a curriculum and usability tests before any code was written.
2. **Decide and write it down.** PRD, user stories with acceptance criteria, and a short technical design for the risky parts.
3. **Build with agents, keep the judgment.** Agents plan, code and test. Payments, auth, data and anything irreversible wait for a person's approval.
4. **Ship it and run it as a business.** Release checks are automated, store listings are localized, subscriptions run through RevenueCat, and installs and reviews feed the next decision.

## What I've built in 2026

Most of these repos are private. I'm happy to walk you through any of them.

**AI products and developer tools**

| Product | Who it's for and what it does | Stack |
| --- | --- | --- |
| **Mobile Release Agent** | A desktop app for founders and makers who built an app with AI but don't know what the stores require. Agents check builds, signatures and listings, then upload to Play internal testing and TestFlight behind approval gates. | Python · Codex |
| **Blinto Marketing OS** | Multi-tenant marketing operations for growth agencies: agent teams under human leads, human-reviewed campaigns and usage controls. | TypeScript |
| **Boli for macOS** | Dictation for Bangla, Banglish and English that runs on the device. Nothing goes to the cloud. | Swift · local speech models |
| **Reel Studio** | Native macOS reel editor with offline production and frame-accurate FFmpeg export. | Swift · FFmpeg |
| **JonakiShot** | Native offline screen capture, recording, editing and export for macOS and Windows. | Swift |
| **Kheya Studio** | A macOS studio for English-to-Bangla learning reels and IELTS Speaking practice. | Swift |
| **app-social-growth-skills** | An agent skill that turns a Google Play app into localized, region-timed Pinterest, X and Instagram posts, renders the images and schedules them. [Public repo](https://github.com/NerdFaisal404/app-social-growth-skills) | Python · Claude Code |

**Apps from my studio, GNG Tech Studio** · [6 apps live on Google Play](https://play.google.com/store/apps/dev?id=8449310898275657078)

| Product | Who it's for and what it does | Stack |
| --- | --- | --- |
| **[DocumentFit](https://play.google.com/store/apps/details?id=com.gngtech.documentfit)** | Prepares PDFs for applications on the device: page review, file-size checks, and a Pro plan through RevenueCat. Live on Google Play. | Flutter |
| **[Smudge: Kids Coloring Games](https://play.google.com/store/apps/details?id=art.smudge.coloring)** | An offline coloring book for kids: 239 pictures, magic brushes and stickers. No ads, no in-app purchases, no tracking. Live on Google Play. | Android · Java |
| **Jonaki** | A private, on-device AI mood journal, iOS first. | Flutter |
| **Jonaki Menu** | A recipe keeper and meal log for iPhone, from PRD and design to app code. | SwiftUI |
| **ReelFlow** | Turns saved workout and yoga reels into follow-along routines on iPhone. | Flutter |
| **Private Video Archive** | Offline video compression, encrypted archives and recovery on iPhone. | iOS |
| **Boli** | Bangla-first English speaking practice for Bangladesh, built from product requirements, a curriculum and usability tests. | Flutter |
| **Tools for small businesses** | TipLedger for restaurant staff, ShiftSmart for nurses, ExtraWork for contractors, SeatPrint for event planners, Margin Calculator for independent sellers. Each one does one job for one kind of worker. | Flutter |
| **Puzzle games** | Live on Google Play: [MicroLogic](https://play.google.com/store/apps/details?id=com.gngtech.micrologicquest), [Rule Shift Lab](https://play.google.com/store/apps/details?id=com.gngtech.rule_shift_lab), [FAULTLINE PRO](https://play.google.com/store/apps/details?id=com.gngtech.falultline) and [Purrwheel Express](https://play.google.com/store/apps/details?id=com.gngtech.purrwheel). In development: Dispatch Desk and Mind Mix Arcade. Offline, no ads, localized (up to 13 languages, including Arabic and Turkish), with one-time unlocks and subscriptions through RevenueCat. | Flutter |
| **3D games** | Japan Circuit, an offline 3D racing game, and Comedy Journey, a Bengali and English 3D comedy adventure with branching stories. | Godot · JavaScript |
| **JTA Holidays** | Website and admin panel for a travel agency. [Live site](https://jta-holidays.vercel.app) | Next.js · MySQL |

## Agentic engineering at work

This was done in private company repos. A public, working version of the setup is in [ai-dlc-flutter-playbook](https://github.com/NerdFaisal404/ai-dlc-flutter-playbook).

| What | Where | Detail |
| --- | --- | --- |
| Risk-tiered AI workflow | CHEQ POS platform | Payment, auth, sync and data-contract changes need a written plan and a person's approval before an agent edits code |
| AGENTS.md and agent skills | CHEQ POS platform | The first AGENTS.md and skills for 9 core feature areas, with CI that keeps them in step with the code |
| Skill evals | CHEQ POS platform | Tests that each skill loads for the right prompts, run in CI and from an editor hook |
| Code-navigation MCP | CHEQ POS platform | Piloted Serena MCP for symbol-level navigation of a large Dart codebase |
| Multi-agent dev team | Math Monk | 6 Claude Code agents (lead, dev, QA, designer, reviewer, security) building in parallel git worktrees, pausing for my approval before irreversible changes |
| Agent-run iOS and Android work | SweetEscape | Build, test and release rules written for the agent; unit-test target back to green (74 tests); shared AI engineering skills with the team |

## Open source

100 pull requests to projects I don't own. Highlights from December 2026 ([see all](https://github.com/search?q=author%3ANerdFaisal404+is%3Apr+-user%3ANerdFaisal404&type=pullrequests)):

- **[Flutter](https://github.com/flutter/flutter)**, 8 pull requests in review across the framework and `flutter_tools`: a double detach when a two-dimensional viewport is removed ([#199279](https://github.com/flutter/flutter/pull/199279)), deactivated focus nodes staying in their former scope ([#199273](https://github.com/flutter/flutter/pull/199273)), revealing a read-only text field when it receives focus ([#199270](https://github.com/flutter/flutter/pull/199270)), keeping the focal point when wheel zoom interrupts a pan fling ([#199269](https://github.com/flutter/flutter/pull/199269)), and direct App Store uploads in `flutter build ipa` ([#199271](https://github.com/flutter/flutter/pull/199271)).
- **[Tilawa](https://github.com/yazinsai/tilawa)**, which follows Quran recitation from the microphone and flags mistakes. I made a stalled microphone start recoverable, handled microphone permission granted during startup, stopped listening after 30 seconds of silence, let the SDK take memorization ranges that cross surahs, made omission confirmation configurable, and clarified the word-verifier docs. 8 merged, 4 in review (shared runtime sessions, cross-surah passages, word alignment evidence, omission timing during the basmala).
- **[Finamp](https://github.com/finamp-app/finamp)**, the Jellyfin music player. 14 pull requests, 1 merged (the desktop application ID for Wayland windows); in review: disc navigation for multi-disc albums, selectable lyrics, playing the selected song from Android Auto search, finding offline albums by saved artist credits, and recovering from failed downloads.
- **[flutter_scene](https://github.com/bdero/flutter_scene)**, 3D rendering for Flutter. 7 pull requests in review, including world-space triplanar base color for PBR materials, depth-scaled hit ranges for screen-space reflections, and packaging the editor for Intel Macs.
- **[Anx Reader](https://github.com/Anxcye/anx-reader)**: fixed bookmarks for scanned PDF pages (in review).
- **[Mawaqit TV translations](https://github.com/mawaqit/mawaqit-tv-l10n)**, for the prayer-times screens in mosques. I fixed Arabic azkar counts in five locales, guarded the Crowdin sync against duplicate Kurdish azkar, and added Friday khutbah strings in English, Arabic and French. 3 in review.
- Earlier merged fixes in [result](https://github.com/higorlapa/result), [E-commerce-Complete-Flutter-UI](https://github.com/abuanwar072/E-commerce-Complete-Flutter-UI) and [MediaPicker](https://github.com/alhazmy13/MediaPicker).

**My public repos**

- [ai-dlc-flutter-playbook](https://github.com/NerdFaisal404/ai-dlc-flutter-playbook): my agentic setup as a working repo. One AGENTS.md for Claude Code, Cursor and Codex, a Light/Standard/Deep risk workflow, specialist agents and skill evals in CI.
- [mobile-release-skills](https://github.com/NerdFaisal404/mobile-release-skills): Codex and Claude Code skills for Android and iOS releases: Google Play, TestFlight, localized store assets and RevenueCat.
- [app-social-growth-skills](https://github.com/NerdFaisal404/app-social-growth-skills): an agent skill that plans, renders and schedules localized Pinterest, X and Instagram posts for a Google Play app, timed to each region's peak hours.
- [flutter-revenuecat-stores-skill](https://github.com/NerdFaisal404/flutter-revenuecat-stores-skill): an agent skill for Flutter subscriptions on Google Play and the App Store.
- [etsy-jewelry-skills](https://github.com/NerdFaisal404/etsy-jewelry-skills): Claude and Codex skills for Etsy listings and product photography.
- [Byte to Breach](https://github.com/NerdFaisal404/Security-Guide): an interactive first course in cyber security, with animated lessons, small labs and quizzes.
- [offline-first-mobile-app](https://github.com/NerdFaisal404/offline-first-mobile-app): offline-first sync in Flutter, with conflict resolution when several POS devices edit the same item offline.
- [mlkit-learning](https://github.com/NerdFaisal404/mlkit-learning): a voice expense tracker that parses on the device first and calls Gemini only when confidence is low.

## Experience

- **CHEQ (365 Retail Markets)**, Senior Software Engineer, Nov 2022 to Dec 2026. Feature lead on one Flutter codebase for POS terminals, handhelds and kiosks at stadiums (Inter Miami) and on cruise lines (Carnival), with payments on Adyen, Braintree and AMP. Brought AI-assisted development to the team.
- **SweetEscape**, contract, iOS and Android. Replaced a third-party chat SDK with our own REST and Socket.IO/FCM chat across four customer and photographer apps and a shared mobile SDK. Added Sentry crash and performance monitoring, Android 15 support for 16 KB pages, and shipped releases 3.22 to 3.24.
- **Math Monk**, contract, Flutter and Firebase, built with a six-agent Claude Code team.

## Toolbox

- **Product:** PRDs · user stories · backlog ownership · Scrum · ASO · pricing and paywalls with RevenueCat
- **Mobile:** Flutter/Dart · Swift/SwiftUI/UIKit · Kotlin/Jetpack Compose · Java
- **Full-stack:** TypeScript · Next.js · Node.js · Python · MySQL · SQLite · Firebase
- **AI:** Claude Code · Codex · Cursor · MCP · AGENTS.md and skills · skill evals · Gemini
- **Delivery:** Fastlane · GitHub Actions · Sentry · SonarQube · Play Console · App Store Connect

## Now

Open to remote roles where I own a product end to end: Lead or Staff Product Engineer, Founding Engineer, or Technical Product Owner on an AI product. Learning application security next.

📫 [LinkedIn](https://www.linkedin.com/in/imdevfaisal) · [imdevfaisal@gmail.com](mailto:imdevfaisal@gmail.com) · 📍 Dhaka, Bangladesh (UTC+6)
