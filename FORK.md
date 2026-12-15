# checkmate — personal fork of URLCheck

Fork of [`TrianguloY/URLCheck`](https://github.com/TrianguloY/URLCheck) maintained by
[`READYPLAYERAI`](https://github.com/READYPLAYERAI/checkmate).
All work here is unofficial and unrelated to the upstream author.

Repo name (`checkmate`) is intentionally decoupled from the upstream project name
and the Android app id (`com.trianguloy.urlchecker`). Renaming the repo does not
affect the fork network or the app id.

## Local machine setup (already done)

* Android SDK: `/home/b/Android/Sdk` (`platforms/android-36`, `build-tools/36.0.0`).
  `ANDROID_HOME=/opt/android-sdk` is stale on this box — don't rely on it.
* `local.properties` (gitignored, machine-local) contains
  `sdk.dir=/home/b/Android/Sdk`.
* Build with **JDK 17**: `JAVA_HOME=/usr/lib/jvm/java-17-openjdk`.
  The default `java` on PATH is 27 and must not be used for AGP builds.
* Verified: `./gradlew assembleDebug` → `app/build/outputs/apk/debug/URLCheck-3.5-debug.apk`.

## Remotes

| remote     | url                                  | push |
| ---------- | ------------------------------------ | ---- |
| `origin`   | `git@github.com:READYPLAYERAI/checkmate.git` | yes  |
| `upstream` | `git@github.com:TrianguloY/URLCheck.git`     | **blocked** (`no_push`) |

Push to `upstream` is deliberately disabled so commits can never be aimed at
someone else's repo by accident.

## Branch model

* `master` — **pristine mirror** of `upstream/master`. Never commit here.
  Only ever fast-forwarded. Used as the base for upstream PRs.
* `personal` — long-lived integration branch. All custom features, fixes and
  release tags live here. This is what gets built and shipped.

## Daily flow

```bash
git switch personal
git pull --ff-only                  # your own work
# ... commit features on personal ...
git push
```

## Syncing with upstream

```bash
git sync         # alias: fetch upstream, ff master, push master, merge master into personal
```

Inspect what's new before syncing:

```bash
git upstream-log   # alias: log --oneline master..upstream/master
```

Or step by step:

```bash
git fetch upstream --prune --tags
git switch master
git merge --ff-only upstream/master
git push origin master
git switch personal
git merge master                  # resolve conflicts here, not on master
```

Resolve conflicts on `personal` only. `master` must stay byte-identical to
`upstream/master` (`git rev-list --count master...upstream/master` → `0 0`).

## Sending a feature upstream

Keep your patch reviewable, then open the PR from a topic branch, not from
`personal`:

```bash
git fetch upstream --prune
git switch -c fix/some-upstreamable-thing upstream/master
# re-apply / cherry-pick only the relevant commits
git push -u origin fix/some-upstreamable-thing
gh pr create --repo TrianguloY/URLCheck --base master --head READYPLAYERAI:fix/some-upstreamable-thing
```

```bash
git cherry-pick <sha>      # or: git rebase -i upstream/master
```

Never include fork-only noise (this file, rebranding, signing tweaks) in an
upstream PR.

## Building

* Requires **JDK 17** (`sourceCompatibility`/`targetCompatibility` in
  `app/build.gradle`). A newer JDK breaks the Android Gradle Plugin —
  check before reporting build failures.
* Gradle wrapper: `9.5.0`, `compileSdk 36` / `minSdk 19`.
* Debug: `JAVA_HOME=/usr/lib/jvm/java-17-openjdk ./gradlew assembleDebug`
* Release: `./gradlew assembleRelease` — needs a signing keystore; keep it and
  its passwords **outside** this repo (`~/.config/` or similar), referenced via
  `local.properties` / env vars, never committed.

GitHub Actions are disabled by default on forks. If you enable them, the
workflows inherited from upstream (`alpha`, `release`, `assets-updater`,
`codeql`, `labeler`, `comment-download-link`) were written for the upstream
repo and will mostly fail or misfire here; delete/prune rather than debug them.

## License

Upstream is GPL-3.0 (see `LICENSE`). This fork inherits it: any distributed
build must ship the source.
