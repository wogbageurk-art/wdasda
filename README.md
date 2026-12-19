# My Client

Client-side Fabric mod (Minecraft 1.21.11) with a small module system.

Modules: KillAura, AimAssist, AutoTotem, AutoCrystal, AutoAnchor, StunSlam, StashFinder.

## Use
1. Install Fabric Loader + Fabric API for 1.21.11.
2. Put the jar from `build/libs/` (or the GitHub Actions artifact) in `.minecraft/mods`.
3. Bind keys in Options > Controls > Key Binds > "My Client". Toggling shows an action-bar message.

## Build locally
This repo has no Gradle wrapper (couldn't be generated offline). Either:
- Install Gradle 9.2+ and run `gradle wrapper`, then `./gradlew build`, or
- Copy `gradlew`, `gradlew.bat` and `gradle/` from a project made at https://fabricmc.net/develop/template/

`./gradlew runClient` launches a dev client with the mod loaded.

## Build on GitHub
Push to `main` and download the jar from Actions > latest run > Artifacts.
Push a tag like `v0.1.0` to publish it on the Releases page.
(The workflow installs Gradle itself, so it works without the wrapper.)

## Notes
- Settings (ranges, thresholds) are public fields at the top of each module class.
- Written against 1.21.11 Yarn mappings, not compiled in the environment it was generated in.
  If a method name fails to resolve, check the Yarn mappings for your version.
- Only use on servers that allow modified clients.
