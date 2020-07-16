Internal checklist for releasing BETA app.

* [x] ~Use production firebase config _(see dropbox)_ and generate signed APK~ See [PR #80](https://github.com/amardeshbd/android-constraint-layout-cheatsheet/pull/80)
* [x] Generate release build using Android Studio (use V2 signer) - Gradle does **NOT** work, as it's not setup to build release APKs.
* [x] Go to https://console.firebase.google.com/ and use Test Lab with new release while other steps are being done
* [x] Tag release
* [x] Upload binary APK in the GitHub and tag repository as well with the updated version
* [x] Finally, upload API with release notes to https://play.google.com/apps/publish/