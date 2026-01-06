# Backerz App - Complete Codebase Documentation

> A React Native/Expo mobile application that connects Creators with Backers (investors), enabling talent investment and project funding.

---

## Table of Contents

1. [Overview](#overview)
2. [Tech Stack](#tech-stack)
3. [Project Architecture](#project-architecture)
4. [User Roles & Flows](#user-roles--flows)
5. [Authentication System](#authentication-system)
6. [Navigation Structure](#navigation-structure)
7. [Data Models](#data-models)
8. [Firebase Collections](#firebase-collections)
9. [Services Layer](#services-layer)
10. [Key Features Deep Dive](#key-features-deep-dive)
11. [Component Library](#component-library)
12. [Hooks](#hooks)
13. [Storage & Caching](#storage--caching)
14. [Design System](#design-system)
15. [Configuration](#configuration)
16. [Development Guide](#development-guide)

---

## Overview

**Backerz** is a talent investment platform that allows:

- **Backers** to financially support creators they believe in
- **Creators** to fund their projects, track milestones, and engage with their community

The app features a TikTok-style vertical feed for discovering creators, investment flows, wallet management, community chat, and comprehensive onboarding for both user types.

### Core Value Proposition

| For Creators                      | For Backers                |
| --------------------------------- | -------------------------- |
| Get funded for projects           | Discover emerging talent   |
| Track milestones & earn XP        | Build investment portfolio |
| Engage with backers via community | Earn potential returns     |
| Withdraw earnings                 | Join creator communities   |

---

## Tech Stack

### Core Framework

| Technology   | Version | Purpose                           |
| ------------ | ------- | --------------------------------- |
| React Native | 0.76.9  | Cross-platform mobile development |
| Expo         | SDK 52  | Development platform & tooling    |
| Expo Router  | 4.0.20  | File-based navigation             |
| TypeScript   | 5.3.3   | Type safety                       |

### Backend & Data

| Technology       | Purpose                               |
| ---------------- | ------------------------------------- |
| Firebase Auth    | Authentication (Email, Google, Apple) |
| Cloud Firestore  | Real-time database                    |
| Firebase Storage | Media file storage                    |
| AsyncStorage     | Local persistence & caching           |

### UI & Styling

| Technology                   | Purpose                 |
| ---------------------------- | ----------------------- |
| React Native StyleSheet      | Component styling       |
| Expo Linear Gradient         | Gradient backgrounds    |
| Expo Image                   | Optimized image loading |
| React Native Reanimated      | Animations              |
| React Native Gesture Handler | Touch interactions      |

### Media & Camera

| Technology           | Purpose             |
| -------------------- | ------------------- |
| Expo Camera          | Photo/video capture |
| Expo Image Picker    | Gallery selection   |
| Expo AV              | Video playback      |
| Expo Document Picker | File attachments    |

### Charts & Visualization

| Technology                 | Purpose             |
| -------------------------- | ------------------- |
| React Native Gifted Charts | Data visualization  |
| Custom SVG components      | Progress indicators |

---

## Project Architecture

```
backerz-app/
├── app/                          # Expo Router screens
│   ├── _layout.tsx               # Root layout (AuthProvider, theme)
│   ├── index.tsx                 # Entry point & role-based redirect
│   ├── (auth)/                   # Authentication screens
│   │   ├── login.tsx             # Sign in (Email/Google/Apple)
│   │   └── register.tsx          # Sign up
│   ├── (creator)/                # Creator-only screens
│   │   ├── _layout.tsx           # Creator stack navigator
│   │   ├── (tabs)/               # Bottom tab navigation
│   │   │   ├── home.tsx          # Dashboard with funding & milestones
│   │   │   ├── assets.tsx        # Asset management
│   │   │   ├── create.tsx        # Post creation entry
│   │   │   ├── communities.tsx   # Community list
│   │   │   └── profile.tsx       # Creator profile
│   │   ├── wallet.tsx            # Earnings & withdrawals
│   │   ├── backerz.tsx           # List of backers
│   │   ├── post/compose.tsx      # Post creation flow
│   │   ├── postGallery.tsx       # Post grid view
│   │   ├── submitMilestone.tsx   # Milestone proof submission
│   │   └── publicProfile.tsx     # Public-facing profile
│   ├── (investor)/               # Backer-only screens
│   │   ├── _layout.tsx           # Investor stack navigator
│   │   ├── (tabs)/               # Bottom tab navigation
│   │   │   ├── home.tsx          # TikTok-style creator feed
│   │   │   ├── assets.tsx        # Investment assets
│   │   │   ├── communities.tsx   # Joined communities
│   │   │   └── profile.tsx       # Backer profile
│   │   ├── portfolio.tsx         # Investment portfolio
│   │   ├── creator/[id].tsx      # Creator public profile & backing
│   │   └── community/            # Community chat
│   ├── (onboarding)/             # Onboarding flows
│   │   ├── onboarding.tsx        # Role selection (Backer/Creator)
│   │   ├── creator/              # Creator onboarding steps
│   │   └── investor/             # Backer onboarding steps
│   └── [shared screens]          # Settings, notifications, etc.
├── components/
│   ├── ui/                       # 51 reusable UI components
│   ├── screens/                  # Screen-specific components
│   │   ├── home/                 # Home screen components
│   │   ├── profile/              # Profile components
│   │   ├── settings/             # Settings components
│   │   ├── onboarding/           # Onboarding components
│   │   └── post/                 # Post-related components
│   └── navigation/               # Tab bar icons & buttons
├── services/                     # Firebase data layer
│   ├── auth.ts                   # Authentication functions
│   ├── users.ts                  # User CRUD & onboarding
│   ├── creators.ts               # Creator feed & data
│   ├── creatorHome.ts            # Creator dashboard data
│   ├── creatorOnboarding.ts      # Project creation
│   ├── creatorBackerz.ts         # Backer management
│   ├── wallet.ts                 # Wallet & withdrawals
│   ├── publicProfile.ts          # Public profile subscriptions
│   ├── proofs.ts                 # Milestone proof uploads
│   ├── postViews.ts              # Post view tracking
│   ├── assets.ts                 # Asset management
│   └── uploadRest.ts             # REST-based file uploads
├── models/                       # TypeScript data classes
│   ├── Creator.tsx
│   ├── Backer.tsx
│   ├── Investments.tsx
│   ├── Milestones.tsx
│   ├── Funding.tsx
│   └── [snapshots]
├── lib/
│   ├── AuthProvider.tsx          # Auth context & state
│   ├── firebaseConfig.ts         # Firebase initialization
│   ├── storage.ts                # AsyncStorage utilities
│   └── mime.ts                   # MIME type helpers
├── hooks/                        # Custom React hooks
│   ├── useGoogleAuth.ts          # Google OAuth flow
│   ├── useColorScheme.ts         # Theme detection
│   ├── useStoredState.ts         # Persistent state
│   ├── useUserDoc.ts             # User document subscription
│   └── useUserSubdoc.ts          # Subcollection subscription
├── constants/
│   └── Colors.ts                 # Theme colors
├── types/
│   └── types.ts                  # Shared TypeScript types
└── utils/
    └── pickImage.ts              # Image picker utility
```

---

## User Roles & Flows

### Role Selection

When a new user completes registration, they select their role on the onboarding screen:

```
┌─────────────────────────────────────┐
│         SELECT YOUR PATH            │
├─────────────────┬───────────────────┤
│     BACKER      │     CREATOR       │
│  ─────────────  │  ─────────────    │
│  • Back Talent  │  • Get Backed     │
│  • Build        │  • Accelerate     │
│    Portfolio    │    Career         │
│  • Earn Returns │  • Unlock         │
│                 │    Resources      │
└─────────────────┴───────────────────┘
```

### Creator Journey

```
Registration → Role Selection → Creator Onboarding → Dashboard

Creator Onboarding Steps:
1. Welcome Screen
2. Project Setup (name, bio, category, funding goal, avatar, ID verification)
3. Milestone Setup (define 3 milestones with XP rewards)
4. Investment Preview (review and publish)
```

**Creator Dashboard Features:**

- Circular funding progress visualization
- Milestone cards with status indicators
- Recent activity feed (investments, milestone completions)
- Backer count with avatar previews
- Wallet access for fund management
- Post creation for updates

### Backer Journey

```
Registration → Role Selection → Backer Onboarding → Home Feed

Backer Onboarding Steps:
1. Interests Selection (Music, Fashion, Sports, Tech, Film)
2. Backing Style (why they want to back creators)
3. Budget Range (investment capacity)
4. Confirmation
```

**Backer Home Features:**

- Full-screen vertical creator feed (TikTok-style)
- Creator profiles with funding progress
- "Back Now" button for immediate investment
- Portfolio tracking
- Community chat access

---

## Authentication System

### Supported Methods

1. **Email/Password** - Traditional registration and login
2. **Google OAuth** - Native Google Sign-In (iOS/Android)
3. **Apple Sign-In** - Native Apple authentication (iOS)

### Auth Flow Implementation

```typescript
// lib/AuthProvider.tsx
type AuthCtx = {
  hydrated: boolean; // Initial auth state resolved
  loading: boolean; // Auth operation in progress
  firebaseUser: User | null; // Firebase user object
  userDoc: UserDoc | undefined; // Firestore user document
  signInEmail: (email: string, password: string) => Promise<void>;
  signOutApp: () => Promise<void>;
};
```

### Auth State Machine

```
App Start
    │
    ├─→ Auth State Unknown (loading)
    │         │
    │         ├─→ User Found → Fetch userDoc → Check onboarding
    │         │                                      │
    │         │                    ┌─────────────────┴─────────────────┐
    │         │                    │                                   │
    │         │            Onboarding Complete            Onboarding Incomplete
    │         │                    │                                   │
    │         │            Check user.type                    Go to /onboarding
    │         │                    │
    │         │         ┌──────────┴──────────┐
    │         │         │                     │
    │         │    type=creator          type=backer
    │         │         │                     │
    │         │   /(creator)/home      /(investor)/home
    │         │
    │         └─→ No User → Go to /(auth)/login
    │
    └─→ Auth State Resolved (hydrated=true)
```

### Google Auth Hook

```typescript
// hooks/useGoogleAuth.ts
export function useGoogleAuth() {
  // Handles both Expo Go (proxy) and native builds
  // Returns: { request, response, start, completeIfSuccess }
  // Different client IDs for:
  // - iOS: GOOGLE_IOS_CLIENT_ID
  // - Android: GOOGLE_ANDROID_CLIENT_ID
  // - Web/Expo Go: GOOGLE_WEB_CLIENT_ID
}
```

### Apple Sign-In

```typescript
// services/auth.ts
export async function signInWithApple() {
  // 1. Generate nonce for security
  // 2. Request Apple authentication
  // 3. Exchange for Firebase credential
  // 4. Create/update user document
}
```

---

## Navigation Structure

### Root Layout

```typescript
// app/_layout.tsx
<ThemeProvider>
  <AuthProvider>
    <Stack>
      <Stack.Screen name="(auth)" />      // Auth group
      <Stack.Screen name="(creator)" />   // Creator group
      <Stack.Screen name="(investor)" />  // Investor group
      <Stack.Screen name="(onboarding)" /> // Onboarding group
      <Stack.Screen name="settings" />    // Shared screens...
    </Stack>
  </AuthProvider>
</ThemeProvider>
```

### Creator Tab Navigation

```
┌─────┬────────┬─────────┬─────────────┬─────────┐
│Home │ Assets │   [+]   │ Communities │ Profile │
└─────┴────────┴─────────┴─────────────┴─────────┘
                    │
                    └─→ Opens Post creation screen
```

### Investor Tab Navigation

```
┌─────┬────────┬─────────────┬─────────┐
│Home │ Assets │ Communities │ Profile │
└─────┴────────┴─────────────┴─────────┘
```

### Deep Linking

```typescript
// app.config.ts
{
  scheme: "backerz",
  ios: {
    associatedDomains: [
      "applinks:backerz-mvp.web.app",
      "applinks:backerz-mvp.firebaseapp.com"
    ]
  },
  android: {
    intentFilters: [
      // Handle /invest and /creator paths
    ]
  }
}
```

---

## Data Models

### User Document

```typescript
type UserDoc = {
  uid: string;
  email: string | null;
  name: string | null;
  type: "creator" | "backer";
  level: number; // 1-10+
  status: "beginner" | "rising" | "expert";
  experiencePoints: number;
  stockPoints: number; // For backers
  profileImagePath: string | null;
  bio: string | null;

  onboarding: {
    complete: boolean;
    currentStep: number; // 0-4
    lastUpdatedAt: Timestamp;
    finalizedAt: Timestamp | null;
    creator?: {
      draftProjectId?: string;
      projectId?: string;
    };
  };

  backer?: {
    interests: string[];
    styleReason: string[];
    budget: string | null;
  };

  createdAt: Timestamp;
  updatedAt: Timestamp;
};
```

### Creator Class

```typescript
class Creator {
  id: string;
  name: string;
  profileImagePath: string;
  bio: string;
  videoUrl: string;
  experiencePoints: number;
  funding: Funding; // { goal, received }
  milestones: Milestones; // { milestone1Complete, ... }
  backers: BackerSnapshot[];
  backersCount: number;
}
```

### Backer Class

```typescript
class Backer {
  id: string;
  name: string;
  profileImagePath: string;
  experiencePoints: number;
  stockPoints: number;
  level: number;
  investments: Investments[];
  bio: string;
}
```

### Investment Class

```typescript
class Investments {
  id: string;
  creatorSnapshot: CreatorSnapshot;
  experienceEarned: number;
  pointsInvested: number;
}
```

### Milestone Types

```typescript
type Milestone = {
  id: string;
  title: string;
  subtitle?: string;
  dueLabel?: string | null;
  xp?: number;
  status: "complete" | "active" | "upcoming";
};
```

### Wallet Types

```typescript
type WalletSummary = {
  totalEarnings: number;
  monthEarnings: number;
  availableBalance: number;
  unlockedFunds: number;
  lockedFunds: number;
  pendingWithdrawal?: {
    amount: number;
    status: "pending" | "processing" | "completed" | "failed";
    createdAt?: Timestamp;
  };
};

type WalletActivity = {
  id: string;
  type: "investment" | "bonus" | "withdrawal";
  amount: number;
  createdAt: Timestamp;
  title?: string;
  subtitle?: string;
  status?: "pending" | "completed" | "failed";
};
```

---

## Firebase Collections

### Collection Structure

```
firestore/
├── users/
│   └── {uid}/
│       ├── [user document]
│       ├── investments/           # Backer's investments
│       │   └── {investmentId}
│       ├── backing/               # Which creators backed
│       │   └── {creatorId}
│       ├── posts/                 # Creator's posts
│       │   └── {postId}
│       └── stats/
│           └── wallet/            # Wallet summary
│               └── walletActivity/
│                   └── {activityId}
│
├── creators/
│   └── {uid}/
│       ├── [public creator profile]
│       ├── backers/               # Who backs this creator
│       │   └── {backerId}
│       ├── activity/              # Activity feed items
│       │   └── {activityId}
│       └── milestones/            # Alternative milestone storage
│           └── {milestoneId}
│
├── projects/
│   └── {projectId}/
│       ├── [project document with milestones]
│       └── metrics/
│           └── summary            # Aggregated metrics
│
├── posts/
│   └── {postId}                   # Global post references
│
├── communities/
│   └── {communityId}/             # Usually = creatorId
│       ├── [community document]
│       ├── members/
│       │   └── {uid}
│       └── messages/
│           └── {messageId}
│
└── withdrawals/
    └── {withdrawalId}
```

### Key Document Schemas

**Creator Document (`creators/{uid}`):**

```typescript
{
  projectId: string;
  status: "draft" | "published";
  name: string;
  avatarUrl: string | null;
  bio: string | null;
  goalUSD: number;
  receivedUSD: number;
  backersCount: number;
  backersSample: Array<{ avatarUrl: string }>;
  hasNewPost: boolean;
  lastPostAt: Timestamp;
  latestMedia: {
    url: string;
    kind: "photo" | "video";
    audience: "backers" | "public";
    createdAt: Timestamp;
  }
  updatedAt: Timestamp;
}
```

**Project Document (`projects/{projectId}`):**

```typescript
{
  ownerId: string;
  ownerUid: string;
  status: 'draft' | 'published';
  published: boolean;
  basics: {
    title: string;
    category: 'Music' | 'Fashion' | 'Sports' | 'Tech' | 'Film';
    goalUSD: number;
    customTag: string | null;
  };
  profile: {
    fullName: string;
    bio: string;
    socials: string[];
    avatarUrl: string | null;
    idDocUrl: string | null;
  };
  milestones: Array<{
    index: number;
    title: string;
    desc: string;
    xp: number;
    date: string | null;
    status?: 'complete' | 'active' | 'pending';
  }>;
  funding?: {
    received: number;
    deadline: string;
  };
  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

---

## Services Layer

### Authentication Service (`services/auth.ts`)

```typescript
// Registration
async function registerWithEmail({ email, password, name }): Promise<User>;

// Login
async function loginWithEmail(email, password): Promise<User>;

// OAuth
async function completeGoogleLogin({ idToken }): Promise<User>;
async function signInWithApple(): Promise<User>;
```

### User Service (`services/users.ts`)

```typescript
// User type management
async function setUserType(uid, type: 'creator' | 'backer'): Promise<void>

// Backer onboarding
async function saveBackerInterests(uid, interests[]): Promise<void>
async function saveBackerStyle(uid, styleReason[]): Promise<void>
async function saveBackerBudget(uid, budget): Promise<void>

// Onboarding completion
async function finalizeOnboarding(uid, role): Promise<void>
async function finalizeCreatorOnboarding(uid, projectId): Promise<void>

// Document management
async function ensureUserDoc(uid, patch?): Promise<void>
async function publishCreatorProfile(uid, data): Promise<void>

// Backer operations
async function addBackerToCreator(creatorUid, avatarUrl?): Promise<void>
```

### Creator Onboarding Service (`services/creatorOnboarding.ts`)

```typescript
// Draft project management
async function ensureDraftProject(uid): Promise<string>

// Step-by-step saves
async function saveCreatorBasics(uid, projectId, data): Promise<void>
async function saveCreatorMilestones(uid, projectId, milestones[]): Promise<void>

// Publication
async function publishProjectAndMirror(uid, projectId): Promise<void>
```

### Creator Feed Service (`services/creators.ts`)

```typescript
// Main feed query
async function getCreatorsFeed(count = 25): Promise<Creator[]>;
// Queries creators with goalUSD > 0, ordered by goal DESC
// Hydrates with project data, milestones, funding status
```

### Creator Home Service (`services/creatorHome.ts`)

```typescript
// Real-time dashboard subscription
function subscribeCreatorHome(uid, callback): Unsubscribe;
// Returns: name, avatar, level, xp, funding, backers, milestones, activity
```

### Wallet Service (`services/wallet.ts`)

```typescript
// Subscriptions
function subscribeWalletSummary(uid, callback): Unsubscribe;
function subscribeWalletActivity(uid, callback, max = 25): Unsubscribe;

// Operations
async function fetchWallet(uid): Promise<Wallet | null>;
async function requestWithdrawal(uid, amount): Promise<string>;
```

### Public Profile Service (`services/publicProfile.ts`)

```typescript
function subscribePublicCreatorProfile(uid, callback): Unsubscribe;
// Real-time subscription with nested project data
```

---

## Key Features Deep Dive

### 1. Creator Home Dashboard

**Location:** `app/(creator)/(tabs)/home.tsx`

**Features:**

- Circular funding progress (custom SVG component)
- Milestone cards with status indicators
- XP badges with glow effects
- Recent activity feed
- Quick wallet access
- Backer avatars display

**Data Flow:**

```
subscribeCreatorHome(uid)
    │
    ├─→ creators/{uid} (real-time)
    ├─→ users/{uid} (one-time fetch)
    ├─→ creators/{uid}/backers (query, limit 4)
    ├─→ creators/{uid}/activity (query, limit 10)
    └─→ projects/{projectId} (if exists)
```

### 2. Investor Home Feed

**Location:** `app/(investor)/(tabs)/home.tsx`

**Features:**

- Full-screen vertical FlatList with paging
- Video/image preview per creator
- Gradient overlay with creator info
- "Back Now" CTA button
- Funding progress bar
- Milestone indicators

**Performance Optimizations:**

```typescript
{
  pagingEnabled: true,
  snapToInterval: ITEM_HEIGHT,
  removeClippedSubviews: true,
  initialNumToRender: 4,
  maxToRenderPerBatch: 5,
  windowSize: 7,
  getItemLayout: (_, index) => ({...}), // Pre-calculated layouts
}
```

### 3. Investment Flow

**Location:** `app/(investor)/creator/[id].tsx`

**Steps:**

1. Load creator profile with milestones
2. Display funding progress & deadline
3. Show backer count with avatar stack
4. Amount input with +/- controls
5. Display estimated returns
6. Execute backing transaction

**Transaction (Batch Write):**

```typescript
const batch = writeBatch(db);

// 1. Add to creator's backers
batch.set(backerRef, { uid, amountLastUSD, backedAt, ... });

// 2. Add to user's backing list
batch.set(myBackingRef, { creatorUid, amountLastUSD, ... });

// 3. Add to community members
batch.set(memberRef, { uid, role: 'backer', joinedAt, ... });

// 4. Increment creator's backer count (if new)
if (isNewBacker) {
  batch.set(creatorRef, { backersCount: increment(1) });
}

await batch.commit();
```

### 4. Post Creation Flow

**Location:** `app/(creator)/post/compose.tsx`

**Features:**

- Photo/video preview
- Caption input
- Audience toggle (Backers-only vs Public)
- Upload progress indication

**Upload Process:**

```typescript
async function uploadAndSavePost({ localUri, kind, caption, audience }) {
  // 1. Upload to Firebase Storage
  const { url } = await uploadImageREST({ storagePath, localUri, contentType });

  // 2. Create post document in user's posts
  await addDoc(collection(db, "users", uid, "posts"), payload);

  // 3. Mirror to global posts collection
  await setDoc(doc(db, "posts", postId), payload);

  // 4. Update creator's latestMedia (if public)
  await setDoc(
    doc(db, "creators", uid),
    {
      hasNewPost: true,
      lastPostAt: serverTimestamp(),
      latestMedia: { url, kind, audience, createdAt },
    },
    { merge: true }
  );
}
```

### 5. Wallet & Withdrawals

**Location:** `app/(creator)/wallet.tsx`

**Display:**

- Total earnings & monthly earnings
- Available balance (large display)
- Unlocked funds (ready to withdraw)
- Locked funds (pending clearance)
- Activity history with status icons

**Withdrawal Flow:**

```typescript
async function requestWithdrawal(uid, amount) {
  await addDoc(collection(db, "users", uid, "withdrawals"), {
    amount,
    status: "requested",
    createdAt: serverTimestamp(),
  });
}
```

### 6. Community Chat

**Location:** `app/(investor)/community/communityChatScreen.tsx`

**Features:**

- Real-time message subscription
- Text messages
- Image uploads (camera or gallery)
- Document attachments
- Auto-scroll to newest
- Read status tracking

**Message Types:**

```typescript
type ChatMessage = {
  text: string;
  uid: string;
  name?: string;
  avatarUrl?: string;
  createdAt?: Timestamp;
  imageUrl?: string; // For images
  fileUrl?: string; // For documents
  fileName?: string;
  uploading?: boolean; // Upload in progress
};
```

---

## Component Library

### UI Components (`components/ui/`)

| Component                    | Purpose                              |
| ---------------------------- | ------------------------------------ |
| `BackerzButton`              | Outline button with bold text        |
| `BackerzButtonFilled`        | Solid green CTA button               |
| `BackerzInputField`          | Styled text input with label         |
| `BackerzTextArea`            | Multi-line text input                |
| `BackerzDropdown`            | Picker/select component              |
| `BackerzRoundButton`         | Circular button with progress ring   |
| `FundingProgressBar`         | Horizontal funding progress          |
| `MilestoneProgressIndicator` | 3-dot milestone status               |
| `MilestoneBar`               | Single milestone progress bar        |
| `ProgressBar`                | Generic progress indicator           |
| `ProfileImage`               | Circular profile picture with border |
| `GrowthLabel`                | Percentage change badge              |
| `Loading`                    | Full-screen loading spinner          |
| `MessageBubble`              | Chat message display                 |
| `MessageInputBar`            | Chat input with attachments          |
| `BackerzInfo`                | Backer count with avatar stack       |

### Icon Components

| Component          | Purpose                |
| ------------------ | ---------------------- |
| `DiamondIcon`      | Level/XP indicator     |
| `FireIcon`         | Hot/trending indicator |
| `HandCoinIcon`     | Investment activity    |
| `LineChartIcon`    | Growth indicator       |
| `WalletIcon`       | Wallet navigation      |
| `NotificationIcon` | Notification bell      |
| `VerifiedIcon`     | Verification badge     |
| `CameraIcon`       | Photo capture          |
| `DocumentIcon`     | File attachment        |

### Navigation Components

| Component          | Purpose              |
| ------------------ | -------------------- |
| `TabHomeIcon`      | Home tab icon        |
| `TabAssetsIcon`    | Assets tab icon      |
| `TabCommunityIcon` | Communities tab icon |
| `TabProfileIcon`   | Profile tab icon     |
| `PostButton`       | Center create button |
| `TabBarBackground` | Glassmorphic tab bar |

---

## Hooks

### `useGoogleAuth`

```typescript
function useGoogleAuth() {
  // Returns
  return {
    request, // Auth request object
    response, // Auth response
    start, // () => promptAsync()
    completeIfSuccess, // () => completeGoogleLogin()
  };
}
```

### `useStoredState`

```typescript
function useStoredState<T>(key: string, defaultValue: T) {
  // Persists state to AsyncStorage
  // Auto-syncs on mount and changes
  return [value, setValue];
}
```

### `useUserDoc`

```typescript
function useUserDoc(uid: string | undefined) {
  // Real-time subscription to user document
  return { doc, loading, error };
}
```

### `useUserSubdoc`

```typescript
function useUserSubdoc(uid: string, subcollection: string) {
  // Real-time subscription to user subcollection
  return { docs, loading, error };
}
```

### `useEarlyFlags`

```typescript
function useEarlyFlags() {
  // Feature flags for early access features
  return { isEarlyAccess, features };
}
```

---

## Storage & Caching

### AsyncStorage Wrapper (`lib/storage.ts`)

```typescript
// Namespaced storage with TTL support
const NAMESPACE = "backerz";

async function setItem<T>(key, value, opts?: { ttlMs?; schemaVersion? });
async function getItem<T>(key): Promise<T | null>;
async function removeItem(key);
async function hasItem(key): Promise<boolean>;

// Batch operations
async function multiSet(pairs: [string, unknown][]);
async function multiGet<T>(keys: string[]): Promise<Map<string, T | null>>;

// Cleanup
async function clearNamespace();
```

### Storage Schema

```typescript
type Stored<T> = {
  v: T; // Value
  e?: number; // Expires at (epoch ms)
  _v?: number; // Schema version
};
```

### Caching Strategies

1. **Creator Feed:** In-memory cache with 60-second staleness check
2. **User Documents:** Real-time Firestore subscriptions
3. **Media Files:** Expo Image caching
4. **Auth State:** AsyncStorage persistence

---

## Design System

### Color Palette

```typescript
// Primary
const PRIMARY = "#00FF88"; // Neon green (CTAs, accents)
const PRIMARY_DARK = "#007C42"; // Dark green (gradients)

// Backgrounds
const BACKGROUND = "#000000"; // Pure black
const SURFACE = "#0B0B0B"; // Card backgrounds
const SURFACE_2 = "#131313"; // Elevated surfaces
const SURFACE_3 = "#1A1A1A"; // Higher elevation
const SURFACE_4 = "#232323"; // Highest elevation

// Text
const TEXT_PRIMARY = "#F9F9F9"; // Near white
const TEXT_SECONDARY = "rgba(249, 249, 249, 0.4)";
const TEXT_TERTIARY = "rgba(249, 249, 249, 0.7)";

// Status
const WARNING = "#FFBF00"; // Pending states
const ERROR = "#ff5b5b"; // Danger/remove
```

### Typography

```typescript
// Font Family: PPNeueMachina
const fonts = {
  regular: "PPNeueMachina",
  light: "PPNeueMachina-Light",
  bold: "PPNeueMachina-Bold", // Actually Ultrabold
};

// Font Sizes
const sizes = {
  display: 47, // Large numbers
  h1: 26, // Page titles
  h2: 20, // Section headers
  h3: 15, // Card titles
  body: 13, // Body text
  caption: 11, // Labels, metadata
};
```

### Spacing Scale

```typescript
const spacing = {
  xs: 3,
  sm: 7,
  md: 11,
  lg: 17,
  xl: 20,
  xxl: 30,
};
```

### Common Patterns

**Gradient Cards:**

```typescript
<LinearGradient
  colors={['#0B0B0B', '#131313', '#1A1A1A', '#232323']}
  locations={[0, 0.35, 0.7, 1]}
  start={{ x: 0.5, y: 0 }}
  end={{ x: 0.5, y: 1 }}
  style={styles.card}
/>
```

**XP Badge:**

```typescript
// Active state with glow
{
  backgroundColor: '#00FFC2',
  shadowColor: '#00FFC2',
  shadowOpacity: 0.6,
  shadowOffset: { width: 0, height: 0 },
  shadowRadius: 8,
  elevation: 6,
}
```

---

## Configuration

### Environment Variables

```typescript
// app.config.ts
const ENV = process.env.APP_ENV ?? "dev"; // 'dev' | 'prod'

const firebase = {
  dev: {
    apiKey: process.env.FB_DEV_API_KEY,
    authDomain: process.env.FB_DEV_AUTH_DOMAIN,
    projectId: process.env.FB_DEV_PROJECT_ID,
    storageBucket: process.env.FB_DEV_STORAGE_BUCKET,
    messagingSenderId: process.env.FB_DEV_MESSAGING_SENDER_ID,
    appId: process.env.FB_DEV_APP_ID,
  },
  prod: {
    /* ... */
  },
};
```

### EAS Build Configuration

```json
// eas.json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {}
  }
}
```

### App Permissions

**iOS (Info.plist via app.config.ts):**

- `NSCameraUsageDescription`
- `NSMicrophoneUsageDescription`
- `NSPhotoLibraryUsageDescription`
- `NSPhotoLibraryAddUsageDescription`

**Android:**

- `CAMERA`
- `RECORD_AUDIO`
- `READ_EXTERNAL_STORAGE`
- `WRITE_EXTERNAL_STORAGE`
- `READ_MEDIA_IMAGES`
- `READ_MEDIA_VIDEO`

---

## Development Guide

### Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run start

# Run on iOS
npm run ios

# Run on Android
npm run android

# Run tests
npm run test

# Lint code
npm run lint
```

### Project Scripts

```json
{
  "start": "expo start --dev-client",
  "android": "expo run:android",
  "ios": "expo run:ios",
  "web": "expo start --web",
  "test": "jest --watchAll",
  "lint": "expo lint",
  "reset-project": "node ./scripts/reset-project.js"
}
```

### Code Style

- **TypeScript:** Strict mode enabled
- **Components:** Functional components with hooks
- **Styling:** StyleSheet.create() at bottom of files
- **Services:** Async functions with Firestore operations
- **Naming:** PascalCase components, camelCase functions

### Adding New Screens

1. Create file in appropriate route group: `app/(role)/screenName.tsx`
2. Add to `_layout.tsx` if custom header options needed
3. Export default function component
4. Use `useAuth()` for auth state
5. Use services for data operations

### Adding New Services

1. Create file in `services/` directory
2. Import `db`, `auth`, `storage` from `@/lib/firebaseConfig`
3. Export typed async functions
4. Handle errors gracefully
5. Use real-time subscriptions where appropriate

---

## Key Architectural Decisions

1. **File-based Routing:** Expo Router for automatic route generation
2. **Role-based Navigation:** Separate route groups for creators and investors
3. **Real-time Data:** Firestore subscriptions for live updates
4. **Optimistic UI:** Local state updates before server confirmation
5. **Batch Writes:** Transaction-like operations for related documents
6. **Type Safety:** Full TypeScript coverage with strict mode
7. **Custom Fonts:** Branded typography with PPNeueMachina

---

## Security Considerations

1. **Firebase Rules:** Server-side validation (not included in codebase)
2. **Auth State:** Protected routes via AuthProvider
3. **Nonce Generation:** Secure Apple Sign-In implementation
4. **ID Verification:** Creator onboarding includes ID document upload
5. **Withdrawal Requests:** Separate collection for admin review

---

_Last Updated: January 2026_
_Version: 1.0.0_
