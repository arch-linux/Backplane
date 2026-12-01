# Backplane iOS app: build it onto your own iPhone from Xcode

This branch (`ios-personal`, based on the `v0.16.5` release) changes only the iOS project, so that it builds and runs from the Xcode GUI with a personal Apple ID:

- The app-mode build flags (`GPUI_NATIVE DATA_APP`) are set in the project, not just in `build.sh`.
- The bundle ID is unique (`dev.selfbuilt.backplane.*`), so automatic signing can register it.
- The push-notification entitlement is removed, so free accounts can sign it. Push needs an APNs key on the hub anyway, and none is configured.
- `MARKETING_VERSION` is 0.16.5, to match the hub.

## Steps (Mac with Xcode 16 or later)

1. Xcode → **Clone Git Repository…** → paste this repo's URL → choose branch **`ios-personal`**.
2. Open `mobile/ios/Backplane.xcodeproj`.
3. Click the **Backplane** project → **Signing & Capabilities**. For **both** targets (`Backplane` and `BackplaneIsland`), tick *Automatically manage signing* and pick your **Team** (your Apple ID works).
4. Plug in your iPhone, or use it over Wi-Fi, and select it as the run destination at the top. Press **Run** (▶).
5. On the iPhone, the first time: **Settings → General → VPN & Device Management** → trust your developer certificate. If iOS asks, also turn on **Settings → Privacy & Security → Developer Mode**.
6. Open the app and pair it with a link or QR code from the hub (`backplane pair`).

With a free Apple ID, the app stops opening after 7 days. Press Run again from Xcode to refresh it. A paid developer account lasts a year.

Not included: the SolidCraft web bundle used by the phone's local mechanical viewer (a 72 MB download, never committed). To add it, run `sh mobile/ios/stage-solidcraft-web.sh` once in Terminal before building.
