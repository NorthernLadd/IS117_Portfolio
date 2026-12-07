# Capsule

A Kotlin Android prototype for discovering digital time capsules through nearby Wikimedia Commons photos.

<p class="project-meta">Android prototype · Kotlin · Wikimedia Commons · Local persistence</p>

## How the prototype works

- **Discover.** With location permission, the app queries Wikimedia Commons for nearby geotagged images and displays the source, creator, and license for supported files.
- **Create and open.** A selected image becomes a discovery capsule. Opening checks the unlock time and uses a fresh location fix with an accuracy margin.
- **Keep a history.** The prototype stores opened images and unlock timestamps locally using SharedPreferences.

The prototype’s Home and Map destinations use a discovery list. The repository includes Android instrumentation tests and setup instructions for running it in Android Studio.

[View the source on GitHub](https://github.com/NorthernLadd/Capsule_Proto) · [Read the prototype notes](https://github.com/NorthernLadd/Capsule_Proto/blob/main/PROTOTYPE.md)
