# IV Wallet Maintained

**An independently maintained continuation of Ivy Wallet for Android.**


\


IV Wallet Maintained is an independent continuation of the original **Ivy Wallet** Android application. The goal is to keep this open-source project useful, stable, secure, and compatible with modern Android versions.

This project builds upon the original work by the Ivy Wallet developers and community. It is maintained independently and is not an official continuation or release from the original developers.

## About Ivy Wallet

Ivy Wallet is a free and open-source personal finance and money management application for Android, written using Kotlin and Jetpack Compose.

It works as a manual expense tracker, helping you manage your finances without relying on spreadsheets.

With Ivy Wallet, you can keep track of questions like:

1. How much money do I have in total?
2. How much did I spend this month, and what did I spend it on?
3. How much can I spend while still meeting my financial goals?

The original app is known for its clean user interface, simplicity, and customization options.

## Project Goals

The focus of this continuation is maintenance and long-term reliability.

- **Bug fixes:** Address existing issues and improve app stability.
- **Android compatibility:** Keep the app working on newer Android versions and devices.
- **Dependency updates:** Maintain libraries, Gradle plugins, and build tools.
- **Security:** Address relevant security vulnerabilities and outdated components.
- **Data integrity:** Pay special attention to database changes, migrations, and users' financial data.
- **Performance:** Improve responsiveness and resolve performance issues.
- **Testing:** Improve test coverage and reduce regressions.

The intention is to preserve the original app's simplicity while keeping its underlying codebase healthy and maintainable.

## Screenshots

The following screenshots are from the original Ivy Wallet application.

|     |     |     |     |
| :-: | :-: | :-: | :-: |
|     |     |     |     |
|     |     |     |     |

## Getting Started

### Requirements

- Java 17+
- Latest stable Android Studio
- Git

### Setup

1. Fork or clone this repository.
2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies.
4. Build and run the application on an Android device or emulator.

For more detailed development instructions, refer to [CONTRIBUTING.md](CONTRIBUTING.md).

## Tech Stack

The project inherits the original Ivy Wallet architecture and technology stack. Components may evolve as maintenance progresses.

### Core

- [Kotlin](https://kotlinlang.org/)
- [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Material 3](https://m3.material.io/)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Kotlin Flow](https://kotlinlang.org/docs/flow.html)
- [Hilt](https://dagger.dev/hilt/)
- [Arrow](https://arrow-kt.io/)

### Testing

- [JUnit 4](https://github.com/junit-team/junit4)
- [Kotest](https://kotest.io/)
- [Paparazzi](https://github.com/cashapp/paparazzi)

### Local Persistence

- [DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
- [Room](https://developer.android.com/training/data-storage/room)

### Networking

- [Ktor Client](https://ktor.io/)
- [Kotlinx Serialization](https://github.com/Kotlin/kotlinx.serialization)

### Build & CI

- [Gradle Kotlin DSL](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
- Gradle Convention Plugins
- Gradle Version Catalogs
- [GitHub Actions](https://github.com/features/actions)
- [Fastlane](https://fastlane.tools/)

### Code Quality & Monitoring

- [Firebase Crashlytics](https://firebase.google.com/products/crashlytics)
- [Timber](https://github.com/JakeWharton/timber)
- [Detekt](https://github.com/detekt/detekt)
- [Ktlint](https://github.com/pinterest/ktlint)
- [Compose Lints](https://slackhq.github.io/compose-lints/)

## Contributing

Contributions are welcome!

Whether you want to fix a bug, improve compatibility, update dependencies, add tests, or improve documentation, your help is appreciated.

Before submitting a pull request:

1. Check existing issues to avoid duplicate work.
2. Discuss larger changes before implementing them.
3. Keep changes focused and consistent with the existing architecture.
4. Include tests where appropriate.
5. Provide a clear description of the changes.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before getting started.

- [Report a bug](https://github.com/sunilkdev/ivy-wallet-maintained/issues/new)
- [Request an improvement](https://github.com/sunilkdev/ivy-wallet-maintained/issues/new)
- [Browse open issues](https://github.com/sunilkdev/ivy-wallet-maintained/issues)
- [Submit a pull request](https://github.com/sunilkdev/ivy-wallet-maintained/pulls)

## Original Project & Credits

This project is based on the original [Ivy Wallet repository](https://github.com/Ivy-Apps/ivy-wallet), which was originally developed by Ivy Apps and its contributors.

The original developers announced that they would no longer maintain the project on November 5, 2024. This repository exists as an independent effort to continue maintaining the application.

We are grateful to the original developers, designers, and contributors whose work made Ivy Wallet possible.

### Original Contributors

\<a href="[https://github.com/Ivy-Apps/ivy-wallet/graphs/contributors](https://github.com/Ivy-Apps/ivy-wallet/graphs/contributors)">   \<img src="[https://contrib.rocks/image?repo=Ivy-Apps/ivy-wallet](https://contrib.rocks/image?repo=Ivy-Apps/ivy-wallet)" alt="Original Ivy Wallet contributors" /> \</a>

Special thanks to the original creative contributors, including Stefan Ilijev, Aditya, and Shymom.

## License

This project is distributed under the **GNU General Public License v3.0 (GPL-3.0)**, in accordance with the original project license.

See the [LICENSE](LICENSE) file for details.

## Disclaimer

IV Wallet Maintained is an independent community-maintained project. It is not affiliated with, endorsed by, or officially supported by Ivy Apps Ltd or the original Ivy Wallet developers.

The original project name, branding, and associated assets belong to their respective owners.

This software is provided on an "as-is" basis, without warranties of any kind. Users are responsible for evaluating the software and maintaining appropriate backups of their financial data.

---

**Keeping Ivy Wallet alive, one improvement at a time.**
