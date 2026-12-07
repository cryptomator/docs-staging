# Settings

You can configure Cryptomator to your needs. This section provides an overview of the different settings.

## General Settings[​](#general-settings "Direct link to General Settings")

After pressing the three dots ① and clicking on `Settings`, you will find options to customize Cryptomator.

![How to launch settings with Android](/img/android/launch-settings.png)![How to launch settings with Android](/img/android/settings.png)

### Cloud Services[​](#cloud-services "Direct link to Cloud Services")

This setting lists all Cloud Services. When pressing on a service, the authentication starts or if you're already authenticated, you will be logged out.

![How to handle cloud services with Android](/img/android/setting-cloud-services.png)

### Fingerprint[​](#fingerprint "Direct link to Fingerprint")

note

This setting is only available if your device supports the fingerprint authentication.

With the toggle button in the right upper corner ①, the fingerprint will be generally enabled/disabled. Using the toggle button next to the vault, it will be enabled/disabled for this vault ②.

![How to use fingerprint with Android](/img/android/setting-fingerprint-0-setup.png)![How to use fingerprint with Android](/img/android/setting-fingerprint-1-enter-pw.png)

After enabling, you have to unlock the vault using the password.

![How to use fingerprint with Android](/img/android/setting-fingerprint-2-authenticate.png)![How to use fingerprint with Android](/img/android/setting-fingerprint-3-finish.png)

To have access to the key stored in the keystore, you have to authenticate against the system using the fingerprint.

### Block App When Obscured[​](#block-app-when-obscured "Direct link to Block App When Obscured")

Under certain circumstances, Cryptomator for Android may not respond to touches.

This is most often caused by apps which apply a color filter to the device. Examples are the apps Twilight or Blue Light Filter. When disabling or uninstalling such apps, Cryptomator will work again.

The reason for Cryptomator not working is that the user interface of Cryptomator is obscured. Whenever another app obscures Cryptomator, it could intercept the input done to Cryptomator or display a false UI tricking the user into doing stuff he does not want to do. For security reasons, Cryptomator is disabled by default when obscured. The Android documentation contains [some more details](https://developer.android.com/reference/android/view/View.html#Security).

This protection can be disabled in the settings. We rather recommend to use the app without a blue light filter because this is more secure.

If you want to disable protection, the blue light filter or any app obscuring Cryptomator has to be disabled one time. Afterwards, the settings can be opened and the option "Disable app when obscured" can be disabled. And then the relevant apps can be re-enabled again.

To identify apps which could cause this, open the Android settings and navigate to **Settings - Apps - Advanced (gear icon) - Draw over other apps**. This will list the installed Apps and will show you which ones are allowed to draw over other apps. You can disable this for most apps (but not for system apps like the keyboard but this should not cause any problems).

If you see this dialog, some app is able to draw over Cryptomator:

![How to enable obscured app with Android](/img/android/setting-app-obscured.png)

### Screen Security[​](#screen-security "Direct link to Screen Security")

Android provides the possibility to prevent the system and other apps from doing screenshots, screen recordings etc. while Cryptomator is active. This feature is very important because it prevents other apps from reading data across the screen.

This feature is enabled for all our views. For some devices, e.g. a Chromebook with a second display or to create a screenshot and disable it again, we made this option configurable.

Read more: [FLAG\*SECURE](https://developer.android.com/reference/android/view/Display.html#FLAG*SECURE)

### Show Vaults in the Files App[​](#show-vaults-in-the-files-app "Direct link to Show Vaults in the Files App")

This setting lists your vaults in the Files app of Android and in the system file picker, so other apps can open and save files in your vaults. Locked vaults get unlocked when opened. This setting is enabled by default.

If you disable it, your vaults are hidden from the Files app and all access other apps were given to files in your vaults is removed.

For more information, see [Access Vault from Other Apps](/android/access-vault/.md#access-vault-from-other-apps).

### Style[​](#style "Direct link to Style")

You can choose between the following three styles:

* Automatic (follow system): Follows the system specified in the Android settings
* Light: App shows in light mode
* Dark: App shows in dark mode

![How to change style with Android](/img/android/settings.png)![How to change style with Android](/img/android/setting-style-dark.png)

## Search[​](#search "Direct link to Search")

You can use the magnifier inside the cloud node list to search for specific nodes. Thereby there are two settings:

* Live search (disabled by default)
* Search using glob pattern matching (disabled by default)

both are described in the following chapters.

### Live Search[​](#live-search "Direct link to Live Search")

If this setting is enabled, the search mode is `live`. That means, the search starts immediately after entering the search pattern.

![How to use live search with Android](/img/android/search.gif)

If it is disabled, you have to use the magnifier or the enter button in your keyboard to start the search.

### Search using glob pattern matching[​](#search-using-glob-pattern-matching "Direct link to Search using glob pattern matching")

If this setting is enabled, you have to enter a glob pattern into the search bar.

![How to use live search with Android](/img/android/search-glob-pattern.gif)

If it is disabled, the search finds every cloud node whose name contains the entered text anywhere. Upper and lower case is not relevant in this option.

## Automatic Locking[​](#automatic-locking "Direct link to Automatic Locking")

If a vault is unlocked, the automatic locking timeout counts down from the last time it was used. Access by other apps through the Files app also counts as use, so a vault doesn't get locked while another app is working in it. After the timeout expires, all vaults get locked. You can choose between:

* 1 minute
* 2 minutes
* 5 minutes
* 10 minutes
* Never

`When screen is disabled` can be deactivated so that the vaults don't get locked when the screen locks.

If `Wait for transfers` is enabled (default), automatic locking waits until running uploads and downloads have finished. This applies to the timeout and to locking when the screen is disabled. If you unlock your phone while a screen lock is still waiting for transfers, the vaults stay unlocked.

Locking a vault manually always happens immediately.

## Automatic Photo Upload[​](#automatic-photo-upload "Direct link to Automatic Photo Upload")

If the `Automatic photo upload` is enabled, all photos taken will be marked for upload and after the specified vault gets unlocked again, the upload starts.

Under the setting `Choose vault for upload`, you can specify the target vault and folder in the vault where the images will be placed.

Which pictures will be tracked, depends on the Android version on your phone:

* Nougat (API level 24 or 7.x) and later: All images which Android adds to the gallery will be uploaded to the vault
* Pre-Nougat: Only the images created with the camera will be uploaded to the vault

## Cache[​](#cache "Direct link to Cache")

Cryptomator keeps the folder contents of your vaults and a copy of each opened file on the device. This way, folders and files that have been opened before show up right away, both in Cryptomator and in the Files app. The copies of opened files are stored decrypted in Cryptomator's private app storage. Other apps only get access to a file when you open it with them. Both are kept when a vault gets locked. Apps that still have a file open can keep working with it, and their changes are uploaded after the next unlock. Everything else can only be accessed after the vault has been unlocked again.

The cache has no size or age limit. A cached copy is removed when its file is deleted, when the vault is removed from Cryptomator, or when you clear the cache.

### Clear Cache[​](#clear-cache "Direct link to Clear Cache")

This setting removes all cached files. Files with changes that haven't been uploaded yet are kept.

## Support[​](#support "Direct link to Support")

If you have problems with the app you can enable the `Debug mode`. After reproducing the problem, you can disable the `Debug mode` again and `Send log file`.

## Advanced Settings[​](#advanced-settings "Direct link to Advanced Settings")

### Workaround Opening Microsoft Files[​](#workaround-opening-microsoft-files "Direct link to Workaround Opening Microsoft Files")

With this setting enabled, files are opened in Microsoft applications with write permission.

Due to a bug in Microsoft apps, the file to be edited must be shared with these apps in a public media folder on the device. After Cryptomator is resumed, the publicly accessible file is deleted again but Cryptomator cannot influence what has happened to this file in the meantime. If its changes can't be saved to the vault, the file stays there until Cryptomator is started again a few hours later. Make sure that you are aware of this behavior when activating this option. This will only apply to Microsoft file types.

The workaround applies to files you open from within Cryptomator. Unlike with other apps, changes made in a Microsoft app are only saved to the vault once you return to Cryptomator.

### Keep Unlocked[​](#keep-unlocked "Direct link to Keep Unlocked")

With this setting enabled, all vaults remain unlocked while a file is opened by a third-party application, which can be useful in combination with the "Workaround Opening Microsoft Files".

### Accelerate Unlock[​](#accelerate-unlock "Direct link to Accelerate Unlock")

Download files to unlock the vault in the background while prompted to enter the password or biometric authentication. Keep it activated unless unlocking the vault does not work.

## Version[​](#version "Direct link to Version")

This setting displays the current version of this app.

The following sub settings are only available, if you're using the APK-Store variant of Cryptomator and not the Google Play Store one.

### Update Check Interval[​](#update-check-interval "Direct link to Update Check Interval")

Using the specified interval below, the app checks if the latest version is installed.

You can choose between the following options:

* Once a day
* Once a week
* Once a month
* Never

### Check For Updates[​](#check-for-updates "Direct link to Check For Updates")

This setting displays the timestamp of the latest update check. You can click on this setting to trigger a update check.
