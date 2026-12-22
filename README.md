# Plex Wear

Listen to your Plex music on a Wear OS watch. Stream over the watch’s own
connection or download an album before you leave home. You don’t need a
companion phone app.

## Play music

Choose **Sign in with Plex** on the watch and enter the code at
[plex.tv/link](https://plex.tv/link). Open a music library or playlist,
pick something from **Recent**, or search by voice or keyboard.

To pause or resume music playing on another device, open **Active streams**
and choose the player. The music stays on that device.

## Listen offline

Choose **Download collection** to save a whole album or playlist. If you’ve
filtered the list, **Download results** saves just the matches on screen.
Find your music in **Downloads**, even when the server is offline.

Automatic caching is off by default. It saves one upcoming track while you’re
charging on an unmetered connection. For a trip, download the music yourself.

## Build from source

From the project directory with an Android-compatible JDK:

```sh
export GRADLE_USER_HOME="$PWD/.gradle-local"
./gradlew testDebugUnitTest assembleDebug assembleRelease
```

The [guide](docs/guide.md) covers server selection, playback, download limits
and developer setup. See also [release signing](docs/android-release-signing.md)
and [CI builds](docs/CI.md).
