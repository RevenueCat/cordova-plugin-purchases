# cordova-plugin-purchases

RevenueCat's Cordova plugin wraps StoreKit and Google Play Billing to handle purchases and subscription status.

**Deprecated:** Use the [Capacitor SDK](https://github.com/RevenueCat/purchases-capacitor) instead ([install guide](https://www.revenuecat.com/docs/getting-started/installation/capacitor?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases)). Version 9 uses Google Play Billing Library 9, but Paywalls, Customer Center, and other newer RevenueCat features are only available in Capacitor.

[![npm version](https://img.shields.io/npm/v/cordova-plugin-purchases.svg)](https://www.npmjs.com/package/cordova-plugin-purchases) [![License: MIT](https://img.shields.io/npm/l/cordova-plugin-purchases.svg)](https://github.com/RevenueCat/cordova-plugin-purchases/blob/main/LICENSE)

[Docs](https://www.revenuecat.com/docs?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases) · [Install guide](https://www.revenuecat.com/docs/getting-started/installation/cordova?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases) · [SDK reference](https://revenuecat.github.io/cordova-plugin-purchases-docs/) · [Sample app](https://github.com/RevenueCat/cordova-plugin-purchases/tree/main/examples/cordova-sample/MyApp) · [Changelog](https://github.com/RevenueCat/cordova-plugin-purchases/releases) · [Migration guide](https://github.com/RevenueCat/cordova-plugin-purchases/blob/main/migrations/v9-MIGRATION.md)

## Requirements

| Requirement | Minimum |
|---|---|
| cordova-ios | 8.0.0 |
| cordova-android | 13.0.0 |
| iOS | 13.0 |
| Android | 6.0 (API level 23) |
| Android compile SDK | API 35 |
| Xcode | 15 (required by cordova-ios 8) |
| Node.js | 20.17, or 22.9 on Node 22 (required by cordova-ios 8) |
| Kotlin | 2.1.0, only if your app compiles its own Kotlin code |

cordova-android 14 compiles against API 35 by default. On cordova-android 13, set `android-compileSdkVersion` in `config.xml` as shown in the [install guide](https://www.revenuecat.com/docs/getting-started/installation/cordova?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases#compile-against-api-35-or-higher).

## Installation

Add the plugin with the Cordova CLI:

```shell
cordova plugin add cordova-plugin-purchases --save
```

The plugin resolves its iOS dependencies through Swift Package Manager and declares no CocoaPods. If an existing project still has a Podfile, keep CocoaPods installed (see the [migration guide](https://github.com/RevenueCat/cordova-plugin-purchases/blob/main/migrations/v9-MIGRATION.md)).

## Quick start

Before you start, create a RevenueCat project, connect your store or start with the Test Store, and add an entitlement. See the [Quickstart](https://www.revenuecat.com/docs/getting-started/quickstart?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases).

Configure the plugin when the device is ready:

```js
document.addEventListener("deviceready", onDeviceReady, false);

function onDeviceReady() {
    if (window.cordova.platformId === 'ios') {
        Purchases.configureWith({ apiKey: <public_apple_api_key> });
    } else if (window.cordova.platformId === 'android') {
        Purchases.configureWith({ apiKey: <public_google_api_key> });
    }
}
```

For the Amazon Appstore, pass your Amazon public API key with `useAmazon: true` to `configureWith` instead, and add Amazon's `.pem` public key to your Android project ([Amazon's configuration guide](https://developer.amazon.com/docs/in-app-purchasing/integrate-appstore-sdk.html#configure_key)).

Check for an active entitlement:

```js
Purchases.getCustomerInfo(
  customerInfo => {
    const isPro = typeof customerInfo.entitlements.active[<my_entitlement_identifier>] !== "undefined";
  },
  error => {
    // Error fetching customer info
  }
);
```

## What's included

- [Subscription status](https://www.revenuecat.com/docs/customers/customer-info?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): check entitlements for App Store, Google Play, and Amazon Appstore purchases.
- [Offline entitlements](https://www.revenuecat.com/docs/customers/customer-info?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases#offline-entitlements): subscription purchases made while RevenueCat's servers can't respond still unlock entitlements. It's unavailable when your app completes purchases itself.
- [Test Store](https://www.revenuecat.com/docs/test-and-launch/sandbox/test-store?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): make test purchases before you set up a real store.
- [In-app currency](https://www.revenuecat.com/docs/offerings/in-app-currency?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): read the current Customer's in-app currency balances.
- [iOS offer codes and win-back offers](https://www.revenuecat.com/docs/subscription-guidance/subscription-offers/ios-subscription-offers?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): show the offer code redemption sheet and buy products with win-back offers.
- [Your own purchase code](https://www.revenuecat.com/docs/migrating-to-revenuecat/sdk-or-not/finishing-transactions?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): set `purchasesAreCompletedBy` when your app finishes transactions itself.

**Not supported:** Paywalls, Customer Center, placements, Redemption Links, iOS promotional offers, Trusted Entitlements, and ad tracking. The [Capacitor SDK](https://github.com/RevenueCat/purchases-capacitor) supports all of them except ad tracking.

## Documentation

- [Install guide](https://www.revenuecat.com/docs/getting-started/installation/cordova?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): Android and iOS project setup, including `launchMode` and the In-App Purchase capability.
- [Configure the SDK](https://www.revenuecat.com/docs/getting-started/configuring-sdk?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): API keys, debug logs, and switching between Test Store and real stores.
- [Testing purchases](https://www.revenuecat.com/docs/test-and-launch/sandbox?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): Test Store and sandbox testing.
- [Migration guide](https://github.com/RevenueCat/cordova-plugin-purchases/blob/main/migrations/v9-MIGRATION.md): upgrading to version 9 (cordova-ios 8, Swift Package Manager, Google Play Billing Library 9).
- [SDK reference](https://revenuecat.github.io/cordova-plugin-purchases-docs/): every public class and method.

## Using an AI coding agent

Your agent's training data is likely older than the current version of this SDK. Point it at current sources:

- [llms.txt](https://www.revenuecat.com/docs/llms.txt?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): an index of the docs. Add `.md` to any docs URL for a Markdown version.
- [RevenueCat MCP server](https://www.revenuecat.com/docs/tools/mcp?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases): lets your agent read and change your RevenueCat project configuration.
- [AI Toolkit](https://github.com/RevenueCat/ai-toolkit): installs RevenueCat skills and the MCP server in one step.
- [Releases](https://github.com/RevenueCat/cordova-plugin-purchases/releases): check the latest version before adding the dependency.

## Sample apps

- [MyApp](https://github.com/RevenueCat/cordova-plugin-purchases/tree/main/examples/cordova-sample/MyApp): a Cordova app that calls most of the plugin's API, including offerings, purchases, win-back offers, restores, login, and Customer attributes.

## Getting help

- Bugs: open an issue in [this repo](https://github.com/RevenueCat/cordova-plugin-purchases/issues).
- Account or configuration questions: [RevenueCat Support](https://www.revenuecat.com/docs/revenuecat-support/support-first-steps?utm_source=github&utm_medium=sdk_readme&utm_content=cordova-plugin-purchases).
- Discussion: [RevenueCat Community](https://community.revenuecat.com/).

## Contributing

This repository is published from the `main` branch and release tags of RevenueCat's internal development repository. Issues are tracked here. Pull requests are welcome: a maintainer reviews them here and brings accepted changes into the internal repository, so they can't be merged directly.

See the [contributing guide](https://github.com/RevenueCat/cordova-plugin-purchases/blob/main/CONTRIBUTING.md).

## License

MIT. See [LICENSE](https://github.com/RevenueCat/cordova-plugin-purchases/blob/main/LICENSE).
