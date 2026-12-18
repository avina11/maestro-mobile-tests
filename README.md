# maestro-mobile-tests

Mobile UI test flows written with [Maestro](https://maestro.mobile.dev) for the open-source **Sauce Labs "My Demo App"** (React Native) on an Android emulator.

Author: Abhina Bhusal - QA Engineer

> **Status:** the flows were written against the app's public source code (screen texts and accessibility labels), but **I have not yet recorded a full run on a device**. If a step fails on your machine, see [Things you may need to adjust](#things-you-may-need-to-adjust).

## What is tested

The demo app is a small shopping app. These flows cover its main user journeys: home screen, product browsing, cart, login (valid and invalid) and checkout up to the order confirmation screen.

## Tech stack

- Maestro (YAML flows, Maestro CLI)
- Android emulator (Android Studio AVD)
- adb (Android platform-tools)
- Java 17 or newer (needed by the Maestro CLI)
- App under test: [saucelabs/my-demo-app-rn](https://github.com/saucelabs/my-demo-app-rn), Android package `com.saucelabs.mydemoapp.rn`

## Flows

| # | File | What it checks |
|---|------|----------------|
| 1 | `flows/01_launch_and_home_screen.yaml` | App launches and the product catalog (home screen) with tab bar is shown |
| 2 | `flows/02_browse_products_and_open_product.yaml` | Scroll the catalog and open a product page (name, price, Add To Cart button) |
| 3 | `flows/03_add_to_cart_and_verify.yaml` | Add a product to the cart and check it appears in "My Cart" |
| 4 | `flows/04_login_valid_credentials.yaml` | Login with the demo user succeeds and the menu shows "Log Out" |
| 5 | `flows/05_login_invalid_credentials.yaml` | Login with wrong credentials shows the "do not match" error |
| 6 | `flows/06_checkout_to_order_confirmation.yaml` | Cart, login, shipping address, payment, review order, and "Checkout Complete" screen |

Each flow starts with `launchApp` + `clearState: true`, so flows do not depend on each other. Test data (demo login `bob@example.com` / `10203040`, sample address and card) is the public data shown inside the demo app.

## Project structure

```
maestro-mobile-tests/
├── flows/
│   ├── config.yaml
│   ├── 01_launch_and_home_screen.yaml
│   ├── 02_browse_products_and_open_product.yaml
│   ├── 03_add_to_cart_and_verify.yaml
│   ├── 04_login_valid_credentials.yaml
│   ├── 05_login_invalid_credentials.yaml
│   └── 06_checkout_to_order_confirmation.yaml
├── .gitignore
└── README.md
```

## Setup on Windows

1. **Java 17+**: install a JDK (for example Temurin 17) and check with `java -version`.
2. **Android Studio**: install it, then open *Device Manager* and create an emulator (for example a Pixel with a recent Android image). Start it.
3. **adb**: it comes with Android Studio's *platform-tools*. Add `%LOCALAPPDATA%\Android\Sdk\platform-tools` to your `PATH` and check with `adb devices` (the emulator must be listed).
4. **Maestro CLI**: follow the current official Windows instructions at https://docs.maestro.dev (Maestro CLI install guide). Check with `maestro --version`.
5. **Demo app APK**: download the Android `.apk` from the app's [Releases page](https://github.com/saucelabs/my-demo-app-rn/releases), then install it on the running emulator:
   ```
   adb install path\to\the-downloaded-file.apk
   ```
   (The APK is not stored in this repo.)

## How to run

Start the emulator, make sure the demo app is installed, then from the project folder:

```
maestro test flows/
```

Run one flow:

```
maestro test flows/04_login_valid_credentials.yaml
```

Run flows by tag (for example `smoke`, `cart`, `login`, `checkout`):

```
maestro test flows/ --include-tags=smoke
```

## Things you may need to adjust

- **App ID**: `com.saucelabs.mydemoapp.rn` is the package name in the app's source. Check your installed build with `adb shell pm list packages | findstr saucelabs`.
- **Element names**: on Android the app exposes its test IDs as accessibility labels (for example `open menu`, `menu item log in`, `Login button`). Maestro matches these as text. If a build uses different labels, use `maestro studio` to inspect the screen and update the selectors.
- **Product name**: flows tap "Sauce Labs Backpack"; change it if the catalog differs.
- **Card details** in flow 6 are demo values; adjust if the app's validation rejects them.
