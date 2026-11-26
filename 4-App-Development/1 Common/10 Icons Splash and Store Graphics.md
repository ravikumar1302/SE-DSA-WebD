# Icons, Splash Screen and Store Graphics

📌 Three separate sets of images: the **app icon** on the phone, the **splash screen** at launch and the **store graphics** on the Play Store / App Store page.

## App icon

### Android: adaptive icons (Android 8+)

An adaptive icon has **two layers**. Each phone maker cuts them into its own shape (circle, squircle, rounded square).

```
 ┌────────────────────┐   108 x 108 dp full layer
 │   background       │
 │   ┌────────────┐   │
 │   │ foreground │   │   keep the logo inside the
 │   │  (logo)    │   │   centre 66 x 66 dp "safe zone"
 │   └────────────┘   │
 └────────────────────┘
```

| File | Where |
|---|---|
| `ic_launcher_foreground.png` / vector | `res/mipmap-*` or `res/drawable` |
| `ic_launcher_background` (colour or image) | `res/values` or `res/mipmap-*` |
| `ic_launcher.xml` (joins the layers) | `res/mipmap-anydpi-v26/` |
| Monochrome layer (optional) | For Android 13 "themed icons" |

### Screen densities (`mipmap-*` folders)

| Folder | Density | Icon size (legacy 48 dp) |
|---|---|---|
| `mipmap-mdpi` | 1x | 48 px |
| `mipmap-hdpi` | 1.5x | 72 px |
| `mipmap-xhdpi` | 2x | 96 px |
| `mipmap-xxhdpi` | 3x | 144 px |
| `mipmap-xxxhdpi` | 4x | 192 px |

📌 **dp** (density-independent pixel) = a size that looks the same on every screen. 1 dp = 1 px on a 1x screen, 3 px on a 3x screen.

### iOS

- One 1024 x 1024 PNG, **no transparency**. Xcode makes the smaller sizes. iOS rounds the corners itself.

### Tools that make all the sizes

| Framework | Tool |
|---|---|
| Capacitor | `@capacitor/assets` (`npx capacitor-assets generate`) |
| Flutter | `flutter_launcher_icons` |
| Any | Android Studio → New → Image Asset |

## Splash screen

The screen shown while the app starts.

| Platform | How it works |
|---|---|
| **Android 12+** | System splash: app icon in the middle on a background colour. You cannot fully replace it, only set the icon and colour |
| Android 11 and lower | Whatever the launch theme shows (often a full image) |
| **iOS** | A launch storyboard (`LaunchScreen.storyboard`) |

Capacitor (`@capacitor/splash-screen`):

```ts
// capacitor.config.ts
plugins: {
  SplashScreen: { launchAutoHide: false, backgroundColor: '#1a1a2e' },
}

// in the app, when the first screen is ready:
await SplashScreen.hide();
```

📌 Hide the splash only when your first screen has painted, so the user never sees a white flash.

Flutter: `flutter_native_splash`.

## Store graphics

### Google Play

| Asset | Size | Rules |
|---|---|---|
| **App icon** | 512 x 512 px | 32-bit PNG, max 1 MB. Play adds rounded corners and shadow |
| **Feature graphic** | 1024 x 500 px | JPEG or 24-bit PNG (no transparency). Shown at the top of the listing |
| **Phone screenshots** | 2 to 8 | Each side 320 to 3840 px, long side at most 2x the short side |
| Tablet screenshots | Optional | Needed to be featured for tablets |
| Promo video | Optional | YouTube link |

### Apple App Store

| Asset | Rules |
|---|---|
| App icon | 1024 x 1024, from the app build |
| Screenshots | Required for the largest iPhone size (and iPad if supported); up to 10 per size |
| App preview video | Optional, up to 30 seconds |

## Screenshot tips

- First 2 or 3 screenshots matter most; many users never scroll.
- Show the real app (or real gameplay for a game), with a short caption on top ("Plan your week in 1 minute", "New puzzle every day").
- Same style and colours across all screenshots.
- No fake ratings, no "#1" or "Best app" text (store policy).

## Key takeaways

- Android icons are adaptive: two layers, logo inside the safe zone, many densities.
- Use a tool (`@capacitor/assets`, `flutter_launcher_icons`) to make all sizes.
- Android 12+ splash = icon on a colour; hide it when the first screen is ready.
- Play needs a 512 icon, a 1024 x 500 feature graphic and at least 2 screenshots.

## Quick questions

1. Why is part of my logo cut off on some phones?
   - It goes outside the 66 dp safe zone of the adaptive icon.
2. Can I show a full-screen image splash on Android 12+?
   - Not as the system splash. You can show your own screen after it.
3. Feature graphic size?
   - 1024 x 500 px, no transparency.
