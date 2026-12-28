# Idling to Rule the Gods and its online saves (this fork)

This fork is Husk 3.5.1 (Leviidev/Husk, build 151) with two changes on top, made so that Idling to Rule the Gods
(`de.shugasu.itrtg`, Unity 6) plays on an iPhone with its online saves:

1. **Google Play Games signs in with your own Google account.** The game's Save Online / Load Online then use the same player
   as on Android, so they reach the same saves on Shugasu's server.
2. **Unity 6 fixes.** Unity's writable data no longer ends up in JIT memory, which made the game crash at start with SIGBUS.
   Unity 6 runs its memory on mimalloc, which tells threads apart by the thread pointer register. Husk gives that register
   one value for all of a library's threads, so mimalloc took every thread for the same one and handed out memory still in
   use: crashes at start in the loading threads, and later in a job worker. A Unity whose engine has mimalloc is now started
   with `-systemallocator`, so its memory comes from the system's malloc (`TL_UNITY_SYSTEM_ALLOCATOR=0` keeps Unity's own
   allocators). Unity reads boot.config straight out of the APK, so the setting there could not be changed on the way.
   ITRTG also hands each frame to the screen on the GPU instead of copying it through the CPU. Since 3.4.12 the game is
   not held after each frame until the GPU has drawn it: the copy is waited for at the next frame (`TL_GPU_HANDOFF_FINISH=1`
   waits as before), and the table of the game's memory mappings is searched by halving, not read from the start.
3. **Playing without JIT** (Settings › Play without JIT, with the certificate Husk is signed with). Husk turns the game's
   libraries into signed dylibs, so the game needs no JIT and no Wi-Fi to start. Unity 6 died a moment after it started
   ("CODESIGNING Invalid Page" in iOS's crash report): Husk sent the code's reads of read-only data (Unity's relative C++
   vtables) to a writable copy, so a method's address landed in the copy, where there is no code. Read-only data is now read
   where it is, as relocations already did; converted libraries are made again once (version 11; version 12
   with Husk 3.5, which also copies the metadata C++ exceptions need).
4. **Switching apps.** When you leave Husk, a Unity game now goes through what a phone does: it loses the window's focus, is
   paused and is stopped; coming back, it is restarted, started and resumed, and gets the focus back. Husk used to pause and
   resume it only, and Unity tells a game about the focus and the stop too (OnApplicationFocus, and the pause of a player
   that allows a resizable window), so a game that counts its time away from those did not count it. Being paused makes the
   game save, so Husk also asks iOS for a few seconds of background time to let that save finish before iOS suspends Husk.

## Install, and the test channel

Add this source in AltStore, SideStore or Feather. Its address does not change:

    https://github.com/La2o/husk/releases/download/feed/source.json

It lists every build, newest first. A build from 3.4.10 on (the first that plays ITRTG with and without JIT) has a short
"What's new"; an older one says that it does not work, and why; a test build of a branch other than `main` says first that
it is one, and names the newest regular build to go back to. So the newest build a store offers can be a test build. Every
push that changes the app builds a new IPA (`.github/workflows/husk-ipa.yml`), published as a release tagged
`fork-3.5.1-<run>` (`fork-3.5-22` for 3.5.22, `fork-3.4-<run>` up to 3.4.18):

- **Its version is 3.5.<run>** (build 151.<run>), so it is always newer than the Husk 3.5.1 it replaces, and newer than the
  build before it.
- **Its What's new** comes from the `Changelog:` lines of the commits since the build before (plain text, for players). The
  GitHub release also names the branch, the commit and every commit since the build before.
- **The release also carries `Husk.app.dSYM.zip`**, the debug symbols of that exact binary, for symbolicating an iOS crash
  report (`.ips`).
- **Husk's Settings and every log show the commit** a running build is from, so a log can be matched to its build.

The test channel lists the same builds with their full release notes:

    https://github.com/La2o/husk/releases/download/feed/test-source.json

**Run workflow** on the Actions tab builds any branch, and can take a note of what to test. A change to
`scripts/update_fork_source.py` alone rewrites both sources without a build (`.github/workflows/husk-source.yml`).

Sign the IPA with your own certificate. The bundle id is Husk's own (`com.husk.app`), so it installs over Husk and keeps
your games. Back up your saves first anyway (the game's page › Back Up Saves).

## Setting up ITRTG's online saves

1. In Husk, sign in to the **Store** tab with **Sign In with Google**, using the account you play ITRTG with on Android.
   The guest (Aurora) account has no Play Games player, so it cannot be used.
   If you press Play on ITRTG with no Google account in Husk, Husk asks once whether to sign in first. Since 3.4.12 it asks
   for any game that declares Play Games in its manifest, and not again for such a game after "Play Without Signing In".
2. Open ITRTG's page in the Library. Under **Online Saves**, press **Check Play Games Sign-In**. It should show your Play
   Games player and its ID, which is the same ID the game uses on Android.
3. Play. The game signs in by itself at start, just as it does on Android.
   - **To continue an Android game:** before the game autosaves, use **Load Online** in ITRTG's own menu. It loads the
     progress stored under your player.
   - **To move this game somewhere else:** use **Save Online**. ITRTG also saves online by itself every 30 minutes.

## Updating a game

Husk had no way to update a game: a newer version downloaded from the Store became a second game in the library, with
nothing saved in it. Since 3.4.14 (3.4.13 was its test build) a game is updated in place (`src/app/Husk/GameUpdate.swift`,
`TranslationLayerStore.update`):

- **The game's page › Version** shows the version that is here, asks Google Play for the newest (**Check for Update**; also
  quietly when the page opens, at most once an hour, with the Store's session) and, when there is a newer one, downloads it
  and puts it in the game's place (**Update to …**). **Update from a File** does the same with an APK, a base APK and its
  splits, or an .xapk / .apkm / .apks bundle.
- **An APK that arrives in Husk** (a Store download, the share sheet, Files) and has the package of a game in the library
  is offered as **Update <game>**, beside adding it as a separate game.
- **What an update does:** the new files are staged inside the game's folder and checked (the same package, with its base
  APK, and not an older version: saves often do not load in one). The old APKs are set aside, the new ones moved in, the old
  ones deleted. A swap that fails, or that Husk is closed in the middle of, is undone the next time the library is read,
  and the game is as it was. Expansion files (`obb/`) are replaced only when the new version brings its own.
- **What stays:** everything in the game's data folders, as on Android. Only what Husk and the engine make again from the
  APKs is removed: the empty stand-ins for its libraries, the links to its splits, `code_cache`, and Unity's unpacked
  `il2cpp` data (which must match the new `libil2cpp.so`). A save backup leaves the same folders out.
- **Not while it is loaded:** a game that has been started in this run of Husk has its files open, so Husk asks to be
  closed and opened again first, as for restoring saves.
- With Play without JIT, the new version's libraries are converted at its first start, as for a new game.

## Debugging a build

When the online save does not find its player, or the game stops, these say why:

- **The game's log.** On the game's page, go to Technical Details › Share Log.
  - `gms: Play Games signed in (player …)` or `gms: Play Games signed out: <reason>` says whether the sign-in worked, and
    if not, why.
  - `gms: Play Games <call> -> <answer>` lines show each Play Games call the game made and what it got:
    `isAuthenticated`, `getCurrentPlayer`, the `Player` getters, `Tasks.whenAll` and `requestServerSideAccess`. For
    `requestServerSideAccess`, only the fact that a code was issued is logged, never the code.
  - `net: the game looks up <host>` lines show each server the game contacts, once each. If the save server never appears,
    the game never tried to reach it. `-- not found` means the name did not resolve.
  - `unity: command line "-systemallocator"` says the player was started with the system's malloc for its memory.
  - `javaapp: left the screen …` and `javaapp: back on the screen …` mark switching apps, and `unity: nativePause`,
    `unity: nativeResume` and `unity: nativeFocusChanged(…)` show what Unity was told (OnApplicationPause,
    OnApplicationFocus).
- **Online Saves › Copy Sign-In Details.** This copies the build, the game, the SHA-1 of the APK's signing certificate, the
  Google account, the player and the last sign-in error. It includes no passwords and no tokens. The certificate SHA-1 should
  match the one Google Play lists for the game; an APK re-signed by someone else will not sign in.
- **Husk's own log** has the same steps under `pgs`.
- **A crash:** the next launch shows the report, which now names native SIGTRAP and SIGBUS crashes. The release's
  `Husk.app.dSYM.zip` symbolicates an iOS `.ips` crash report of that build.
- **Game Settings › Debugging › Detailed Log:** for one run, the log also lists every file the game opens (`file:`) and
  every network call it makes (`net:`). A file under `/proc` or `/sys` is listed once, however often the game reads it.
  It slows the game and makes the log long, so turn it off again afterwards.

## How the sign-in works

On Android, Play services signs a game in. It asks `android.clients.google.com/auth` for a token in the game's name. The
request carries the game's package and the SHA-1 of the certificate its APK is signed with, which tells Google which game's
Play Console project the token is for. Play services then reads the player from
`www.googleapis.com/games/v1/players/me`.

Husk makes the same two requests (`src/app/Husk/Play/PlayGamesSignIn.swift`):

- it uses the long-lived account token from the Store sign-in, which Husk already keeps for Play Store downloads;
- it uses the game's own package, and the certificate digest read from the APK's v3/v2 signing block or its v1 PKCS#7 file;
- Play services is named as the caller, and the scope is `games_lite`.

The answer is a real player that Google returns for that account in that game. Husk never invents an ID and never claims
a sign-in Google did not make. With no Google account in Husk, the game is told the player is signed out, exactly as
before. `requestServerSideAccess` (a code a game's own server trades with Google) is answered the same way, with
`oauth2:server:client_id:<the game's server client>:api_scope:…`.

The runtime asks through `husk_pgs_set_host` (`src/translation-layer-next/husk-tl-playgames.h`). The game's C# reaches Play
Games through JNI, and Husk's own answers in `husk-tl-jni-gms.c` come before the APK's Java. Unity 6 games such as ITRTG
run on Husk's Java runtime, which runs the APK's own Play services client. That client finds no Play services to bind to
(`unable to connect to service … connect.service.START`), so the Java runtime gets its own table, `tl_gms_install_java`.
It holds only Play Games' entry points.

On the Java runtime, Unity finds methods with Java reflection, which only sees classes in the APK. So the answers there are
objects of the APK's own classes:

- the Tasks are real ones from its `TaskCompletionSource`, so their listeners and `Tasks.whenAll` are the library's own;
- the results are its `AuthenticationResult` and `PlayerEntity`, whose getters Husk answers.

The Play Games Unity plugin's ProGuard rules keep all of these under their names. These calls are answered:

- `GamesSignInClient.isAuthenticated` / `signIn` / `requestServerSideAccess` (both forms);
- `PlayersClient.getCurrentPlayer` / `getCurrentPlayerId`, and the `Player` getters;
- `Tasks.whenAll`, which the Play Games Unity plugin (2.x) waits on after sign-in.

The objects made there (tasks, results, players) use classes of Husk's own (`husk/gms/…`). On the Java runtime, a field
that the APK's class does not declare is kept once per class rather than once per object. Each task's result would then
have overwritten the last one's, and the plugin would have read no player after `whenAll`.

When the game's screen opens, the sign-in starts (`PlayGamesSignIn.gameStarting`), so the answer is usually ready before
Unity asks for it. The player is remembered for the session. It is also remembered on disk, per account and game, so that
offline the game keeps the same identity, as Play services would.

## If the sign-in fails

- **The account's sign-in in Husk has expired:** sign out of the Store and sign in again.
- **The account has no Play Games profile:** open Google Play Games once on an Android device, or at
  play.google.com/games, then try again.
- **Google wants consent (`NeedPermission`):** sign in to ITRTG once on an Android device with that account.
- **The picture is wrong (black, frozen, torn):** in the game's **Game Settings**, set **Frame Handoff** to **CPU Copy**.
  The game then uses the original copy path.
