# Google Play Store Listing Update Guide (Impersonation Policy Fix)

Reference: [GitHub Issue #88](https://github.com/gajjartejas/MIUIAdsHelper/issues/88)  
Deadline: **December 13, 2026**  
Package ID: `com.tejasgajjar.miuiadshelper` (keep unchanged)

---

## 1. App Title (Max 30 Characters)

`Ad Settings Guide` (17 characters)

## 2. Short Description (Max 80 Characters)

```text
Independent guide to turning off ads and recommendations on supported phones.
```

77 characters.

## 3. Full Description (Max 4,000 Characters)

```text
Ad Settings Guide helps you find built-in settings for ads and recommendations in supported system apps.

Follow step-by-step instructions to find the relevant options. Where a shortcut is available, you can open the settings directly and choose which options to change.

The guides cover selected system apps on supported phones. Available settings and shortcuts vary by phone, system version, and app version.

Ad Settings Guide is an open-source project developed independently of device manufacturers.

For questions or feedback, email gajjartejas26@gmail.com.
```

---

## 4. Feature Graphic (`1024 × 500`, RGB PNG/JPEG, No Alpha)

Google flagged the previous feature graphic (`FEATURED_GRAPHIC-9494.png`), which displays the former app title.

The replacement is an original illustration of settings controls with the new title. The [upload-ready PNG](android/fastlane/metadata/android/en-US/images/featureGraphic.png) is 1024 × 500, 24-bit RGB, with no alpha channel.

![Ad Settings Guide feature graphic](android/fastlane/metadata/android/en-US/images/featureGraphic.png)

## 5. Other Assets & Metadata

- Keep the current information icon if the live listing uses the same artwork.
- The [three prepared phone screenshots](android/fastlane/metadata/android/en-US/images/phoneScreenshots) show the language picker, settings, and appearance. Four earlier captures contained device manufacturer or system app branding. Capture the guide list and guide detail from the updated Android build on a physical device before using them in the listing.
- Check custom and localized listings for old branding. Use neutral compatibility language in new listing copy.
- Keep the application ID. The saved notice identifies listing fields. Check the current notice for any additional requirements before planning a new build.

## 6. Play Console Draft and Review

1. Open **Policy status** and confirm the active notice and affected assets.
2. In **Main store listing**, update the English (US) title, short description, full description, and feature graphic from Fastlane. Apply any screenshot changes needed based on the live listing.
3. Save the changes and confirm they appear in **Publishing overview → Changes not yet sent for review**. Keep them there until submission is authorized.
4. When authorized, send the intended listing changes for review. After approval, publish them if managed publishing is enabled. Confirm that the new listing is live and that **Policy status** shows clearance.
