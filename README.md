# Reclaiming 60 - 80 GiB on macOS (Step-by-Step Developer Cleanup)

A step-by-step log of reclaiming **60 GiB** on a 256 GB MacBook Air using only built-in macOS CLI tools—removing **only caches, old runtimes, and regenerable build artifacts** without uninstalling any active apps, toolchains, or wiping browser logins.

## Summary

| Metric | Before | After | Change |
| :--- | :--- | :--- | :--- |
| **Available Space (`df -h /`)** | `26Gi` | `86Gi` | **+60 GiB reclaimed** |
| **Volume Capacity** | `38%` | `16%` | `-22%` |

### Breakdown by Area

| Step | Target | Before | After | Reclaimed |
| :--- | :--- | :--- | :--- | :--- |
| 2 | `~/Library/pnpm` (global store) | `13G` | `924M` | **~12.1 GB** |
| 3 | Xcode `DerivedData` | `4.2G` | `0B` | **4.2 GB** |
| 4 | iOS Simulator Runtimes & Devices | `27.8G` runtimes + `8.7G` devices | 1 runtime + `5.2G` devices | **~21.5 GB** |
| 5 | `~/Library/Caches` | `7.5G` | `2.0G` | **~5.5 GB** |
| 6 | Chrome & GoogleUpdater caches + leftover app data | `3.7G` + `64M` | `~1.0G` | **~2.8 GB** |
| 7 | `~/.npm/_npx` | `1.0G` | `3.1M` | **~1.0 GB** |
| 8 | `~/.cache` (`node`, `puppeteer`, `codex-runtimes`) | `1.9G` | `780K` | **~1.9 GB** |
| 9 | Stray `~/node_modules` & unused `nvm` Node versions | `1.9G` + `3.9G` | `0B` + `334M` | **~5.4 GB** |
| 10 | `~/.dartServer`, `~/.expo`, `~/.pub-cache` | `2.6G` + `1.7G` + `2.6G` | `0B` + `320K` + `72M` | **~6.8 GB** |
| 11 | `~/.cargo` caches & local `.next` / Flutter `build/` | `2.8G` | `0B` | **~2.8 GB** |

---

## Step-by-Step Walkthrough

### Step 1: Audit Disk Usage First

Before deleting anything, inspect the root APFS volume, top-level folders in `$HOME`, and `~/Library` (almost always the largest directory on macOS).

```bash
# Check overall free space and APFS Data volume breakdown
df -h /
sudo du -xhd 1 /System/Volumes/Data 2>/dev/null | sort -h

# Inspect top-level home directory sizes
du -hd 1 "$HOME" 2>/dev/null | sort -h

# Inspect the largest folders inside ~/Library
du -hd 1 ~/Library 2>/dev/null | sort -h | tail -n 20
```

**Initial findings:**
- `26Gi` available out of `228Gi`
- `$HOME`: `85G` total (`~/Library` alone was `47G`)
- Top folders in `~/Library`: `pnpm` (`13G`), `Developer` (`13G`), `Caches` (`9.1G`), `Application Support` (`7.4G`)

---

### Step 2: Prune the pnpm Global Store

`pnpm` retains unreferenced package versions in its global content-addressable store even after projects upgrade or get deleted.

```bash
pnpm store prune && du -sh ~/Library/pnpm
```

**Result:** Removed 2,815 packages from the global virtual store and 2,686 store packages. `~/Library/pnpm` dropped from **`13G` to `924M`**.

---

### Step 3: Clear Xcode `DerivedData`

Inspect `~/Library/Developer`:

```bash
du -hd 2 ~/Library/Developer 2>/dev/null | sort -h | tail -n 20
```

`DerivedData` (`4.2G`) contains temporary Xcode build intermediates and indexes that regenerate automatically when needed.

```bash
rm -rf ~/Library/Developer/Xcode/DerivedData
xcrun simctl delete unavailable
```

**Result:** Freed **`4.2G`**.

---

### Step 4: Remove Unused iOS Simulator Runtimes & Old Devices

Inspect simulator device sizes and downloaded iOS runtime disk images:

```bash
du -sh ~/Library/Developer/CoreSimulator/Devices/* | sort -h
xcrun simctl runtime list
```

**Found:**
- `CoreSimulator/Devices`: `8.7G` (dominated by two devices at `5.2G` and `3.4G`)
- 3 iOS runtime disk images totaling **`27.8G`** (iOS 18.5, iOS 26.3.1, and iOS 26.4)

Delete the unused runtimes (keeping only the latest active iOS runtime) and prune orphaned devices:

```bash
# Replace UUIDs with the ones listed by `xcrun simctl runtime list`
xcrun simctl runtime delete <IOS_18_5_RUNTIME_UUID>
xcrun simctl runtime delete <IOS_26_3_1_RUNTIME_UUID>
xcrun simctl delete unavailable

# Verify remaining runtimes and device size
xcrun simctl runtime list
du -sh ~/Library/Developer/CoreSimulator/Devices
```

**Result:** Removed two unused runtime disk images (~18 GB) and dropped `CoreSimulator/Devices` from **`8.7G` to `5.2G`**.

---

### Step 5: Clear `~/Library/Caches`

Inspect the largest user caches:

```bash
du -hd 1 ~/Library/Caches 2>/dev/null | sort -h | tail -n 20
```

Delete safe, regenerable caches (no app logins, settings, or bookmarks are stored here):

```bash
rm -rf ~/Library/Caches/{pnpm,Google,BraveSoftware,t3code-updater,Homebrew,pip,node-gyp,electron,CocoaPods,typescript}
du -sh ~/Library/Caches
```

*(Note: `du` may print `Operation not permitted` for macOS SIP-protected Apple caches like `CloudKit` or `Safari`; this is expected.)*

**Result:** `~/Library/Caches` dropped from **`7.5G` to `2.0G`**.

---

### Step 6: Clean Chrome, GoogleUpdater, and Leftover App Data

Inspect `~/Library/Application Support`, then drill into `Google`:

```bash
du -hd 1 ~/Library/Application\ Support 2>/dev/null | sort -h | tail -n 20
du -hd 2 ~/Library/Application\ Support/Google 2>/dev/null | sort -h | tail -n 20
```

Remove a leftover folder from an already-uninstalled app (`Delta`, `64M`) and Google's cached `.crx` installer files (`~1.04G`), then inspect the Chrome profile:

```bash
rm -rf "$HOME/Library/Application Support/Delta" \
       "$HOME/Library/Application Support/Google/GoogleUpdater/crx_cache" \
       "$HOME/Library/Application Support/Google/Chrome/component_crx_cache"

du -hd 1 "$HOME/Library/Application Support/Google/Chrome/Default" 2>/dev/null | sort -h | tail -n 10
```

Inside `Chrome/Default`, `Service Worker` alone was **`1.7G`** of offline web-app assets. Quit Chrome cleanly and clear its Service Worker caches (cookies, logins, and bookmarks stay intact):

```bash
if pgrep -xq "Google Chrome"; then osascript -e 'quit app "Google Chrome"'; sleep 2; fi
rm -rf "$HOME/Library/Application Support/Google/Chrome/Default/Service Worker/CacheStorage" \
       "$HOME/Library/Application Support/Google/Chrome/Default/Service Worker/ScriptCache"

du -sh "$HOME/Library/Application Support/Google/Chrome/Default/Service Worker"
```

**Result:** `Service Worker` dropped from **`1.7G` to `296K`**, plus **`~1.1G`** freed from `.crx` caches and leftover app data.

---

### Step 7: Clear `~/.npm/_npx` Cache

Inspect `~/.npm`:

```bash
du -hd 1 ~/.npm 2>/dev/null | sort -h
```

`~/.npm/_npx` held **`1.0G`** of temporary packages cached from past `npx` commands:

```bash
rm -rf ~/.npm/_npx && du -sh ~/.npm
```

**Result:** `~/.npm` dropped from **`1.0G` to `3.1M`**.

---

### Step 8: Clear `~/.cache`

Inspect `~/.cache`:

```bash
du -hd 1 ~/.cache 2>/dev/null | sort -h | tail -n 15
```

**Found:** `node` (`185M`), `puppeteer` (`339M`), and `codex-runtimes` (`1.4G`, containing a primary runtime and a leftover temp installer).

```bash
rm -rf ~/.cache/node ~/.cache/puppeteer ~/.cache/codex-runtimes
du -sh ~/.cache
```

**Result:** `~/.cache` dropped from **`1.9G` to `780K`**.

---

### Step 9: Remove Stray `~/node_modules` & Unused `nvm` Node Versions

Inspect `$HOME/node_modules` and installed `nvm` versions:

```bash
node -v
du -sh ~/node_modules ~/.nvm/versions/node/* 2>/dev/null | sort -h
```

Check what was bloating `~/node_modules` (`1.9G`) and old Node `v22.17.1` (`3.3G`):

```bash
du -hd 1 ~/node_modules 2>/dev/null | sort -h | tail -n 10
du -hd 1 ~/.nvm/versions/node/v22.17.1/lib/node_modules 2>/dev/null | sort -h | tail -n 10
```

**Found:**
- `~/node_modules` was a stray `1.9G` `.pnpm-store` accidentally created in `$HOME`
- Active Node was `v24.22.0` (`244M`), making `v24.21.0` (`199M`) and `v22.17.1` (`3.3G`, which included a `2.8G` global CLI package) unused

Remove the stray folder and unused Node versions (`sudo` was needed for `v22.17.1` because global `typescript` had previously been installed with root permissions):

```bash
rm -rf ~/node_modules ~/.nvm/versions/node/v24.21.0
sudo rm -rf ~/.nvm/versions/node/v22.17.1
du -sh ~/.nvm
```

**Result:** `~/node_modules` (`1.9G`) removed and `~/.nvm` dropped from **`3.9G` to `334M`**.

---

### Step 10: Clear Dart, Expo, and Flutter Package Caches

Inspect `~/.expo`, `~/.t3`, and `~/.pub-cache`:

```bash
du -hd 1 ~/.expo ~/.t3 ~/.pub-cache 2>/dev/null | sort -h | tail -n 15
```

Clear only regenerable download/index caches (leaving installed tools untouched):

```bash
# Dart analysis server index cache (2.6G)
rm -rf ~/.dartServer

# Expo Go & iOS simulator tarballs (1.7G)
rm -rf ~/.expo/ios-simulator-app-cache ~/.expo/expo-go

# Cached Dart/Flutter packages (2.5G — re-downloaded on `pub get`)
rm -rf ~/.pub-cache/hosted ~/.pub-cache/git

du -sh ~/.expo ~/.pub-cache
```

**Result:**
- `~/.dartServer`: **`2.6G` -> `0B`**
- `~/.expo`: **`1.7G` -> `320K`**
- `~/.pub-cache`: **`2.6G` -> `72M`**

---

### Step 11: Clear Cargo Caches & Local Project Build Artifacts

Inspect `~/.cargo` and scan the workspace directory for regenerable build outputs (`.next`, `.turbo`, `build`, `.dart_tool`, `target`, `.expo`) without touching `node_modules` or `.git`:

```bash
du -hd 1 ~/.cargo 2>/dev/null | sort -h

find ~/Coding -maxdepth 4 \( -name "node_modules" -o -name ".git" \) -prune -o \
  -type d \( -name ".next" -o -name ".turbo" -o -name "build" -o -name ".dart_tool" -o -name "target" -o -name ".expo" \) \
  -prune -exec du -sh {} + 2>/dev/null | sort -h
```

**Found:**
- `~/.cargo/registry` (`522M`) and `~/.cargo/git` (`86M`) — leaving `~/.cargo/bin` untouched
- Two Next.js `.next` build caches (`1.4G` and `531M`)
- One Flutter `build/` folder (`293M`)

Clear them:

```bash
rm -rf ~/.cargo/registry ~/.cargo/git \
       ~/Coding/<project-a>/apps/web/.next \
       ~/Coding/<project-b>/.next \
       ~/Coding/<flutter-project>/build
```

**Result:** Freed **`~2.8G`**.

---

### Step 12: Final Check

Verify reclaimed disk space and inspect system-level `/Library` and `/private/var`:

```bash
df -h /
sudo du -hd 1 /Library /private/var 2>/dev/null | sort -h | tail -n 15
```

**Final `df -h /` output:**
```text
Filesystem        Size    Used   Avail Capacity iused ifree %iused  Mounted on
/dev/disk3s3s1   228Gi    15Gi    86Gi    16%    459k  904M    0%   /
```

---

## Safety Notes

- **Audit before deleting:** Always run `du` or `find ... -exec du -sh {} +` before running `rm -rf`.
- **No active tools removed:** Every deletion in this guide targets caches, old unused runtimes, or build artifacts that recreate themselves automatically when needed.
- **Browser data preserved:** Clearing `~/Library/Caches/Google`, `crx_cache`, and `Service Worker/{CacheStorage,ScriptCache}` does not delete Chrome profiles, saved passwords, cookies, or bookmarks.
