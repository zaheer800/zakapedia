# PRD — Zakapedia App
**Version:** 2.0  
**Author:** Zaheer (Zakapedia)  
**Status:** Ready for Development  
**Last Updated:** June 2026

---

## 1. Overview

### 1.1 Product Summary

The Zakapedia App is the official mobile super-app for Zakapedia readers and followers. It is a single destination where Zaheer's audience — family, friends, professional contacts, and indie dev followers — can read the blog, listen to the podcast, discover all Zakapedia apps, follow the product roadmap, browse social posts, and receive push notifications for new content and app launches.

The app represents the Zakapedia brand as a whole, not any single product. It is the front door to everything Zaheer builds.

### 1.2 Problem Statement

Zaheer's output is scattered across multiple surfaces:

| Content | Where it lives today |
|---|---|
| Blog posts | zakapedia.in (Blogger, web only) |
| Podcast | Spotify (no in-blog player) |
| Apps | Individual subdomains, no central directory |
| Roadmap / events | Google Calendar embed on a blog page |
| YouTube videos | YouTube channel, no native surface |
| X / Instagram posts | Platform apps only, no aggregation |
| Announcements | No channel — no way to reach readers proactively |

Readers who want to follow Zaheer's work have to check multiple places. There is no native mobile experience and no way for Zaheer to reach his audience with a notification when something launches or publishes.

### 1.3 Vision

One app. Everything Zaheer builds and publishes. Readers install it once and stay connected.

### 1.4 Success in One Sentence

A reader installs the Zakapedia App, gets a push notification when Tap v2.0 launches, taps it, reads the launch post, and shares it — all without opening a browser.

---

## 2. Target Users

| Segment | Description | Est. Size |
|---|---|---|
| **Family & friends** | Personal network, casual followers, low tech expectations | ~50 |
| **Professional contacts** | Colleagues, LinkedIn connections interested in Zaheer's indie work | ~200 |
| **Indie dev community** | Developers following the build-in-public journey | ~100 |
| **App users** | People using InkNeighbour, WellNest, or Tap who want to follow updates | ~100 |

**Primary persona — Priya, 31, HR professional, Hyderabad**  
Knows Zaheer personally. Follows him on LinkedIn. Interested in his apps but doesn't actively check the blog. Would engage more if notified when something new launches.

**Secondary persona — Karthik, 27, software engineer, Bengaluru**  
Found Zaheer's blog through an indie dev community. Reads occasionally. Wants to know when new posts or apps drop without checking manually.

---

## 3. Goals & Non-Goals

### Goals (v1.0)
- Give readers a single native mobile surface for all Zakapedia content
- Enable Zaheer to reach his audience proactively via push notifications
- Showcase all shipped apps in a discoverable, branded directory
- Surface the product roadmap and upcoming events natively
- Aggregate social presence (YouTube, X, Instagram) in one feed
- Establish the Zakapedia brand as a coherent portfolio, not a collection of side projects

### Non-Goals (v1.0)
- User accounts or login
- In-app purchases or payments
- Comments or community features
- Search across content
- Facebook integration (no clean free embed)
- Integration with individual app backends (InkNeighbour orders, WellNest health data)
- Android widget or iOS Live Activity

---

## 4. Features & Scope

### 4.1 Feature List

| # | Feature | Screen | Priority | Notes |
|---|---|---|---|---|
| F1 | Blog feed — latest posts from Blogger JSON API | Home | P0 | Featured card + scrollable list |
| F2 | Full post reader — WebView with dark mode injection | Post Reader | P0 | Strips Blogger chrome |
| F3 | Custom WebView user agent for GA segmentation | Post Reader | P0 | `ZakapediaApp/1.0` |
| F4 | Share post — native share sheet | Post Reader | P0 | |
| F5 | Podcast episode list from RSS feed | Podcast | P0 | |
| F6 | In-app audio playback | Podcast | P0 | expo-av, background audio |
| F7 | Persistent mini player across all tabs | Global | P0 | Zustand state |
| F8 | Open episode in Spotify (fallback) | Podcast | P0 | |
| F9 | App directory — all Zakapedia apps | Apps | P0 | Name, description, status, link |
| F10 | App status badges — Live / Beta / Coming Soon | Apps | P0 | Filterable |
| F11 | Deep link to each app (opens browser) | Apps | P0 | |
| F12 | Calendar — events + blog posts unified | Calendar | P0 | iCal from public Google Calendar |
| F13 | Calendar filter — All / Events / Posts | Calendar | P0 | |
| F14 | Social tab — YouTube native card feed | Social | P0 | YouTube Data API v3 (free, 10k units/day) |
| F15 | Social tab — X timeline embed | Social | P0 | WebView of syndication.twitter.com |
| F16 | Social tab — Instagram profile embed | Social | P0 | WebView of public profile |
| F17 | Social platform switcher (YouTube / X / Instagram) | Social | P0 | |
| F18 | Push notifications — new blog posts | Notifications | P0 | Expo Push API + Supabase edge function |
| F19 | Push notifications — app launches & updates | Notifications | P0 | Same pipeline, `app-launch` channel |
| F20 | Push notification deep link → relevant screen | Notifications | P0 | post/:id or Apps tab |
| F21 | Push token registration → Supabase `zakapedia` schema | Notifications | P0 | On first launch |
| F22 | About / profile screen | About | P1 | Bio, social links |
| F23 | Pull-to-refresh on feed and calendar | Home, Calendar | P1 | |
| F24 | OTA updates via EAS Update | Infrastructure | P1 | No app store review for JS changes |

### 4.2 Out of Scope

- User login / accounts
- Bookmarks / reading list
- In-app browser for external links (use system browser)
- ClassNeighbour backend integration (not yet public)
- Dastaak backend integration (hardware project)
- WhatsApp CRM integration
- Facebook social feed

---

## 5. Screens & UX

### 5.1 Navigation

Bottom tab bar with **6 tabs** at 9px label size to fit comfortably on a 375px screen:

```
[ 🏠 Home ] [ 🎙 Podcast ] [ 📦 Apps ] [ 📅 Calendar ] [ 📡 Social ] [ 👤 About ]
```

Global mini player sits above the tab bar when a podcast episode is playing. Persists across all tab switches via Zustand.

---

### 5.2 Home — Blog Feed

**Purpose:** Latest writing from zakapedia.in

**Layout:**
- Header: "Zakapedia" (Fraunces display font) + pulsing violet dot + "by Zaheer · Hyderabad"
- First post: full-width featured card — thumbnail, category badge, title, time ago
- Remaining posts: horizontal thumbnail + title + summary + meta rows
- Pull-to-refresh
- Error state with retry button

**Data source:** `https://www.zakapedia.in/feeds/posts/default?alt=json&max-results=20`

---

### 5.3 Post Reader

**Purpose:** Read a full blog post in-app with a native dark experience

**Layout:**
- Header: back button + truncated title + share icon
- WebView loading the live Blogger post URL
- Injected CSS: dark background (#111115), white text, max-width images, Blogger chrome hidden
- Custom user agent: `Mozilla/5.0 ZakapediaApp/1.0`
- Loading spinner while page loads

**Behaviour:**
- Tapping any post card navigates here
- Tapping a `new-post` push notification navigates here
- Share button opens native OS share sheet with post URL

---

### 5.4 Podcast — The Zakapedia Show

**Purpose:** Browse and listen to podcast episodes

**Layout:**
- Header: show title + tagline
- Spotify follow banner (green)
- Episode cards: thumbnail, title, description (2 lines), duration, Play + Spotify buttons
- Active episode highlighted in violet
- Fallback: if RSS unavailable → full-screen Spotify CTA

**Data source:** Podcast RSS feed (Anchor/RSS.com)  
**Fallback URL:** `https://open.spotify.com/show/5LEUCjXduoeupm1gYXBeMz`

**Audio behaviour:**
- expo-av with `staysActiveInBackground: true` and `playsInSilentModeIOS: true`
- Mini player slides up on play, persists across all tab switches
- Close button stops audio and dismisses mini player

---

### 5.5 Apps — Zakapedia App Directory

**Purpose:** A branded, filterable directory of every app Zaheer has built

**Layout:**
- Header: "Apps" + "everything I've built" tagline
- Filter tabs: All / 🟢 Live / 🟡 Beta / 🔵 Coming Soon
- App cards: emoji icon, app name, one-line description, platform tags, status badge
- Tapping a card opens the app URL in system browser

**App entries (v1.0):**

| App | Description | Status | URL |
|---|---|---|---|
| Tap | AI-powered portfolio & bio link builder | 🟢 Live | tap.zakapedia.in |
| InkNeighbour | Home printer sharing for apartment societies | 🟡 Beta | inkneighbour.zakapedia.in |
| WellNest | Personal health logbook with AI lab report summaries | 🟡 Beta | wellnest.zakapedia.in |
| ClassNeighbour | Class management SaaS for yoga & fitness studios | 🔵 Coming Soon | — |
| Dastaak | E-ink family dashboard for your home | 🔵 Coming Soon | — |

**Data management:** Hardcoded in v1.0. Move to Supabase `zakapedia_apps` table when portfolio exceeds 6 apps or launch dates need dynamic management.

**Push notification hook:** On app launch day, send `type: 'app-launch'` notification → tapping opens Apps tab.

---

### 5.6 Calendar — Roadmap & Events

**Purpose:** Unified view of upcoming events and published blog posts by date

**Layout:**
- Header: "Calendar" + "Open GCal" button (deep links to Google Calendar)
- Filter tabs: All / 📅 Events / 📝 Posts
- Entries grouped by date, today onwards (+ last 7 days for recent posts)
- **Event cards:** amber left accent stripe, title, time or "All day", description
- **Post cards:** violet left accent stripe, POST badge, category, title — tapping opens Post Reader
- Today row highlighted in violet with animated dot
- Pull-to-refresh

**Data sources:**
- Google Calendar iCal: `a1d4l1qc145iavr0u6dr3m8id8@group.calendar.google.com` (public, no API key)
- Blog posts: Zustand store (already fetched on Home load)

**How Zaheer updates it:** Add events to Google Calendar normally. Appears in app on next refresh. Zero backend, zero code changes.

---

### 5.7 Social — Unified Social Feed

**Purpose:** Aggregate Zaheer's social presence across YouTube, X, and Instagram in one native surface

**Layout:**
- Header: "Social" + "@aleemzaheer · @zakapedia"
- Platform switcher: three tabs — ▶️ YouTube / 𝕏 X / 📸 Instagram
- Active platform tab highlighted in violet

**YouTube tab (native cards):**
- Video cards: thumbnail with play button overlay, YouTube badge, title, description, time ago
- Tapping opens video in YouTube app or browser
- Data: YouTube Data API v3 — fetches latest videos from channel `UCWPKIIZ4x8fJzbbW8oMmiYw`
- Pull-to-refresh

**X tab (WebView embed):**
- Embeds `syndication.twitter.com` public timeline for `@aleemzaheer`
- Dark mode CSS injected
- External links open in system browser
- "Open full profile" floating button → opens X app or browser

**Instagram tab (WebView):**
- Embeds `instagram.com/zakapedia` public profile
- External links open in system browser
- "Open in Instagram" floating button

**Why these implementations:**

| Platform | Why not native API? | Solution |
|---|---|---|
| YouTube | Free API available ✅ | Native card feed |
| X | API costs $100/month minimum | Free public WebView embed |
| Instagram | Meta API requires app review | WebView of public profile |
| Facebook | No clean free embed | Not included in v1.0 |

**YouTube API setup:**
1. console.cloud.google.com → Enable YouTube Data API v3
2. Create API key, restrict to bundle IDs `in.zakapedia.app`
3. Add to `app.json` extra: `youtubeApiKey`
4. Quota: 10,000 units/day free (~3 units per fetch call — plenty for personal use)

---

### 5.8 About — Profile

**Purpose:** Who is Zaheer, what is Zakapedia, how to connect

**Layout:**
- Z avatar with violet glow ring
- Name, tagline ("Indie Developer · Blogger · Podcaster"), location (📍 Tarnaka, Hyderabad)
- Bio paragraph
- "Read the blog" CTA button
- Social links grid: Twitter/X, LinkedIn, GitHub, Instagram, YouTube, Spotify
- Footer: © Zakapedia · Made with ♥ in Hyderabad

**Data management:** Hardcoded. Updated via `eas update` OTA when bio or handles change.

---

### 5.9 Mini Player (Global Overlay)

- Slides up above tab bar on episode play
- Shows: episode thumbnail, title, "The Zakapedia Show" label
- Controls: play/pause, close
- 2px gradient progress bar at top (violet → magenta)
- Spring animation on appear, ease-out on dismiss
- Persists across all 6 tab switches

---

## 6. Push Notifications

### 6.1 Channels

| Channel ID | Purpose | Trigger |
|---|---|---|
| `new-post` | New blog post published | Manual — Zaheer triggers after publishing |
| `app-launch` | New app goes live or major update | Manual — Zaheer triggers on launch day |
| `event-reminder` | Upcoming calendar event | Future: automated 1 hour before |

### 6.2 Flow

```
User installs app
  → Permission prompt on first launch
  → If granted → Expo push token registered
  → Token saved: `zakapedia.push_tokens` (token, platform, created_at)

Zaheer publishes / launches
  → POST to /functions/v1/notify
    { type, title, body, postId?, appName? }
  → Edge function fetches all tokens
  → Batch sends to Expo Push API (100/batch)
  → Users receive notification

User taps notification
  → new-post   → Post Reader for postId
  → app-launch → Apps tab
```

### 6.3 Supabase Schema

```sql
schema: zakapedia
table: push_tokens
  - id:          uuid (PK)
  - token:       text (unique)   -- ExpoPushToken[xxx]
  - platform:    text            -- 'ios' | 'android'
  - created_at:  timestamptz
  - updated_at:  timestamptz
```

### 6.4 Notification Sending Tool

A minimal internal page (Vercel or Supabase dashboard) where Zaheer fills in type, title, body, and post ID — hits the edge function. No code needed to send a notification after initial setup.

---

## 7. Technical Architecture

### 7.1 Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Expo SDK 52 + Expo Router v4 | Single codebase for Android + iOS. OTA updates. Matches existing Zakapedia stack |
| Language | TypeScript | Default across all Zakapedia projects |
| Navigation | Expo Router (file-based tabs) | Clean, matches React/Vite mental model |
| State | Zustand | Lightweight global state for podcast player + feed cache |
| Audio | expo-av | Background playback, iOS silent mode support |
| Notifications | expo-notifications | Expo-managed, integrates with EAS |
| Blog data | Blogger JSON API | No API key, CORS-friendly |
| Podcast data | RSS XML | Standard podcast enclosure format |
| Calendar data | Google Calendar iCal | Public feed, no auth needed |
| Social — YouTube | YouTube Data API v3 | Free (10k units/day), native card data |
| Social — X | WebView embed | Public syndication URL, no API cost |
| Social — Instagram | WebView | Public profile, no API review needed |
| Backend | Supabase (consolidated project, `zakapedia` schema) | Push tokens + edge function |
| Analytics | GA via WebView + custom UA | Reuses existing blog GA; app traffic segmented by user agent |
| Build | EAS Build | Cloud builds, no local Android/iOS SDK required |
| Distribution | EAS Submit → Play Store + App Store | One-command store submission |

### 7.2 Folder Structure

```
zakapedia-app/
├── app/
│   ├── _layout.tsx          # Root layout, 6-tab nav, notification setup
│   ├── index.tsx            # Home / Blog feed
│   ├── podcast.tsx          # Podcast + episode list
│   ├── apps.tsx             # App directory with filter
│   ├── calendar.tsx         # Calendar / roadmap
│   ├── social.tsx           # Social feed (YouTube + X + Instagram)
│   ├── about.tsx            # About / profile
│   └── post/[id].tsx        # Post reader (dynamic route)
├── src/
│   ├── components/
│   │   ├── PostCard.tsx     # Featured + regular post cards
│   │   ├── AppCard.tsx      # App directory card
│   │   ├── VideoCard.tsx    # YouTube video card
│   │   └── MiniPlayer.tsx   # Persistent podcast player
│   └── utils/
│       ├── theme.ts         # Brand colors, typography, spacing
│       ├── feed.ts          # Blogger RSS + podcast RSS + YouTube fetchers
│       ├── notifications.ts # Push token registration
│       └── store.ts         # Zustand store
├── supabase/
│   ├── migrations/
│   │   └── 001_push_tokens.sql
│   └── functions/
│       └── notify/index.ts  # Unified notification edge function
├── app.json                 # Expo + EAS config (incl. youtubeApiKey)
└── eas.json                 # Build profiles
```

### 7.3 App Identifiers

| Field | Value |
|---|---|
| Android package | `in.zakapedia.app` |
| iOS bundle ID | `in.zakapedia.app` |
| Expo slug | `zakapedia-app` |
| Sending domain | `mail.zakapedia.in` (single Resend domain, all Zakapedia apps) |
| Supabase project | Single consolidated project, `zakapedia` schema for app data |

---

## 8. Distribution

### 8.1 Android — Google Play Store *(primary)*

1. One-time $25 Google Play Developer registration
2. `eas build --platform android --profile production` → signed AAB
3. Upload to Play Console → fill store listing → submit
4. Approval: 1–3 days
5. Users find via Play Store search: "Zakapedia"

### 8.2 iOS — App Store *(phase 2)*

1. $99/year Apple Developer account
2. `eas build --platform ios --profile production`
3. `eas submit --platform ios`
4. Prioritise Android first, iOS after Android is stable

### 8.3 Direct APK *(family & friends, immediate)*

1. `eas build --platform android --profile preview` → APK file
2. Host on Supabase Storage or Google Drive
3. Share link — "tap to install"
4. Recipients enable "Install unknown apps" once in Android settings
5. Use while Play Store review is pending

### 8.4 OTA Updates

```bash
eas update --branch production --message "Added ClassNeighbour to Apps tab"
```

- No app store review required
- Users get update silently on next open
- Use for: new app entries, copy changes, UI fixes, new social handles
- New `eas build` only needed when adding native packages

---

## 9. Launch Plan

| Phase | Action | Timeline |
|---|---|---|
| **Alpha** | Build locally, test on device via Expo Go | Week 1 |
| **Beta APK** | `eas build preview` → APK → share with 5 family/friends | Week 2 |
| **Play Store** | Submit AAB, await review, publish | Week 2–3 |
| **Announce** | Blog post + LinkedIn + WhatsApp broadcast | Week 3 |
| **App Store** | iOS build + submission | Week 5–6 |

---

## 10. Success Metrics

| Metric | Target (30 days post-launch) |
|---|---|
| App installs (Android) | 50+ |
| Push token registrations | 35+ |
| Push notification open rate | >25% |
| Blog sessions via app (GA) | >150 |
| Podcast plays in-app | >30 |
| App directory taps | >50 |
| YouTube video opens from Social tab | >20 |

---

## 11. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Blogger RSS slow or CORS issues | JSON API (`?alt=json`) is CORS-safe, no key needed |
| Podcast RSS has no audio URLs | Graceful fallback to Spotify deep link |
| Google Calendar iCal unavailable | Show cached entries; pull-to-refresh when back online |
| YouTube API quota exceeded | 10k units/day free; personal usage is ~3 units/fetch — negligible risk |
| X embeds break if Twitter changes syndication URL | Fall back to "Open X profile" CTA button |
| Instagram requires login to view profile | Fall back to "Open in Instagram" CTA |
| Play Store review rejection | Include privacy policy URL; app has real, substantial content |
| Push permission denied by user | App fully usable without notifications |
| Home server Ollama exposed before ready | AI chat deferred to v2.0, contingent on thermal paste fix + Tailscale + auth |

---

## 12. Future Versions

| Feature | Version |
|---|---|
| Bookmarks / reading list (local storage) | v1.1 |
| Notification preferences (posts vs launches) | v1.1 |
| Dynamic app directory via `zakapedia.apps` table | v1.2 |
| In-app changelog / release notes per app | v1.2 |
| Search across posts and episodes | v1.3 |
| AI chat — home server Ollama, invite-only for family & friends | v2.0 |
| Zakapedia widget (Android home screen) | v2.0 |

---

*Built under the Zakapedia brand · zakapedia.in · Hyderabad, India*  
*Sole developer: Zaheer · Estimated build time: 4 hrs/week across 4–6 weeks*
