# Android client architecture

## Startup and navigation

The [manifest](../app/src/main/AndroidManifest.xml) launches [MainActivity](../app/src/main/java/ru/mirea/bookingconferencerooms/MainActivity.kt). The activity creates the Dagger app component with the application context and hosts Compose inside `BookingConferenceRoomsTheme`. [AppNav](../app/src/main/java/ru/mirea/bookingconferencerooms/AppNav.kt) starts at authentication. It maps the list, room details and profile routes to feature screens. `NavManager` handles feature navigation actions. A details route carries the room UUID, which the app parses before creating the screen.

Each feature exposes screen and dependency contracts in its `api` module. Its `impl` module owns the Dagger component, ViewModels, UI and data access. The app wires both implementations together. `core-ui` provides shared Compose components and theming. In `core-mvi`, `BaseMviViewModel` collects actions, exposes durable screen state through `StateFlow` and delivers transient effects through `SharedFlow`.

## Identity and booking

1. In [auth data](../feature-auth/impl/src/main/java/ru/mirea/bookingconferencerooms/featureauth/impl/internal/data), `AuthRepository` uses the Yandex SDK and stores the token and JWT through Preferences DataStore in `UserStore`. `UserDataApi` retrieves the profile from Yandex. Logout clears both stored values and refreshes `AuthFlow`.
2. In [booking UI](../feature-booking/impl/src/main/java/ru/mirea/bookingconferencerooms/featurebooking/impl/internal/ui), `list/BookingViewModel.kt` loads rooms. `details/DetailsViewModel.kt` requests the room and its meetings concurrently. A failed room request puts the screen in an error state. A failed schedule request leaves the loaded room visible and marks only its meeting list as failed.
3. `details/compose/BookingDialog.kt` assigns UTC to the selected wall-clock times. Confirmation combines the room UUID and current authenticated user ID with the name and interval in a `ConferenceInput`. Success closes the dialog and reloads the room and schedule. Retry restores the last form values without sending another mutation.

## GraphQL boundary

[BookingFeatureRepositoryImpl](../feature-booking/impl/src/main/java/ru/mirea/bookingconferencerooms/featurebooking/impl/internal/data/repo/BookingFeatureRepositoryImpl.kt) delegates to [BookingFeatureApiImpl](../feature-booking/impl/src/main/java/ru/mirea/bookingconferencerooms/featurebooking/impl/internal/data/api/BookingFeatureApiImpl.kt). The queries are `conferenceRooms`, `conferenceRoom` and `conferencesByRoom`. The mutation is `addConference`. The API assigns `BuildConfig.HOST_URL` to Ktor's host field. It does not configure a GraphQL path or scheme there. Check both against the deployment when changing environments.

[GraphqlApi](../core-api/src/main/java/ru/mirea/bookingconferencerooms/coreapi/graphql/GraphqlApi.kt) posts JSON and accepts a response only when data is present and the GraphQL error list is absent or empty. `core-booking` defines the DTOs. `core-serialization` provides UUID and offset date-time serializers. `BaseApi` classifies transport and decoding failures. On confirmation, `getOrNull()` collapses those failures into the same `BusyTimeSelected` state as a rejected booking. This state cannot prove that the slot is occupied.

## Verification

Follow the [debug build and booking check](../README.md#run-the-android-client). With a test backend, fail only `conferencesByRoom` and verify that the room remains visible. Restore the schedule, interrupt connectivity during confirmation and check that “Изменить” restores the name and interval. Check the server schedule before repeating a mutation whose outcome is uncertain.

[Build conventions](../build-logic/src/main/kotlin/Utils.kt) configure signing and host fields for all Android variants. The Telegram reporter is a separate distribution task. Keep credentials and raw network logs out of review materials.

Record changes to these boundaries and their trade-offs in the [decision log](decisions/README.md).
