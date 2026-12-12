# Booking conference rooms: Android client

[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![ru](https://img.shields.io/badge/lang-ru-red.svg)](README.ru.md)
[![wakatime](https://wakatime.com/badge/user/1d230f86-133e-401a-ace9-7805218f18d8/project/6a3e980e-993e-42b0-a86b-344037cfaf12.svg)](https://wakatime.com/badge/user/1d230f86-133e-401a-ace9-7805218f18d8/project/6a3e980e-993e-42b0-a86b-344037cfaf12)

Coursework in client-server architecture discipline, RTU MIREA

## Run the Android client

Sign in with Yandex, browse meeting rooms by name, floor and capacity, then open a room to see its schedule or book a time slot. The app uses the [GraphQL backend](https://github.com/Gribbirg/booking-conference-rooms-backend).

Use JDK 17, Android SDK Platform 35 and a device or emulator running Android 8.0 (API 26) or later. Before Gradle sync, create the ignored `secrets.properties` in the repository root. Gradle reads the file while configuring all build types, even for a debug build.

| Properties | Purpose |
| --- | --- |
| `YANDEX_CLIENT_ID` | Yandex sign-in for this Android app |
| `HOST_URL_DEBUG`, `HOST_URL_RELEASE` | Double-quoted hostnames for the two environments. The build inserts them as Java string literals. Ktor uses the host field only, so check the protocol and path if your server requires a specific endpoint. |
| `KEY_STORE_PATH`, `KEY_STORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` | Signing configuration. Supply a local path even for debug configuration. Only the signed release variant uses this keystore. |
| `TELEGRAM_BOT_API`, `TELEGRAM_CHAT_ID` | APK reporting. Leave these entries empty for local debug builds. |

From the repository root, build and install on a connected device, then open the app from the launcher. On Windows, replace `./gradlew` with `.\gradlew.bat`.

```sh
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

## Check a booking

1. Sign in against a test environment with at least one room. Open the room and check its floor, capacity and schedule.
2. Enter a meeting name and a free interval. The form treats the selected times as UTC. Confirm and check that the dialog closes and the meeting appears in the refreshed schedule.
3. If you see “Время занято!” (time occupied), check connectivity and refresh the schedule before resubmitting. The app shows the same message for network failures and booking conflicts. “Изменить” reopens the saved form.

## Contributing

Read the [working agreements](AGENTS.md) and [contribution guide](CONTRIBUTING.md). Create a topic branch from `master` and open a pull request targeting `master` for manual merge.

[Architecture](docs/architecture.md) · [Decision log](docs/decisions/README.md) · [Changelog](CHANGELOG.md)

## CI and manual delivery

Pull requests automatically check naming and documentation. Changes to the application also run `bash ./gradlew --no-daemon :app:assembleDebug` without delivery credentials. Signed APK delivery to Telegram requires a manual [**Deliver signed APK**](.github/workflows/build.yml) run in GitHub Actions on `master` (`workflow_dispatch`). Review the revision and destination before starting it. Neither pushes nor pull requests deliver artifacts.
