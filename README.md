# androidlog

The shared on-device debug log for the Android apps in this account: the
recording core, the privacy floor that decides what a log line may carry, and
(in time) the transport that persists it and hands it to the user as a bug
report.

It exists because four apps had grown their own copy of the same mechanism —
`simmo`, `snoozemo`, `typelauncher`, `clothescast`, about 7,500 lines between
them — and the copies were drifting. `LogValue.kt` was already byte-identical
between two of them apart from its doc comments; the two `DebugFileSink.kt`
copies had diverged by 525 lines; and each copy had had its own bug found in
review that the others never heard about. A bug in one is a bug in all four,
and nothing propagated it.

## Modules

| Module | What it is | What it holds |
|---|---|---|
| `:logging-core` | Plain Kotlin JVM. No Android, enforced by `verifyNoAndroid`. | The bounded buffer, the recording gate, the sink interface, the format-plus-arguments contract, the type rule that is the privacy floor, throwable rendering. |
| `:logging-android` | Android library, `minSdk` 28, **no resources**. | The platform sinks: logcat, and the persisted file with its rotation and crash record; the bug-report transport (`DebugReport`) and screenshot capture (`ReportScreenshot`); and why the previous processes ended (`ProcessExits`), pinned at the top of the next run's log. |

The share sheet and clipboard fallback are in `:logging-android` too, as
`DebugReport`. They were once meant to be a third module — a chooser title names
the app, and that reads like a resource — but the caller passes the title and
subject as strings, so nothing needed resources and no consumer pays for
resource merging. A report can now carry a **screenshot** the same way:
`ReportScreenshot.capture` shoots the window and returns a PNG [File], the app
mints a `content://` URI from its own `FileProvider`, and `DebugReport.deliver`
attaches it. The capture (`PixelCopy`, the off-thread buffer, the age-based
prune) is shared because every app hand-rolled it identically; the `FileProvider`
and its paths stay in the app — a screenshot is the app's own content, and owning
the provider here would force resources on every consumer for a picture only some
of them send. So the `:logging-report` module the resources would have needed is
not built, and may never be.

`ProcessExits.logRecent(context, log)` copies the platform's record of why the
last few processes ended (an ANR, a native crash, a low-memory reclaim, an APK
update) into the log as pinned lines, with the package's update time beside
them. Short of an uncaught exception, a process dies without a trace in its
own log, so this is the only account the next run gets. It blocks on two binder calls, so an app runs it off the main thread once its
stored recording setting is applied. The platform's free-text description is
left out unless the app passes `includeDescription = true`, and even then it
stays in the device's own copy only, cut to 300 characters on one line. A report
built with `boundedSnapshot` keeps the whole batch when it reserves
`ProcessExits.maxBatchChars()` for pinned lines. The batch is written least
useful first (the package times, then the exits oldest first), so any limit
short of that drops the newest exit last: it is the one that explains this start.
Android keeps this record from Android 11; on Android 9 and 10 the package
times are still logged, then one pinned line saying the exits aren't recorded
on that version.

Just before the newest ANR among them comes where its main thread was stuck,
read from the trace the platform kept: the top 8 frames, then the first 6 below
them in the package of the app's `Application` class (or, where a release build
renamed that, the first 6 outside the platform's own packages), one pinned line
each, numbered by their place in the stack. Before the exit, so a pinned limit
drops frames ahead of the exit they explain, never the exit.
An ANR's reason alone doesn't say which code froze the screen, and the frames
do. A frame is a code location, never a value, but it is read from a file the
system wrote, so it stays in the device's own copy like the description. On by
default; `includeAnrStack = false` turns it off, and `maxBatchChars` takes the
same flag so a report's reserve matches.

**What is not here, and will not be: the report's *contents*.** A decision
snapshot, a snooze summary, an `Intent` rendering — those are each app's own
domain. A call site summarizes its own type and passes the result through
`safe(...)`, so it stays at the call site and still crosses the floor safely.

## Consuming it

By coordinate, like any other dependency. This repository publishes a real
Maven repository into its own `maven` branch, which raw.githubusercontent.com
serves — a Maven repository is a static directory tree over HTTP, so there is
no third party in the trust path.

`settings.gradle.kts`, inside `dependencyResolutionManagement { repositories { … } }`:

```kotlin
// Scoped to the one group: without `includeGroup` this repository would be
// consulted for every unresolved coordinate in the build.
maven {
    name = "androidlog"
    url = uri("https://raw.githubusercontent.com/mikelward/androidlog/maven")
    content { includeGroup("com.mikelward.androidlog") }
}
```

`gradle/libs.versions.toml`:

```toml
[versions]
androidlog = "2.0.49"

[libraries]
androidlog-logging-core = { group = "com.mikelward.androidlog", name = "logging-core", version.ref = "androidlog" }
androidlog-logging-android = { group = "com.mikelward.androidlog", name = "logging-android", version.ref = "androidlog" }
```

And the consumer's `gradle-update.yml`, so the weekly batch can see a release
at all — the engine cannot discover versions in a repository it does not know
about, and the failure is silence rather than a red run:

```yaml
with:
  extra-repositories: |
    https://raw.githubusercontent.com/mikelward/androidlog/maven
  # Both coordinates: they share one version key, and the input exempts a key
  # only when every coordinate it pins is named. The cooldown exists to let a
  # bad third-party release be yanked before it reaches a consumer; it buys
  # nothing against a library this owner publishes and reviews.
  no-cooldown-for: |
    com.mikelward.androidlog:logging-core
    com.mikelward.androidlog:logging-android
```

### Working on both at once

`includeBuild` still works, and it is the fast edit-here-rebuild-the-app loop —
but it is opt-in, behind `-PandroidlogLocal` (or `androidlogLocal=true` in a
local `gradle.properties`), keyed on the property rather than on a sibling
checkout merely existing. A composite puts two AGP versions in one Gradle
invocation, and AGP's `AgpVersionCompatibilityRule` refuses to compare them at
all, so tracking `@main` that way meant a patch bump here failed configuration
in every consumer at once. That is what the coordinate removes.

### The version is SemVer, from `2.0.x`

`MAJOR.MINOR.PATCH`, with the usual meanings — `SPEC.md` is the contract and
this is the summary. `MAJOR.MINOR` is declared in `gradle/version-series.txt`,
and editing that file *is* the release decision. `PATCH` is what it has always
been: the number of commits on the release line, so a commit reaching `main` is
publishable exactly once and a later one can never reuse a number. It does not
reset when the minor moves — the one deliberate deviation from strict SemVer,
because a number that is unique across the repository's whole history is worth
more on an immutable coordinate than a tidy reset.

**A minor or patch bump is safe to take.** That is what the weekly
`gradle-update` batch auto-merges, and if one of them breaks a consumer, the
version was wrong — a bug here, not there. A **major** never arrives that way:
the batch holds a coordinate within its current major, so someone takes it
deliberately, with the breaking changes in front of them.

**Everything up to `1.0.48` was not SemVer**, though `1.0.x` implied it was: the
series was hard-coded and the third component was the total commit count, so a
breaking change and a typo fix produced the same bump. One did break — 
`formatLogMessage`'s `redactSensitive` parameter became `leavingDevice` — and a
consumer met it while taking what its numbers described as six patches. `2.0.x`
is the first release under the real contract.

The patch level is derived from the checkout, and there are two ways to get a number
that is wrong rather than absent. Both are worse than no answer, because a
plausible one names a release that already exists with different contents:

- **A shallow clone.** `git rev-list --count` answers anyway, with no warning.
- **A tree with no `.git` of its own.** Git discovery walks *up*, so a source
  archive unpacked inside another checkout — where a `curl | tar` lands as often
  as not — is answered by that unrelated repository.

Four things stand between either and a bad publish, and only the last is
load-bearing:

- `scripts/unshallow.sh`, run from the session-start hook, deepens the sandbox's
  clone before anything reads history. Best-effort, and it says so when it
  fails.
- `gradle/version.gradle.kts` requires that `git rev-parse --show-toplevel`
  equals this checkout, anchored to the script's own location so both entry
  points agree. Equality rather than containment: a copy vendored *into* another
  repository is contained by it either way, and only the top level tells them
  apart.
- It refuses to guess when either check fails, or when there is no `.git`
  anywhere: `<series>.0-undetermined` — `2.0.0-undetermined` today — and
  `0.0.0-undetermined` when the series file itself is missing or malformed,
  since there is then no series to name. Never a plausible number.
- The publish tasks refuse that version outright, on **every route out**:
  both task types, since `publishToMavenLocal` is a sibling of the remote
  publish task rather than a subtype; and both entry points, since the offramp
  makes `logging-core` a root that never evaluates the main build script — which
  is why the guard lives in the shared version script rather than in either
  root. Building, testing and a consumer's composite build are unaffected — the
  version is inert there — so the failure lands only where it cannot be taken
  back. It also refuses off the **release line**: a count is unique within one
  history and not across branches, so a branch forking from `main` and adding
  the same number of commits derives the same number for different contents.
  Publishing is a release action, which is what that check makes true — and the
  release line is `refs/remotes/origin/main`'s **first-parent lineage**, not
  everything reachable from it, since a merged side branch is reachable and
  "reachable" would admit after the merge exactly the commit it refused before.
  And it refuses from a **dirty** checkout: editing a tracked file does
  not move the count, so the version would stay right while the tree it names
  was wrong. Untracked files don't count — build output is not what a
  coordinate would misdescribe — and this costs nothing, because trying an
  in-progress change against a consuming app is what `includeBuild` is for.

`scripts/verify-version-derivation.sh` holds all of it, in CI and locally:
it builds each of those checkouts and asserts both directions, including that a
complete one still publishes — without that control, a build that refused
everything would pass.

`.github/workflows/release.yml` publishes on every push to `main`, into the
**`maven` branch of this repository** — a Maven repository is a static
directory tree over HTTP, and `raw.githubusercontent.com` serves one, so there
is no Sonatype account, no GPG key in CI and no third party in the trust path.
A consumer points at
`https://raw.githubusercontent.com/mikelward/androidlog/maven`.

Two jobs, and the split is the point. The first runs `./gradlew` — so it runs
dependency and plugin code — and holds no token that can write anything; it
seeds `build/maven` from what is already published, stages the release into it,
and hands the result over as a workflow artifact, which is inert data rather
than an execution environment. The second holds `contents: write`, runs no
dependency code at all, and re-derives for itself whether the merge is safe:
the staged tree must not be empty, it must *add* at least one version the
published tree does not have, nothing already published may change or
disappear, `maven-metadata.xml` — the one file every release rewrites — must
still list every version it lists today, and every newly staged version must be
listed by the metadata beside it. A guard reading a verdict the other job wrote
would not be a guard.

The "must add something" rule is what makes a silently-empty release loud.
Since the version is a commit count, every push to `main` derives a number the
published tree cannot already have, so a run that stages none is a run whose
publish did nothing — and it goes red rather than reporting success over an
unchanged branch.

A release must also move *forward*. Serializing runs does not order them: a
re-run for an older commit, executed after a newer one has published, stages a
version the tree genuinely lacks and satisfies every other rule. Gradle then
sets `<latest>` and `<release>` to whatever it just published — measured, not
assumed — so the version list stays intact while both pointers move backwards,
and `<release>` is what Maven-aware resolution reads for the current release.
Both the cause (a version at or below the published maximum) and the symptom (a
pointer that regresses) are refused, and the comparison is a version compare, so
1.0.9 → 1.0.10 is a release rather than a rejection.

Inside that second job, no checkout persists a credential and the write
capability is introduced once — as an `env:` on the final step, which is a
shell script in the workflow itself. `actions/checkout` is still handed the
job's token by its own default input, which is unavoidable while the job has
to push and is where the trust boundary genuinely sits; `actions/download-artifact`
is not, since its `github-token` input has no default and a same-run download
authenticates with `ACTIONS_RUNTIME_TOKEN`.

Releases are serialized, and a push that arrives while one is running *and*
another is already pending is superseded — its version number is simply never
published. That is a gap in the numbering, not lost content: the next release
publishes a later commit of the same library, and a consumer resolving the
newest version never sees it.

The seeding is load-bearing rather than an optimization: Gradle *merges* into a
`maven-metadata.xml` it finds at a `file:` repository and *replaces* one it does
not, so publishing into an empty directory writes metadata naming only the newest
release while every earlier artifact stays on the branch — intact-looking, and
resolving one version.

### An offramp build includes `logging-core/`, not the root

Several consumers keep a second Gradle root scoped to their pure-Kotlin
modules, for the sandbox where Google Maven is unreachable and AGP therefore
cannot resolve at all (snoozemo's `core/settings.gradle.kts`, clothescast's).
Where such a build needs `logging-core`, it includes **this repository's
`logging-core/` directory** rather than its root:

```kotlin
includeBuild(androidlog.resolve("logging-core"))
```

`includeBuild` configures every project in the included build, not only the one
dependency substitution selects — so including the root evaluates
`:logging-android`, which applies the Android plugin, and the root build script,
which resolves the AGP plugin marker even under `apply false`. An offramp that
exists *because* AGP cannot resolve would then fail on exactly that. The
directory carries its own settings file for this; the coordinate and the
substitution are unchanged.

An ordinary consumer build needs AGP anyway and keeps including the root.

### What the pin buys, and what it still costs

A merge here no longer reaches anyone's build. Each consumer names a version,
and a bad merge is caught by this repository's own pull request or by the
consumer's bump PR — never by four apps going red at once, which is what
tracking `@main` through a composite build meant and what actually happened on
2026-08-30.

What is still true is the direction the failure points. In the sibling `lanes`
and `codex-review` repositories a bad merge blocks a merge, which is safe; here
a privacy-floor regression could ship in an APK. A version pin bounds the blast
radius but does not change that, so the floor's tests live here and gate this
repository's own pull requests, and a consumer keeps a thin conformance test of
its own.

The cost of the pin is that somebody has to take it. That is what the weekly
`gradle-update` batch is for, and why the version has to mean something: the
batch takes a minor or patch unread, so a breaking change mislabeled as either
lands in four apps with nobody looking. See `SPEC.md`.

## Using it

Each app declares its own singleton, so call sites read in that app's
vocabulary and a test can build a fresh instance:

```kotlin
object SnoozemoLog : DebugLog()

SnoozemoLog.addSink(LogcatSink("SnoozemoDebug"))

SnoozemoLog.event("departed anchor, distance %sm accuracy %sm", 180, 12)
SnoozemoLog.failure(e, "departure test failed for %s", safe("wifi"))
```

Five levels, lowest first: `verbose`, `event`, `info`, `warning` and `error`.
Two of them also take a throwable ahead of the format — `failure(t, …)`, which
is `warning`'s throwable form under a distinct name so the compiler catches a
throwable passed as a trailing argument, and `error(t, …)`.

The level is handed to each sink rather than left in the rendered line for
someone to parse back out, so `LogcatSink` maps it to the matching logcat
severity — which is what anyone reading `adb logcat` filters on.

To keep the log across the process ending — a crash *or* a silent kill — add
the file sink, early in `Application.onCreate`:

```kotlin
val files = DebugFileSink(SnoozemoLog, this)
files.start()               // rotates the previous run aside, installs a crash handler
SnoozemoLog.addSink(files)
```

`start()` before `addSink`, so the rotation is queued ahead of this run's first
write. Everything it does touches disk on its own daemon worker, so neither call
blocks the cold-start path.

### Sinks that leave the device

A sink registered without a destination stays on the device and is handed the
full rendering. One that will forward what it receives — a crash reporter's
breadcrumbs, an analytics event, anything automatic — says so, and is handed the
reduced rendering instead:

```kotlin
SnoozemoLog.addSink(
    object : DebugLog.Sink {
        override fun log(line: String) = Unit
        override fun log(line: String, level: Char, throwable: Throwable?) {
            Crashlytics.log(line)
            throwable?.let { Crashlytics.recordException(it) }
        }
    },
    DebugLog.Destination.OFF_DEVICE,
)
```

That sink now sees `joined ••• at 3` where the device's own copy reads
`joined ExampleWifi at 3`. The throwable it is handed is rebuilt with **no
message from any link** — every type and every frame kept, which is what a
non-fatal is read for — so it can go straight to `recordException` without one
quoting what it was given. A device sink gets the original instead. Widening
one value is `safe(...)`'s job, at the call site.

A sink that only wants the line stays a lambda: the three-argument form is
defaulted through, so `addSink({ Crashlytics.log(it) }, OFF_DEVICE)` still
works.

There are exactly two destinations and a sink cannot invent a third: it says
what it **is**, and the library decides what that gets. That is the difference
between this and a sink choosing its own rendering, which is the thing the
floor forbids — the reduction never depends on a sink remembering to ask for
it.

**The destination is not a consent switch.** Whether the app may send anything
at all is the app's decision, tied to a settings toggle and a Play Data Safety
declaration; that belongs in the sink, which can simply do nothing when the
answer is no. The destination only decides what the text says if it goes.

The previous run is then `files.readPreviousRun()`, which hands back a handle
whose `text` is the report. **Sharing deletes nothing**: whether a report was
actually sent is unknowable (the share sheet reports nothing back), so the
earlier runs stay on disk under their own retention rule, the newest five runs
of up to 150,000 characters each, and `DebugReport.deliver` only lowers the crash
banner once the copy lands. `files.clearPreviousRun(handle)` still deletes
exactly the runs a handle names, for an app that means to. `files.unacknowledgedCrash` says whether a prior run
ended in an uncaught exception and the user has neither shared nor dismissed it —
the state a post-crash banner shows on. It is *derived* on the worker rather than
maintained by screens, so two screens cannot write stale answers over each other;
observe it with `addCrashListener`, ask for a refresh with `requestCrashRecompute()`
when a screen opens, and lower it with `acknowledgeCrashBanner()`. A dismissal
always lowers it, even when a crash log cannot be renamed or read: the log stays
on disk, and the banner returns only when a later check reads that file as a crash.

It is not a `StateFlow`, because this library takes no third-party runtime
dependency and coroutines would reach every consumer's APK to deliver one
boolean. Wrapping the listener in a `MutableStateFlow` is three lines in the app,
and the flow belongs there — the derivation is the part worth sharing.

A few lines a run — what ended the previous process, when the package was last
updated — go through `pinnedEvent(...)` instead, which records the line and
keeps a second reference so it survives the ring evicting it:

```kotlin
SnoozemoLog.pinnedEvent("previous process ended as %s", reason)
```

They are written once each, and a busy device fills a few hundred ring entries
in well under two hours — so by the time a user shares a report, the lines
explaining how the run started are routinely gone, which is what they were
added to answer. The persisted file holds a slice of its budget back for them,
since a tail keeps the newest and drops the oldest, which is the opposite of
what they need. Reserve it for lines written a handful of times a run: the
pinned buffer is bounded too, so a chatty caller evicts the start-up lines from
the one place keeping them.

## Sharing it

The app decides what the report says; the library gets it to the user:

```kotlin
// Off the main thread — it reads the prior run's files.
val report = DebugReport.collect(SnoozemoLog, files) {
    buildString {
        appendLine("Snoozemo debug log")
        appendLine(describeCurrentSnooze())
    }
}

// On the main thread — it touches the clipboard.
when (DebugReport.deliver(context, SnoozemoLog, report, subject, title, label)) {
    ShareOutcome.SHARED -> Unit                  // the sheet is its own confirmation
    ShareOutcome.COPIED_ONLY -> toast("Copied")  // say so, or the user shares again
    ShareOutcome.FAILED -> toast("Couldn't share")
}
```

Two calls rather than one `suspend` function, because this library takes no
third-party runtime dependency and so cannot hop threads for you — your own
scope is a better place for that choice anyway.

**A report is at most 18,000 characters** (`DebugReport.MAX_REPORT_CHARS`), so
it arrives whole wherever it is pasted — a chat, an issue, an email — not just
through the share sheet. Reports at the old 60,000 were cut at about their
first 20,000 characters when pasted, which took the newest lines. The earlier
runs get up to 4,000 of it (`MAX_EARLIER_RUNS_CHARS`), newest lines kept. The
rest is yours,
`DebugReport.APP_SECTION_CHARS` (14,000): keep your section within it and it
always arrives whole; past that, `collect` cuts it from the middle, at line
breaks where it can, and says how many characters went.

So the cut never has to choose for you, cap each part of your section: a
summary, any list held to its newest or nearest few with a count of the rest,
and then this run's log, which takes whatever room is left.
`DebugReport.logLines(log, budgetChars)` gives you that log: why the previous
processes ended (pinned) first, then the newest lines.

An app building its own report reads the earlier runs the same way, with
`DebugFileSink.readPreviousRun(budgetChars)`. Bound the read rather than
trimming its text afterwards: the handle names the files the text carries, so
a handle for the whole text deletes runs a later trim cut away.

To send a **screenshot** alongside the text, hand `deliver` a `content://`
[Uri] as the trailing `screenshot` argument. `ReportScreenshot.capture` does the
capture — the hardened part every app was hand-rolling the same way — and
returns the PNG as a plain [File]; the app turns that into a URI through its own
`FileProvider`:

```kotlin
// The library captures and persists the PNG; the app mints the URI from a
// FileProvider it declares, so the provider (and its resources) stay app-side.
// Call capture() off the main thread — it blocks on the copy.
val dir = File(cacheDir, "bug-reports")
val shot: Uri? = withContext(Dispatchers.IO) {
    ReportScreenshot.capture(activity, dir, SnoozemoLog)
}?.let { FileProvider.getUriForFile(this, "$packageName.fileprovider", it) }
DebugReport.deliver(activity, SnoozemoLog, report, subject, title, label, screenshot = shot)
```

`capture` shoots `activity.window` (a dialog over it is a separate window, so an
`AlertDialog` and its scrim are not in the shot), writes the PNG to `dir`, prunes
old captures by age, and returns the file — or `null` (a finished window, a
failed `PixelCopy`, a persist error), which becomes a text-only report rather
than a dropped share. Every failure is logged sanitized. The app mints the URI
from a `FileProvider` **it** declares — the authority and paths are the app's, so
the library keeps its no-resources promise (it takes the capture no further than
a file for the same reason). `deliver` then flips the intent to `image/png` and
grants the chosen target read access to the URI; a `null` screenshot (the
default) shares text only. The clipboard still carries the text alone: it is the
retained fallback the outcome is gated on, and a paste cannot recover an image.
Omit the argument and nothing changes for an app that shares text.

Sharing deletes nothing. A landed **clipboard copy** lowers the crash banner for
every crash, one too old to fit the report included, and nothing else changes: the runs stay on disk
under the sink's own retention, and a later report may carry some of the same
lines. A chooser reports nothing back, so its launch is not evidence anything
was sent and does not lower the banner. `COPIED_ONLY` is the case worth telling
the user about: no sheet and no error reads as "the tap did nothing".

You write what your app has to say; **the prior run is appended for you**. That
is deliberate rather than a convenience: passing it in and trusting the returned
text to contain it means a builder that ignores it still gets it marked as
delivered, and the banner then comes down for a crash nobody saw. An app that
wants no prior run passes a null sink, which reads nothing.

A payload builder that throws is contained — its section names the exception
type, and the failure itself is recorded in the log the report already carries
— and the prior run is still appended, because it was read regardless of what
the app's own section managed to say.

The rule that matters: **a log call is a hard-coded format string plus
arguments.** The literal is safe by construction; each argument is carried or
withheld on its own by its type, and every `String` is withheld unless the call
site wraps it in `safe(...)`. Interpolating into the format string defeats that,
and nothing can enforce it but review.

**The rule is a boundary, not an ingestion filter.** What the log records for
the device carries every argument in full — the buffer, `snapshot()`, every
`Destination.DEVICE` sink, the persisted file and any report the user shares
deliberately. `•••` appears in a rendering that is *leaving*, and there are
four of those: a `Destination.OFF_DEVICE` sink, `formatLogMessage(format,
args, leavingDevice = true)` for a message, `log.offDeviceTrace(throwable)` for
a stack as text, and `log.offDeviceThrowable(throwable)` for one a crash
reporter's `recordException` will take. A crash reporter or an automatic report is built from one of them,
and in all three a `String` is withheld while numbers, booleans, enums,
durations and a throwable's *type* pass untouched.

**A sink declares which destination it is**, and is handed that side's
rendering — see *Sinks that leave the device* above. Registered without one it
stays on the device and gets the full text and the original throwable;
registered `OFF_DEVICE` it gets the reduced text and the rebuilt throwable. An
app may still build something that leaves itself, from the functions above,
rather than as a sink.

The floor that decides whether a value is somebody's sits **in the app, above
this**: simmo masks a dialed number before logging it, so what the library sees
and what the device keeps is already `+61••••••678 (len=12)`. What this
rule governs is the tier below — a package name, a row id, a place name — where
the local log is the point and the copy that leaves is the risk. An app that
has reduced a value and wants it off device too says `safe(...)`; one that
wants it kept locally and withheld off device says `sensitive(...)` or simply
leaves the `String` untagged.

### What a consuming app inherits

`:logging-android` ships a `consumer-rules.pro`, which AGP merges into every
consuming app's R8 configuration. It holds one rule:

```proguard
-keepnames class ** extends java.lang.Throwable
```

A throwable bound into a `%s` placeholder is rendered as its class name and
nothing else, and the one a failure carries is rendered as its class name and
frames in anything leaving the device. Renamed by R8, that name reads `app.example.a.b` in a log a user pastes
into an email, and the one thing a failure line exists to say is gone unless the
reader also has the mapping file for that exact build. Platform and JDK
exceptions were never affected; R8 does not rename what it does not compile.

`-keepnames` prevents renaming only, so an exception class nothing references is
still shrunk away. Measured on Type Launcher's release build: **+6,496 bytes of
dex (0.17%)**, which lands as one 16 KiB page in the APK.

## Building

```sh
./gradlew check      # tests plus :logging-core:verifyNoAndroid
./gradlew test
```

`:logging-core` needs no Android SDK. `:logging-android` does.

## Conventions

`AGENTS.md` (symlinked as `CLAUDE.md`).
