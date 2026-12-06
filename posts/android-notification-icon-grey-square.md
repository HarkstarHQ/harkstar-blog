---
title: "Why your Android notification icon is a grey square (and the fix)"
date: 2026-12-07
description: Android draws a notification's small icon as a white silhouette, so a full-colour app icon turns into a blank square. Here's the fix for native Android, React Native and Flutter.
---

You set up push notifications, send a test, and it arrives. Then you look at the status bar: where
your logo should be, there's a grey or white square.

Nothing is broken. Android is doing exactly what it was designed to do, with an icon it was never
meant to get.

## Why it happens

Android draws a notification's **small icon** (the one in the status bar, and at the top of the
notification itself) as a **silhouette**. It uses only the icon's transparency and ignores its
colours, then paints the shape in white, or in the notification's accent colour.

Your app icon is a full-colour picture, and usually completely opaque: a logo on a coloured
background. With the colours ignored, every opaque pixel becomes white, and a square picture becomes a
white square, which some phones then tint grey.

Firebase Cloud Messaging makes this more likely. When a notification arrives while your app is in the
background, the Firebase SDK shows it for you, and unless you tell it otherwise it uses your **app
icon** as the small icon.

## The fix: a white icon on a transparent background

You need a second icon, made for this one job:

- **A single colour, white**, on a fully **transparent** background. Only the shape matters.
- **Simple.** It's drawn at 24 × 24 dp. Thin lines and small text disappear; a bold outline of your
  logo works best.
- **A vector drawable** if you can, so one file fits every screen density. A set of PNGs works too.

A vector drawable is a small XML file. This is the star we use in Harkstar's starter apps, at
`res/drawable/ic_notification.xml`:

```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp" android:height="24dp"
    android:viewportWidth="64" android:viewportHeight="64">
  <path android:fillColor="#FFFFFFFF"
      android:pathData="M28.7,13.69L36.51,25.7L50.82,24.96L41.8,36.1L46.93,49.48L33.55,44.35L22.41,53.37L23.16,39.05L11.14,31.24L24.98,27.53Z" />
</vector>
```

Android Studio can make one from an SVG of your logo: **File → New → Vector Asset**.

Then tell Firebase to use it, and give your notifications an accent colour, in
`AndroidManifest.xml`, inside `<application>`:

```xml
<meta-data
    android:name="com.google.firebase.messaging.default_notification_icon"
    android:resource="@drawable/ic_notification" />
<meta-data
    android:name="com.google.firebase.messaging.default_notification_color"
    android:resource="@color/notification_color" />
```

with the colour in `res/values/colors.xml`:

```xml
<resources>
    <color name="notification_color">#B45309</color>
</resources>
```

The colour tints the icon in the notification itself, so your brand still shows. The status bar stays
white.

## In a Flutter app

The Android half of a Flutter app is a normal Android project, so the fix is the same:

1. Put the vector drawable in `android/app/src/main/res/drawable/ic_notification.xml`.
2. Add the two `<meta-data>` lines to `android/app/src/main/AndroidManifest.xml`.
3. Add the colour to `android/app/src/main/res/values/colors.xml`.

If you show notifications yourself with a local-notifications plugin, pass the same icon's name to it
as well: the manifest setting covers the notifications Firebase shows for you.

## In a React Native app with Expo

With a managed Expo project, the `android/` folder is generated, so the files have to come from the
config. React Native Firebase's messaging plugin takes the icon and colour:

```ts
// app.config.ts
plugins: [
  '@react-native-firebase/app',
  [
    '@react-native-firebase/messaging',
    { android: { notificationIcon: '@drawable/notification_icon', notificationColor: '#b45309' } },
  ],
],
```

It points notifications at a drawable, but it doesn't create one. In our React Native starter, a small
config plugin of a dozen lines writes the vector drawable into the generated project at build time.
[It's here to copy](https://github.com/HarkstarHQ/harkstar-react-native-starter).

For a bare React Native project, it's the native fix: the drawable, the two `<meta-data>` lines and the
colour.

## Check it

Rebuild the app (a change to resources or the manifest needs a new build, not a reload), put it in
the background, and send a notification. You should see your silhouette in the status bar, and your
accent colour in the notification.

If it's still a square, the usual causes are:

- **The icon isn't transparent.** A white logo on a white background is still a square.
- **The app wasn't rebuilt.** Uninstall it and install the new build.
- **The notification was shown by your own code**, which doesn't read the manifest settings. Pass the
  icon there too.

---

Both of our starter apps, [React Native](https://github.com/HarkstarHQ/harkstar-react-native-starter)
and [Flutter](https://github.com/HarkstarHQ/harkstar-flutter-starter), come with this already fixed,
along with sign-in, events and an abandoned-cart push. Swap the star for your own logo and you're
done.
