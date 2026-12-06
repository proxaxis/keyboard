# AGENTS.md

## Project Overview
This repository is for developing a custom Android keyboard application (IME) built on Android's `InputMethodService`.

## Tech Stack & Architecture
- Language: Kotlin
- Platform: Android (`InputMethodService` + `InputConnection`)
- Build System: Gradle (Android Gradle Plugin 8.x, JDK 17)
- Development Environment: Docker container (`Dockerfile.app`, `docker-compose.yml`)

## Development Environment Rules
- Do not use the `root` user inside the container; always run as the non-root user (`devuser`).
- Set `WORKDIR /app` inside `Dockerfile.app` rather than specifying `working_dir` in `docker-compose.yml`.
- Mount the Android project directory (`./app`) to `/app` and persist Gradle caches under `/home/devuser/.gradle`.
- Build debug APKs inside the container using `./gradlew assembleDebug`.

## Markdown Writing Rules (for Japanese Content)
When writing Japanese documentation, comments, or Markdown files in this project, strictly follow these formatting rules:
- Do not use `。`; use `. ` (a period followed by a space) instead.
- Do not use `「」`; use ` "" ` (double quotes with spaces before and after) instead.
- Do not use `・`; express lists or alternatives using words such as `や` or `または` instead.
- Do not use full-width parentheses `（）`; use half-width parentheses `()` instead.
- Avoid using `**` (bold formatting) unless strictly necessary.

## Coding & Contribution Guidelines
- Keep the IME architecture modular: separate keyboard UI/layout rendering, input/composing logic (`InputConnection`), and settings/dictionary management.
- Ensure all key events and text commits handle null `InputConnection` safely.
- Write clean, idiomatic Kotlin code and verify builds with `./gradlew assembleDebug` before finishing tasks.
