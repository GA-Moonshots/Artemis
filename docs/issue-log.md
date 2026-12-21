# Issue log

Dated gotchas. Add one when you lose an hour to something — that's the whole point.

Format: `## YYYY-MM-DD — title`, then what broke, why, and the fix.

---

## 2026-12-21 — Sensors wasn't flushing last

**`register(drive, sensors)` didn't put Sensors last.** Every `SubsystemBase` registers itself in its
constructor, and Sensors is built first, so the scheduler already held it first. Registering again
leaves a subsystem where it was: the scheduler keeps them in a `LinkedHashMap`. So Sensors'
`periodic()` flushed telemetry before the drive's `periodic()` added its lines, and those went out a
loop late. Iapetus has the same line.

**Fix:** `MyRobot` unregisters both, then registers them in the order they should run. Checked
against SolversLib 0.3.6's own jar: built Sensors then drive, `register(drive, sensors)` runs Sensors
first; unregistered first, it runs the drive first. Not yet watched on a robot.

**The habit:** a comment that says what order things run in is a claim. Print the order once.

## 2026-12-17 — Auto could hand teleop (0, 0)

**Auto parked fine, then teleop started at (0, 0).** Found in Iapetus; Artemis had the same line.
Nothing in the cause depends on the route: it's down to the instant auto gets stopped.

Stopping an OpMode interrupts its thread. If that lands before or during the loop's Pinpoint read,
the SDK doesn't throw; it returns a buffer of zeros (`TimestampedI2cData.makeFakeData()`). On
Pinpoint firmware 3 and up, the driver only rejects position jumps over 5 m, so zeros pass as a real
pose. That was the last loop, so `AutoMcAutty.end()` saved (0, 0) with a fresh timestamp and teleop
believed it.

**Fix:** `PedroDrive.getLastRealPose()` skips failed reads, and `AutoMcAutty.end()` saves that.
Found by reading the SDK 12.0 source, not yet reproduced on a robot.

**How to tell:** teleop's init screen shows "Loaded", where auto says it left the robot. If auto ran
and that says 0, 0, auto saved it wrong.

**The habit:** in `end()`, don't trust a sensor reading from the last loop.

## 2026-11-23 — Face Target turned 90° the wrong way

**`DriveFaceTarget` swung about 90° away from a tag straight in front of it.** Found in Iapetus (the
Player 1 X button, aiming at a Hive). The Limelight's tag-in-robot-space pose keeps the camera's
axes: +X right, +Y down, +Z forward. `FieldMap.limelightTargetToRobot()` read them as +X forward,
+Y right, +Z up. A tag dead ahead came out as "0\" forward, a few inches left", so the robot turned
to face its side. Range was wrong too, so `nearestTarget()` could pick the wrong target and
camera-aimed launches used the wrong distance. Localization was unaffected: botpose doesn't go
through this method.

**Fix:** forward = z, left = −x, up = −y, in `limelightTargetToRobot()` and nowhere else.

**How to spot it:** in Camera Calibration, a tag 48" straight ahead reads `fwd ≈ 0`, `up ≈ 48`.

## 2026-11-16 — The SDK's sample tags passed as fixed field tags

**Camera Calibration turned on `TAG_LOCALIZATION` in a season with no fixed tags, and left it on.**
Found in Iapetus (BIOBUZZ, where every tag rides on a movable Hive). `FieldMap.localizationTags()`
skipped tags whose `fieldPosition` was `null`. SDK 12.0 never uses `null`: its short `addTag()`
stores `(0,0,0)`. So the four sample tags (583–586, always in `getCurrentGameTagLibrary()`)
counted as landmarks at dead centre, and so would any motif tag added the same way. Calibration
saw a non-empty list, switched localization on, and pushed a bogus field map to the Limelight.
`Tunables` are static, so the switch stayed on in every OpMode until the app restarted. No pose
was ever changed (`VISION_CORRECTIONS_ENABLED` stayed off). The cost was wasted work and confusing
telemetry.

**Fix:** `FieldMap.hasFieldPosition()` treats `(0,0,0)` as no position. `Sensors` ignores both
switches when the SDK lists no fixed tags, and says so on telemetry. Calibration restores both
switches in `end()`, is `@Configurable` (its "edit live on Panels" settings weren't, because Panels
only lists annotated classes), and gained `TAG_ID`, `WHOLE_TARGET`, `TAG_UP`, and `FIELD_CHECK`.

**The habit:** an OpMode that changes a `Tunables` value is changing it for every OpMode after it.
Put it back in `end()`.

## 2026-09-22 — Android Studio's Gradle upgrade broke every laptop at once

**`Failed to apply plugin 'com.android.internal.library'`, on sync and on build.** Happened in
Iapetus. At the bottom of the stack trace is the only sentence that matters: *"Plugin
'com.android.internal.library' relies on 'org.gradle.api.problems.internal.InternalProblems', a
Gradle internal API that was removed in Gradle 9.6.0."*

Android Studio offered a Gradle upgrade, someone accepted it, and a commit called "update gradle"
pushed the wrapper from 9.1.0 to **9.7.1**. The SDK pins AGP **8.13.2** in `build.gradle`, and
every AGP 8.x breaks on Gradle ≥ 9.6. The code was fine. The build tools no longer matched.

**Why "pull the latest" didn't help:** the latest commit was the one that broke it. Every pull
spread it to another laptop.

**Fix:** `gradle/wrapper/gradle-wrapper.properties` restored byte-for-byte to what the SDK ships.
The upgrade had also quietly dropped `networkTimeout` and `validateDistributionUrl`.

**What changed in Artemis because of it.** The docs already said "decline", and
`check-structure.sh` would have caught it, but only if someone had run it. Now:

- `scripts/hooks/pre-commit` refuses a commit that edits upstream's files. It lets merges through,
  and lets a file through that's been put back exactly as upstream ships it. Android Studio's first
  sync turns it on (`TeamCode/build.gradle`), and `doctor.sh` says if it's off.
- `check-structure.sh` prints the exact `git checkout` that puts each file back, and names the
  upgrade prompt when the drift is in Gradle's files.
- `build.sh` recognises a Gradle/AGP mismatch and says so, instead of 300 lines of stack trace.

The habit worth keeping: when the build breaks right after a pull, look at what the pull changed
before you look at your own code — `git log --oneline -5 -- gradle build.gradle`.

## 2026-09-20 — `reset()` doesn't cancel anything, and `cancel()`'s docs name a method that isn't there

**`reset()` is documented "Cancels all previous commands". It cancels nothing.**
`CommandOpMode.reset()` and `Robot.reset()` both call `CommandScheduler.reset()`, whose entire body
is `instance = null`. The singleton is thrown away, so scheduled commands are *dropped*, not
canceled: no command's `end(true)` runs, and every subsystem registration and default command goes
with the instance. `CommandScheduler.cancelAll()` is the method that does what that sentence
describes — it cancels each scheduled command in turn, and `cancel()` calls `end(true)`.

**Where it touches us.** `CommandOpMode.runOpMode()` calls `reset()` in a nested finally —
`finally { try { end(); } finally { reset(); } }` — so it runs at every teardown. The OpMode's
`end()` is guaranteed; a command's `end()` on that path is not. That's why the pose handoff lives in
`AutoMcAutty.end()` rather than at the end of the auto sequence. Don't put cleanup that has to run
inside a command's `end()` and expect it when the match clock stops.

Calling `reset()` mid-match is the worse case: the replacement scheduler has no registered
subsystems, so no `periodic()` runs, and odometry quietly stops updating with nothing on screen
saying so.

**Second one, same corner of the library.** `CommandScheduler.cancel()` is documented as calling
"only the interrupted method of a canceled command, not the end method", and `Command.cancel()` says
"Will call the command's interrupted() method." There is no `interrupted()` method — the lifecycle
methods `Command` declares are `initialize`, `execute`, `end(boolean)` and `isFinished`, and
`cancel()`'s body calls `end(true)`. The wording is left over from FTCLib, which SolversLib was
forked and renamed from.

Read at tag `0.3.6`, the version `TeamCode/build.gradle` asks for, rather than off the published
docs. Not reported upstream — SolversLib is a one-maintainer project and this is a comment, not a
bug. The habit worth keeping: when a dependency surprises you, read its source at the version you
actually depend on.

## 2026-09-19 — The structure check said "Clean" when it hadn't checked

**`check-structure.sh` printed "✓ Clean" after skipping its main check.** With no `upstream`
remote, an unfetched one, or the wrong repo, it warned, skipped the committed-drift comparison, and
then said upstream's files were untouched. A fresh clone has no `upstream` remote, so that was
everyone's first run. `doctor.sh` repeated it as "Repo structure clean". Now a skipped check says
so and exits 2, and `doctor.sh` reports "only partly checked". Every branch was driven in a scratch
clone: clean, not fetched, wrong repo, no remote, uncommitted edit, committed edit.
The flip side of *"a checker that cries wolf is worse than no checker"*: a checker that says
"clean" about something it never looked at is worse too.

**`diagnostics.md` said the pod offsets match Ganymede exactly.** They did until 2026-09-17, when
the Pinpoint Tuner re-measured them and both signs flipped. The retracted-lead entry below was
true when it was written; the doc now says which settings still match and which don't.

## 2026-09-19 — Vision: a heading in the wrong frame, and tags placed from the wrong moment

**MegaTag2 was told our heading in Pedro's frame.** `limelightToPedro()` reads the camera's yaw as
FTC-frame and subtracts 90°, so the heading we hand back with `updateRobotOrientation()` has to go
the other way. It didn't: it was Pedro's, 90° off. Only matters with `TAG_LOCALIZATION` on.
`FieldMap.pedroHeadingToFtc()` now does it, at the edge, where every other conversion lives.

**Tags were placed using where the robot is now, not where it was when the frame was taken.** A
frame can be up to `VISION_MAX_STALENESS_MS` (200 ms) old. Turning at 2 rad/s over 40 ms of
latency is about 5°, which moves a tag 48" away by about 4". Breadcrumbs couldn't fix it (they're
spaced by distance, and a turn in place drops none), so `PedroDrive` keeps half a second of
timestamped poses and `poseAt()` looks one up. Checked off-robot against the compiled class.

**The uploaded Limelight map said `"frc"`.** Now `"ftc"`, matching the FTC centre-origin
coordinates it carries. Limelight's docs list both types without saying what the type changes, so
this is **unverified on hardware**, like the rest of that upload.

## 2026-09-19 — A dashboard dial wired to nothing

**`Tunables.DRIVE_SPEED` did nothing.** Nothing read it. The speed `PedroDrive` actually used was a
private field seeded from `Constants.DEFAULT_DRIVE_SPEED`, and its setter had no callers. So one
number had two homes, and the one on the dashboard was the dead one: drop it for a nervous driver
and the robot, and the "Speed" telemetry line, stayed at 100%. No error anywhere. Fixed:
`PedroDrive.getDriveSpeed()` reads the Tunable every call, clamped to `Constants.MIN/MAX_DRIVE_SPEED`.
**A Tunable only works if it's read where it's used, every loop.** Before trusting a new one,
grep for a reader.

Also corrected while checking the rails: `architecture.md` quoted SolversLib's turn commands as
ending on `!follower.isBusy()`. That was 0.3.5; 0.3.6 checks heading tolerance. Still no timeout
and no `end()`, and its suggested `withTimeout(...)` ends the command but leaves the follower
holding the turn. And "the ONLY `telemetry.update()` in the project" was only true once the robot
is running: the OpModes flush their own init prompts, which is fine.

## 2026-09-19 — Path end constraints lost in a paste; Pedro 3.0.1

**Foresight's end constraints were gone.** Pasting AutoTune's `foresightConfig` output replaced the
whole block, and AutoTune doesn't generate the end constraints, so paths fell back to Pedro's
defaults for "done". It happened in Artemis and Iapetus both, despite the warning in tuning.md.
Restored, with a louder comment right where the paste lands.

**Pedro 3.0.1** includes the fix for 3.0.0 dropping the start pose (the Pinpoint resets in the
localizer's constructor, and a pose set straight afterwards could be ignored, so autonomous
started at (0,0)). Iapetus had worked around it with a 500 ms wait; bumping is the real fix.

## 2026-09-19 — Field tab gone, frame still Pedro 2, repo re-forked

**Panels showed no Field tab**, so no robot overlay. `fullpanels` 1.0.13's only change is `field`
1.0.7, and that `.aar` has no web files (1.0.6 has six). Nothing errors; the tab just isn't there.
Pinned `fullpanels:1.0.12`. Iapetus found this first.

**`FieldMap.ftcToPedro()` was still the Pedro 2 version**, a +72 shift. Pedro 3 publishes a 90°
rotation as well. It went unnoticed because vision corrections are off this season, so the only
symptom was tags drawn in the wrong place. Ported the Iapetus fix.

**Dropped two unused dependencies.** `solverslib:pedroPathing` (never imported; tying SolversLib
to a Pedro major is the thing we'd rather avoid) and FTC Dashboard (never imported, and a second
web server next to Panels).

**A game can have no fixed tags at all.** Correcting the 09-16 entry: BIOBUZZ's tags don't ship
with field positions. SDK 12.0 introduced *clusters* (several tags on one moving object, no field
position), so `FieldMap.localizationTags()` came back empty and vision was quietly computing and
drawing nothing useful. Vision now *tracks* tags, which works whether they move or not, and keeps
localization behind a switch for games that have fixed tags: [vision.md](vision.md). The game's
specifics live in its season repo. The Limelight's robot-space Y points **right** while ours
points left; the flip lives in `FieldMap.limelightTargetToRobot()`.

**GitHub fork re-parented.** `GA-Moonshots/Artemis` was a fork of the SolversLib Quickstart. It is
now a fork of `FIRST-Tech-Challenge/FtcRobotController`, created fresh and fast-forwarded to our
history. The old repo is `GA-Moonshots/Artemis-quickstart-archive`, archived. GitHub has no
"change parent" button; this is the only way. `doctor.sh` and `check-structure.sh` were still
suggesting the Quickstart as `upstream` and are fixed.

## 2026-09-16 — BIOBUZZ ready: SDK 12.0, SolversLib 0.3.6, Pedro 3, Panels 1.0.13

Our PR (SolversLib #40) was folded into SolversLib's own "Migrate to Pedro 3.0.0" commit and
shipped as **0.3.6**. Moved everything at once, because 0.3.6 only works with Pedro 3 and Pedro 3
couldn't be a version bump anyway:

- **SDK 12.0 merged from FIRST.** Clean merge; only `build.dependencies.gradle`, `README.md`, and
  AprilTag samples changed.
- **Pedro moved to Maven Central** as `com.pedropathing:revhub:3.0.0`. The old
  `maven.pedropathing.com` repo is gone from our build.
- **Pedro 3 renamed nearly everything.** `geometry.Pose` → `math.Pose` with `x()` instead of
  `getX()`. `FollowerBuilder` → `new Follower(localizer, drivetrain, new Foresight(config))`.
  `PathBuilder` → `Paths.line(a, b).constant(heading)`. `followPath` → `follow`.
  `setTeleOpDrive` → `manual(...)`. `breakFollowing` → `stop`. `turn()` / `turnTo()` are gone:
  a turn is now `hold(pose.withHeading(h))`. Headings are stored 0..2π, so anything shown to a human
  goes through `Angle.normalizeSigned` first.
- **Don't use `isBusy()` to end a turn.** While holding, it goes false after Foresight's
  `timeoutConstraint` whether or not the robot arrived. `PedroDrive.isFacing()` checks the actual
  heading instead.
- **Pedro 3 owns the drive motors.** `Mecanum` caches the last power per wheel and skips writes
  that match it, so `PedroDrive` no longer grabs the motors to zero them. That would leave the cache
  stale, and the next matching command would be silently dropped. `stop()` is `follower.stop()`.
- **Tuning is AutoTune now:** a web page at `192.168.43.1:10158`, backed by
  `com.pedropathing:tuning`. The old 17-class `Tuning.java` is replaced; see
  [tuning.md](tuning.md). The Foresight controller values in `Constants` are placeholders until the
  Foresight Tuner runs on this robot.
- **Pedro 3 dropped `PoseHistory`,** so `PedroDrive` keeps its own breadcrumb trail.

**BIOBUZZ AprilTags move.** SDK 12.0's release notes: the tags "are not suitable for absolute Field
Localization." They still ship *with* field positions, so `FieldMap`'s "has a position = landmark"
filter no longer tells them apart. A moved tag reads as confident as a fixed one and pulls odometry
toward where it started, inside the 24" jump limit, with no error. So
`Tunables.VISION_CORRECTIONS_ENABLED` now defaults to **false**, and the tag map is only uploaded
to the Limelight when it's on. Vision still runs and reports what it *would* have done.

**Not yet verified on hardware:** AutoTune's web UI, the new turn logic, and field-centric feel.
Run the tuning sequence before trusting any path.

## 2026-09-08 — Localization dead: Panels frozen, tuner never slows down

Two symptoms, one cause. The Forward Zero Power tuner builds its OWN follower from
`Constants.createFollower()` and touches none of our subsystem code — so the fact that it failed
*too* ruled out `PedroDrive`, `Drive`, and the drawing code immediately, and pointed at localization.

Ruled out by reading the libraries, not guessing:
- **Bulk caching is NOT the culprit.** `MANUAL` mode freezes sensors if nobody clears the cache,
  but SolversLib's `CommandScheduler.run()` calls `clearBulkCache()` at the end of every loop when
  the mode is MANUAL. Verified in its source.
- **`PINPOINT_NAME` was an invisible default.** Pedro defaults `hardwareMapName` to `"pinpoint"`
  internally and we never set it, so a config named anything else would fail silently. Now set
  explicitly in `Constants`.

Added `Pinpoint Doctor` (Diagnostics group): a plain LinearOpMode that reads the device directly —
no Pedro, no SolversLib, no MyRobot — reporting device id, `DeviceStatus`, update rate, and raw
encoder ticks. Push the robot; if ticks move, the sensor is fine and the fault is above it.
Playbook: [diagnostics.md](diagnostics.md).

**Retracted a bad lead.** I flagged `encoderResolution` (`goBILDA_SWINGARM_POD`) as suspect.
Checked Ganymede on GitHub: its Pinpoint block is byte-for-byte identical to ours — same pods,
offsets, and directions — and it worked all last season. So the pod type is right, and config is
not what changed. Ganymede is a useful control whenever localization misbehaves: same team, same
hardware, known-good numbers.

**What did change:** Ganymede ran SDK 11.1; Artemis is on 11.2.1 with Pedro 2.0.6. If the Doctor
reports READY with ticks moving — sensor and config both fine — that version seam is the next
place to look, not our subsystem code.

**Also fixed today, unrelated but noisy:** `check-structure.sh` reported 13 files as drift. All
false. The `upstream` remote had reverted to the SolversLib Quickstart, so the script was comparing
our FIRST-based tree against the wrong repo. Remote repointed at FIRST, and the script now refuses
to run that check at all when `upstream` isn't FIRST's SDK — a checker that cries wolf is worse
than no checker.

## 2026-08-29 — Migrated upstream: Quickstart → FIRST's SDK

The SolversLib Quickstart hadn't been touched since February and held us at SDK v11.1. Repointed
`upstream` to `FIRST-Tech-Challenge/FtcRobotController` (shared git ancestry, so it merged
normally) and jumped to **v11.2.1 / Gradle 9.1 / AGP 8.13.2**. FIRST's `TeamCode` contains only a
readme, which is why `pedroPathing/` and `samples/` are gone — those were Quickstart injections.
`Tuning.java` was rescued into `utils/` before deleting the rest. SolversLib is a *dependency*, not
an upstream; see [updating-from-upstream.md](updating-from-upstream.md).

## 2026-08-29 — SolversLib 0.3.4 hard-pins the SDK version

After moving to SDK 11.2.1 the build died with:

```
Cannot find a version of 'org.firstinspires.ftc:FtcCommon' that satisfies the version constraints:
  org.solverslib:core:0.3.4 --> org.firstinspires.ftc:FtcCommon:{strictly 11.1.0}
```

`{strictly}` can't be overridden by normal resolution. **SolversLib 0.3.5 dropped the pin
entirely** (its POM lists only kotlin-stdlib, ejml, androidx.core), so the fix was bumping to
0.3.5. Lesson: when an SDK bump fails on a version constraint, check whether the *library* pins it
before touching anything in the SDK.

## 2026-08-29 — FIRST's stock compileSdk doesn't build

FIRST v11.2.1 ships `compileSdkVersion 30` in `build.common.gradle` and
`FtcRobotController/build.gradle`. With AGP 8.13.2 and our dependency set that fails outright
("Recommended action: Update this project to use a newer compileSdk"). We keep `compileSdk 34` as
a deliberate deviation — it's in `ALLOWED_DRIFT` in `scripts/check-structure.sh`, so the structure
check reports it as expected rather than as an error. If a future merge reverts it to 30, put 34
back.

## 2026-08-29 — Android Studio silently edited settings.gradle

Found `settings.gradle` modified with a `foojay-resolver-convention` plugin block nobody added on
purpose — Android Studio wrote it during a Gradle sync. Exactly the scenario
`check-structure.sh` exists for, and it caught it. Discarded; FIRST's v11.2.1 `settings.gradle`
supplies its own `pluginManagement` block that covers the same ground.

## 2026-08-29 — Upstream's `pedroPathing/Constants.java` can't actually drive

The stub upstream ships builds a follower with no drivetrain and no localizer:

```java
return new FollowerBuilder(followerConstants, hardwareMap)
        .pathConstraints(pathConstraints)
        .build();          // no .mecanumDrivetrain(), no .pinpointLocalizer()
```

Our real config lives in [`utils/Constants.java`](../TeamCode/src/main/java/org/firstinspires/ftc/teamcode/utils/Constants.java)
instead — which also keeps it in our layer, so upstream merges never touch it. Use
`utils.Constants.createFollower()`. The upstream file stays untouched; the `Tuning` OpMode uses it.

## 2026-08-29 — GitBook says we wrote `Robot.java` / `CommandOpMode`; we didn't

The "Under the Hood" page presents both as living in "our utils folder." Diffed against SolversLib
0.3.4 sources: byte-for-byte `com.seattlesolvers.solverslib.command.Robot` and `.CommandOpMode`.
We extend the library classes directly — no shadow copies of code we don't own. Worth correcting
on the GitBook.

## 2026-08-29 — Build verified clean

`./gradlew :TeamCode:compileDebugJavaWithJavac --rerun-tasks` → `BUILD SUCCESSFUL`, warnings only
(Java 8 deprecation on JDK 25, non-incremental `OpModeAnnotationProcessor`). See
[gradle-and-android-studio.md](gradle-and-android-studio.md). Pinned: Gradle 8.9, AGP 8.7.0,
compileSdk 34.

## Template

```
## YYYY-MM-DD — title

What broke, what you were doing, the actual root cause, and the fix. "Reinstalled Android Studio"
is not a root cause.
```
