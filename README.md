<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/art/dark.png">
  <img src="./.github/art/light.png" alt="A parked car under a streetlight beside a lake." width="100%">
</picture>

# CarLock

“Did I lock the car?” CarLock turns a Bluetooth disconnect into a reminder while the parking stop is still fresh in your mind.

**Android** · Expo SDK 57 · React Native · TypeScript · Kotlin

### How it works

Pair your phone with the car in Android, then choose that device in **Settings**. CarLock follows the selected connection and can send a reminder when it drops. Once you have checked the doors, confirm the lock in the app.

**A disconnect is a cue to check.** CarLock records your confirmation. It has no direct reading from the vehicle’s door locks.

### Try it on a phone

Use a physical Android device with Bluetooth, a paired device and an Android development environment. The local Kotlin module requires a [native development build](https://docs.expo.dev/guides/local-app-development/).

```sh
npm ci
npx expo run:android --device
```

Allow Bluetooth and notification access when prompted. Select the paired device, connect and disconnect while parked, then check the reminder and confirmation flow. Reopen the app to check the stored state.

For later sessions, run `npx expo start --dev-client`. Rebuild after changing native code. Run `npm run lint` for the Expo lint checks.

### Inside the project

[Home screen](src/app/index.tsx) shows the current state and handles confirmation. [Settings](src/app/settings.tsx) lists paired devices. The [Bluetooth module](modules/carlock-bluetooth) bridges the React Native screens and Android’s connection events.
