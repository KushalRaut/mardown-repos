# React Native & Expo Guide for React Developers

> A concise guide for experienced React developers transitioning to mobile development

---

## Table of Contents

1. [React vs React Native - Key Differences](#1-react-vs-react-native---key-differences)
2. [What is Expo?](#2-what-is-expo)
3. [Development Builds vs Expo Go](#3-development-builds-vs-expo-go)
4. [Native Modules Explained](#4-native-modules-explained)
5. [iOS Development Concepts](#5-ios-development-concepts)
6. [Hot Reload & Fast Refresh](#6-hot-reload--fast-refresh)
7. [Project Structure](#7-project-structure)
8. [Ideal Development Setup](#8-ideal-development-setup)
9. [Commands Cheat Sheet](#9-commands-cheat-sheet)
10. [Common Gotchas](#10-common-gotchas)

---

## 1. React vs React Native - Key Differences

### What Stays the Same ✅

- React hooks (useState, useEffect, useContext, etc.)
- Component-based architecture
- JSX syntax
- State management (Redux, Zustand, Context)
- TypeScript support
- npm/yarn package management

### What Changes ❌

| React (Web)       | React Native (Mobile)                |
| ----------------- | ------------------------------------ |
| `<div>`           | `<View>`                             |
| `<span>`, `<p>`   | `<Text>`                             |
| `<img>`           | `<Image>`                            |
| `<input>`         | `<TextInput>`                        |
| `<button>`        | `<Pressable>` / `<TouchableOpacity>` |
| `<a href>`        | `<Link>` (expo-router)               |
| CSS / className   | StyleSheet / inline styles           |
| onClick           | onPress                              |
| window / document | ❌ Don't exist                       |
| localStorage      | AsyncStorage                         |

### Styling Differences

```tsx
// React Web
<div className="container">
  <p style={{ color: "red" }}>Hello</p>
</div>;

// React Native
import { View, Text, StyleSheet } from "react-native";

<View style={styles.container}>
  <Text style={{ color: "red" }}>Hello</Text>
</View>;

const styles = StyleSheet.create({
  container: {
    flex: 1, // Flexbox is default
    padding: 16, // No units (dp on Android, points on iOS)
    backgroundColor: "#fff",
  },
});
```

**Key styling notes:**

- No CSS cascade - styles don't inherit (except `Text` within `Text`)
- Flexbox is the default layout (no `display: flex` needed)
- `flexDirection` defaults to `column` (not `row` like web)
- No units - just numbers (they become density-independent pixels)

---

## 2. What is Expo?

**Expo** is a framework built on top of React Native that simplifies mobile development.

### Think of it as:

```
Create React App (CRA)  →  for React Web
Expo                    →  for React Native
```

### Expo Provides:

| Feature                | Description                       |
| ---------------------- | --------------------------------- |
| **expo-router**        | File-based routing (like Next.js) |
| **expo-camera**        | Camera access with one import     |
| **expo-image-picker**  | Photo library access              |
| **expo-notifications** | Push notifications                |
| **EAS Build**          | Cloud builds (no Xcode needed)    |
| **OTA Updates**        | Push JS updates without app store |

### Expo SDK

Pre-built libraries for common native functionality:

- Camera, Photos, Video
- Location, Maps
- Authentication (Apple, Google)
- File system, Storage
- Haptics, Sensors
- And 50+ more...

---

## 3. Development Builds vs Expo Go

### Expo Go (Simple)

- Pre-built app from App Store
- Contains common Expo modules
- Quick to start, no build needed
- ❌ Limited to Expo SDK packages only
- ❌ No custom native code

### Development Build (Your Project Uses This)

- Custom-built app for YOUR project
- Contains exactly the native modules you need
- Required when using:
  - `react-native-video`
  - `react-native-maps`
  - Firebase native SDK
  - Any package with native code
- ✅ Full flexibility
- Takes longer to build initially

### How to Know Which You Need?

```bash
# If your package.json has expo-dev-client:
"expo-dev-client": "~5.0.20"  ← You need Development Build
```

Your project has `expo-dev-client`, so you need development builds.

---

## 4. Native Modules Explained

### The JavaScript ↔ Native Bridge

```
┌─────────────────────────────────────────────────────────┐
│                    Your React Code                       │
│                     (JavaScript)                         │
└────────────────────────┬────────────────────────────────┘
                         │
                    JS Bridge
                         │
┌────────────────────────┴────────────────────────────────┐
│              Native Platform Code                        │
│   ┌──────────────┐              ┌──────────────┐        │
│   │     iOS      │              │   Android    │        │
│   │   (Swift/    │              │   (Kotlin/   │        │
│   │ Objective-C) │              │    Java)     │        │
│   └──────────────┘              └──────────────┘        │
└─────────────────────────────────────────────────────────┘
```

### Why Native Modules?

Some features CANNOT be done in JavaScript:

- Accessing the camera hardware
- Playing video with hardware acceleration
- Using Apple Pay / Google Pay
- Accessing the file system
- Push notifications
- Biometric authentication

These require **native code** that talks directly to iOS/Android APIs.

### Example: expo-camera

When you write:

```tsx
import { Camera } from "expo-camera";
<Camera style={{ flex: 1 }} />;
```

Behind the scenes:

1. JS calls the native Camera module
2. iOS: Uses AVFoundation framework (Swift/Obj-C)
3. Android: Uses Camera2 API (Kotlin/Java)
4. Native code renders camera feed to screen

---

## 5. iOS Development Concepts

### Xcode

Apple's IDE for building iOS apps. Required for:

- Compiling native iOS code
- Running iOS Simulator
- Code signing
- Submitting to App Store

### iOS Simulator

- Virtual iPhone running on your Mac
- Free, no Apple account needed
- Fast for development
- ❌ No camera, no push notifications, no Apple Pay

### CocoaPods

**Dependency manager for iOS** (like npm for JavaScript)

```
npm install           →  Installs JS packages to node_modules/
pod install           →  Installs iOS native libraries to ios/Pods/
```

When you run `expo run:ios`:

1. Generates `ios/` folder with native project
2. Creates `Podfile` listing native dependencies
3. Runs `pod install` automatically
4. Compiles everything with Xcode

### Code Signing (For Physical Devices Only)

```
┌─────────────────────────────────────────────────────────┐
│                  Code Signing Chain                      │
├─────────────────────────────────────────────────────────┤
│  Apple Developer Account                                 │
│         ↓                                                │
│  Certificate (proves YOU built the app)                  │
│         ↓                                                │
│  Provisioning Profile (permits app on specific devices)  │
│         ↓                                                │
│  Signed App (.ipa)                                       │
└─────────────────────────────────────────────────────────┘
```

**Free Apple Account limitations:**

- ❌ Associated Domains (deep links)
- ❌ Sign In with Apple
- ❌ Push Notifications
- ❌ App Store distribution
- ✅ Works on Simulator
- ✅ Works on your physical device (7-day limit)

**Paid Apple Developer ($99/year):**

- ✅ All capabilities
- ✅ App Store distribution
- ✅ Unlimited device testing

### Bundle Identifier

Unique ID for your app: `com.backerz.backerz-app`

- Like a domain name but reversed
- Must be unique across ALL apps in App Store
- Set in `app.config.ts` under `ios.bundleIdentifier`

---

## 6. Hot Reload & Fast Refresh

### Fast Refresh (Hot Reload)

React Native's version of hot module replacement.

**What it does:**

- Instantly reflects code changes
- Preserves component state
- Shows syntax errors as overlays

**How it works:**

```
┌──────────────┐    Metro     ┌──────────────┐
│  Your Code   │  Bundler    │  Device/Sim   │
│   Changes    │ ──────────► │   Updates     │
└──────────────┘             └──────────────┘
     Save         ~200ms        Screen
                              refreshes
```

### Metro Bundler

The JavaScript bundler for React Native (like Webpack for web).

- Watches your files for changes
- Bundles JS code
- Serves to your device/simulator
- Handles Fast Refresh

### What Triggers Full Reload vs Fast Refresh?

| Change Type         | Behavior                    |
| ------------------- | --------------------------- |
| Component code      | Fast Refresh (keeps state)  |
| Hook logic          | Fast Refresh (resets state) |
| Module-level code   | Full reload                 |
| Native code changes | Rebuild required            |

### When You Need to Rebuild

These changes require `npx expo run:ios` again:

- Adding a new native package (`npm install react-native-xyz`)
- Changing `app.config.ts`
- Modifying native code in `ios/` folder
- Adding new permissions

---

## 7. Project Structure

```
backerz-app/
├── app/                    # 📱 Screens (file-based routing)
│   ├── _layout.tsx         # Root layout
│   ├── index.tsx           # Entry screen (/)
│   ├── (auth)/             # Auth group
│   │   ├── login.tsx       # /login
│   │   └── register.tsx    # /register
│   ├── (creator)/          # Creator flow
│   │   ├── _layout.tsx     # Nested layout
│   │   └── (tabs)/         # Tab navigator
│   └── (investor)/         # Investor flow
│
├── components/             # 🧩 Reusable components
│   ├── ui/                 # Design system components
│   └── screens/            # Screen-specific components
│
├── hooks/                  # 🪝 Custom hooks
├── lib/                    # 📚 Core utilities (firebase, auth)
├── services/               # 🔌 API calls
├── models/                 # 📊 TypeScript types/interfaces
├── constants/              # 🎨 Colors, config
├── assets/                 # 🖼️ Images, fonts
│
├── ios/                    # 🍎 Generated iOS native project
├── android/                # 🤖 Generated Android project
│
├── app.config.ts           # ⚙️ Expo configuration
├── package.json            # 📦 Dependencies
└── tsconfig.json           # 📘 TypeScript config
```

### Expo Router (File-Based Routing)

```tsx
// File: app/settings.tsx
// Route: /settings

// File: app/user/[id].tsx
// Route: /user/123 (dynamic)

// File: app/(tabs)/_layout.tsx
// Creates tab navigator for files in (tabs)/

// File: app/(auth)/login.tsx
// Route: /login (group doesn't affect URL)
```

---

## 8. Ideal Development Setup

### Your Machine: M5 MacBook Pro 16GB ✅

This is excellent for React Native development.

### One-Time Setup

```bash
# 1. Install Xcode (from App Store)
#    Then install command line tools:
xcode-select --install

# 2. Install Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install Node.js (LTS version)
brew install node

# 4. Install Watchman (file watcher, improves performance)
brew install watchman

# 5. CocoaPods (auto-installed by Expo, but manual if needed)
brew install cocoapods
```

### Daily Development Workflow

#### Terminal 1: Start Metro Bundler

```bash
cd backerz-app
npm start
```

#### First time or after native changes:

```bash
# Build and install on simulator
npx expo run:ios --device

# Select a simulator from the list
# This builds native code + starts the app
```

#### Subsequent runs:

```bash
# Just start Metro (app already installed)
npm start
# Press 'i' to open iOS simulator
```

### Optimal Simulator Settings

1. **Open Simulator app** (or it opens automatically)
2. **Device → Choose iPhone 15/16** (good balance of features)
3. **Window → Physical Size** (or 50% if screen space limited)

### VS Code / Cursor Extensions

- **ES7+ React/Redux/React-Native snippets** - Quick snippets
- **Expo Tools** - Expo-specific features
- **React Native Tools** - Debugging support
- **Prettier** - Code formatting

### Hot Reload Best Practices

1. **Keep Metro running** - Don't restart unless necessary
2. **Check Metro terminal** - Errors show there first
3. **Shake device** - Opens developer menu (Cmd+D in simulator)
4. **Fast Refresh indicator** - Green flash = successful reload

### Project-Specific Setup

```bash
# First time cloning project:
npm install
npx expo run:ios --device  # Build once

# Daily development:
npm start                  # Metro bundler
# Press 'i' for iOS simulator

# After pulling new changes:
npm install                # If package.json changed
# If native packages changed:
npx expo run:ios --device  # Rebuild
```

---

## 9. Commands Cheat Sheet

### Development

| Command                     | Description                         |
| --------------------------- | ----------------------------------- |
| `npm start`                 | Start Metro bundler with dev-client |
| `npx expo run:ios`          | Build & run on iOS                  |
| `npx expo run:ios --device` | Choose simulator/device             |
| `npx expo run:android`      | Build & run on Android              |

### In Simulator

| Shortcut          | Action                 |
| ----------------- | ---------------------- |
| `Cmd + D`         | Open developer menu    |
| `Cmd + R`         | Reload app             |
| `Cmd + Shift + H` | Go to home screen      |
| `Cmd + 1/2/3`     | Scale simulator window |

### Metro Bundler (when running)

| Key | Action                |
| --- | --------------------- |
| `i` | Open iOS simulator    |
| `a` | Open Android emulator |
| `r` | Reload app            |
| `j` | Open debugger         |
| `m` | Open developer menu   |

### Troubleshooting

```bash
# Clear Metro cache
npx expo start --clear

# Reset iOS build
rm -rf ios/
npx expo run:ios

# Clear all caches (nuclear option)
rm -rf node_modules ios android
npm install
npx expo run:ios

# Reset CocoaPods
cd ios && pod deintegrate && pod install && cd ..
```

---

## 10. Common Gotchas

### 1. Text Must Be Wrapped

```tsx
// ❌ Crash
<View>Hello World</View>

// ✅ Works
<View><Text>Hello World</Text></View>
```

### 2. Styles Don't Cascade

```tsx
// ❌ Won't work (color doesn't inherit to Text)
<View style={{ color: 'red' }}>
  <Text>Not red</Text>
</View>

// ✅ Apply directly
<View>
  <Text style={{ color: 'red' }}>Red!</Text>
</View>
```

### 3. No CSS Units

```tsx
// ❌ Wrong
{ padding: '16px', fontSize: '14rem' }

// ✅ Correct (unitless = density-independent pixels)
{ padding: 16, fontSize: 14 }
```

### 4. Images Need Dimensions

```tsx
// ❌ Won't show
<Image source={{ uri: 'https://...' }} />

// ✅ Specify size
<Image
  source={{ uri: 'https://...' }}
  style={{ width: 100, height: 100 }}
/>
```

### 5. Platform-Specific Code

```tsx
import { Platform } from "react-native";

const styles = StyleSheet.create({
  container: {
    paddingTop: Platform.OS === "ios" ? 50 : 30,
    // Or use Platform.select:
    ...Platform.select({
      ios: { shadowColor: "black" },
      android: { elevation: 5 },
    }),
  },
});
```

### 6. Debugging

- **Console.log** → Shows in Metro terminal
- **React DevTools** → `npx react-devtools`
- **Flipper** → Advanced debugging (optional)
- **Cmd+D** → Developer menu in simulator

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────┐
│                 DAILY WORKFLOW                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  First time / After native changes:                     │
│  $ npx expo run:ios --device                           │
│                                                         │
│  Normal development:                                    │
│  $ npm start                                            │
│  Press 'i' for iOS                                      │
│                                                         │
│  In Simulator:                                          │
│  Cmd+D → Developer menu                                 │
│  Cmd+R → Reload                                         │
│                                                         │
│  Something broken?                                      │
│  $ npx expo start --clear                              │
│                                                         │
│  Really broken?                                         │
│  $ rm -rf ios && npx expo run:ios                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Next Steps

1. **Get the app running**: `npx expo run:ios --device`
2. **Make a small change**: Edit any component, see Fast Refresh
3. **Explore the codebase**: Start with `app/index.tsx`
4. **Check React Native docs**: https://reactnative.dev
5. **Check Expo docs**: https://docs.expo.dev

---

_Created for Backerz team - January 2026_
