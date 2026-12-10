# Project Smoke

**Project Smoke** is an instant messaging app for Android with its own server written in Java. I built it in 2015 to learn Java, Android development and network programming. It is a personal prototype, not a finished product.

| Conversations | Bot chat | Group search |
| --- | --- | --- |
| ![My conversations](docs/screenshot-conversations.png) | ![Chat with the reminder bot](docs/screenshot-bot-chat.png) | ![Map-based group search](docs/screenshot-group-search.png) |

## What's inside

The repo has two parts:

| Folder | What it is |
| --- | --- |
| `IdeaProjects/Project Smoke/` | The **server**, in Java (IntelliJ IDEA project) |
| `Project Smoke Android/` | The **Android client** (Android Studio / Gradle) |

### Server

- Built on **Netty**, an asynchronous event-driven network framework.
- **Custom binary protocol** with its own opcodes, encoders and decoders, and event handlers for client messages.
- **Modular design**: the `master` module holds the core server: networking, protocol, modules, settings, logging, threading and lag/memory monitoring utilities. `proxy` and `chat` are the first scaffolding for splitting traffic into separate services later.
### Android app

- Native Android app in Java with sign-up by phone number and verification by SMS, call or app, using Google's **libphonenumber**.
- One-to-one and group conversations, conversation categories, map-based group search, group discovery, user profiles, an events section and a bot chat.
- Talks to the server over the same binary protocol, using shared codecs and handlers.
- Emoji support and a custom UI with animations, built with several open-source Android UI libraries.

More screens: [discover groups](docs/screenshot-discover-groups.png) · [chat](docs/screenshot-chat.png) · [conversation categories](docs/screenshot-categories.png)

## Tech stack

Java · Netty · Android SDK · Gradle · IntelliJ IDEA · Android Studio

## Running it

1. Open `IdeaProjects/Project Smoke/` in IntelliJ IDEA and run the `master` module (entry point in `com.smoke.core`).
2. Open `Project Smoke Android/` in Android Studio, point the app to the server's address and run it on an emulator or device.

> The project uses an older Android/Gradle setup, so recent versions of Android Studio may need the Gradle wrapper and SDK versions updated.

## What I learned

- Designing a network protocol from scratch: framing, opcodes, encoding and decoding.
- Asynchronous, event-driven servers with Netty.
- Structuring a server so its parts can later be split into separate services.
- Building a complete Android client that talks to my own back-end.

## Author

**Julián Reyes Lahoz**: [julianreyeslahoz.es](https://www.julianreyeslahoz.es/) · [LinkedIn](https://www.linkedin.com/in/juli%C3%A1n-reyes-lahoz-05702a266/)
