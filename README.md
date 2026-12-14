# opencode-hop

An [opencode](https://github.com/anomalyco/opencode) build that keeps a free-tier turn moving:
it fills a pool of free credentials by itself, and when even a fresh key is still refused it
swaps the outbound connection. No account juggling, no model switching, no VPN of your own.

Single binary: `opencode-hop`.

Unofficial build. Not made by, endorsed by, or affiliated with the
[OpenCode](https://github.com/anomalyco/opencode) team; see [NOTICE](NOTICE).

## New in 2.5.1

- **Rotation fixes.** Fresh keys are tried first; a key whose free allowance is spent is
  paused and skipped until the daily allowance resets, and the pause state is saved across
  restarts.
- **Free list shows only free models**, and the models menu shows `Total Accounts : N`.
- **New free service in the pool** (SpaceHost), and an unsupported integration removed.
- Existing pool, combos and config stay in place; no config change required.

## New in 2.4.6

Rebased onto upstream opencode v2.4.6. Features from 2.4.5 are unchanged; this release is about
the network underneath them.

- **Signups no longer come from your own address.** The account helper prepares free accounts
  through a pool of network connections, so a signup is not refused for a network that is
  already out of quota. Nothing to set up.
- **Combos can be edited and deleted**, not just created, and a combo no longer breaks when
  the conversation has to be compacted.
- **Upgrading keeps your accounts.** Older channel pools are folded into `tjk-pool.txt`
  automatically — unless `OPENCODE_TJK_POOL` is pinned, in which case that file stays the
  pool (see the Termux launcher below).
- Moving to another network no longer interrupts the session; updates only offer a newer
  version, never an older one.

## New in 2.4.5

- **Model combos.** `/combo` names a set of models from any providers. Pick the combo in the
  model picker and it rotates through its members turn by turn, falling back to the next when
  one fails before answering. The footer shows the combo and the member that answered.
- **Caveman and Ponytail.** `/settings` turns on a terse reply style and a smallest-diff code
  style, each with a level. Both are off by default.
- **RTK token saver.** `/settings` can shrink shell output with the RTK filters before the
  model reads it, and can tell the agent to run commands through `rtk`. Both are off by default.
- **Rotation fix.** A network-scoped refusal no longer waits out the provider's `retry-after`
  on a network it already left; it moves to a fresh network and retries within seconds, and
  provider-requested delays are capped at two minutes.
- The TokenHarbor provider now merges the existing registry entry instead of skipping itself,
  so the guard patch documented in [Known issues](#known-issues) is only needed up to 2.3.5.

## What to expect

You keep the same TUI. The account is not one you bring: the binary registers free accounts
itself and works from a pool of them. Every request to a pooled provider leaves with the next
key in that pool — a single key answers only a couple of calls before a short cooldown, so the
pool, not one key, is what keeps a turn flowing. When even a fresh key is refused because the
source network is out of budget, the binary reconnects over a different outbound address and
continues the request. Nothing else on the machine changes its connection.

- Requests to the farmed providers carry a key from the pool, taken in turn: a key that is
  refused moves to the next one instead of waiting out its ~30-second cooldown. This part is
  silent — the screen does not change.
- Network rotation is silent too: the screen does not change while it reconnects, and every
  attempt is written to `tjk-hop-warp/warp.log` instead of the chat. Only the farmed providers
  are tunneled — see the two bullets below for the ones that are not.
- OpenCode's own free models (`opencode/…-free`) belong to the Console's anonymous tier, not to
  the pool, and are never tunneled. That tier counts requests per caller, so a refusal there is
  a short rate window that no key or network can move past: the footer shows
  `Free usage limit reached — retrying`, the step retries for about two minutes, then the
  provider's own line ("Connect a provider or subscribe to OpenCode Go…") appears in the chat.
- Picking another model while a turn is running stops that turn: the footer and the request
  never disagree, and the new model applies to the next prompt. Switching while idle is just a
  selection.
- Nothing happens while the current key and network still have budget — there is no setting
  to turn this on or off.
- Per request it tries at most 6 network reconnects, each walking up to 4 fresh addresses.
  An address that refused is skipped for 30 minutes, not a day, because a network often
  recovers within minutes.
- Extra egress sources can be added with `OPENCODE_WARP_PROXIES` (HTTP proxies) and
  `OPENCODE_WARP_SOCKS` (SOCKS5, typically a local Tor). They are used only after every
  WARP reconnect failed, and a source that just failed is benched for ten minutes.
- If the pool and every address are both exhausted, the request stops with the quota message;
  the farm keeps adding keys in the background, so the next start has more to spend.

The free models it exposes are the gateway's own, listed with a `TH-` prefix. As soon as the
first account lands it selects `tokenharbor/deepseek-v4.1-flash:free` at `max` thinking for you.

If `/models` lists only `opencode/…` entries while the pool file has keys, the registry
guard described in [Known issues](#known-issues) fired (releases up to 2.3.5; 2.4.5 merges
the existing provider instead); the models are not gone, the built-in provider plugin
skipped itself.

## Before the TUI opens

The first run provisions the account this build rotates over, then gets out of the way:

- A short screen shows `Please wait... we are setting up your account.` with one bar that
  moves while a registrar registers a free account. It disappears once the account is in the
  pool.
- The registrar runs headless (Node + Playwright, no Python). The first run installs it into
  `~/.opencode-registrar/` and fetches its browser once, so nothing is asked of you; later
  runs reuse it.
- Registered accounts land in a credential pool, `~/.config/opencode/tjk-pool.txt`
  (`thk <key>` for TokenHarbor, `cf <accountId> <token>` for Cloudflare). That file is the
  only store, and the farm keeps filling it in the background even after the TUI closes.
- Once the pool holds at least one account the setup screen is skipped on every later start,
  and the TUI opens straight away.
- Raw farm output (`API-Keys-*.txt`) sits in `~/.config/opencode/tjk-hop-harvest/`; keys made
  while the TUI was closed are folded into the pool on the next start.

Set `OPENCODE_TJK_FARM=0` to skip the whole setup farm.

Farm settings:

| Variable | Default | Purpose |
|---|---|---|
| `OPENCODE_TJK_FARM` | `1` | set `0` to skip the setup farm and open the TUI immediately |
| `OPENCODE_TJK_POOL` | `~/.config/opencode/tjk-pool.txt` | where the credential pool lives; point this at `tjk-hop-pool.txt` if you keep a channel-specific pool |
| `TJK_FARM_OUT` | `~/.config/opencode/tjk-hop-harvest` | where farm output and per-provider pid files live |
| `TJK_FARM_GOAL` | `1000` | how many accounts the farm aims for |
| `TJK_FARM_PROVIDERS` | every provider | farm one backend only, e.g. `tokenharbor` |
| `TH_HOME` | `~/.opencode-registrar` | where the registrar installs itself |
| `TJK_FARM_LAUNCHER` | `$TH_HOME/run.sh` | use a registrar launcher already on the machine |
| `TJK_FARM_SCRIPT` | `$TH_HOME/run_headless.js` | run an extracted script directly, instead of the launcher |

## Install

Two ways: run the installer script, or do the five steps by hand. The script is the
recommended path because it also handles the 9router marker and a running service.

### Automatic install (recommended)

macOS and Linux:

```bash
curl -fsSL https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh
```

If `curl` is not installed, use `wget`:

```bash
wget -qO- https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
$p = "$env:TEMP\opencode-hop-install.cmd"
Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.cmd" -OutFile $p
Unblock-File $p
& $p
```

The installer:

- picks the asset for this machine (macOS and Linux on arm64 or x64, Windows on x64 or
  ARM64), and refuses a mismatched or musl build with a specific message;
- downloads the asset and `SHA256SUMS`, verifies the checksum, and checks the binary
  header before installing;
- installs to `~/.local/bin/opencode-hop` or `%USERPROFILE%\bin\opencode-hop.exe`;
- adds that folder to your `PATH` when needed;
- stops a running service before replacing the binary, then starts it again;
- creates `~/.config/opencode/opencode.json` (two bytes, `{}`) when no stock `opencode`
  is visible, so 9router can find this install; an existing file is never touched;
- prints the installed version.

Options:

```bash
# pin a release
curl -fsSL https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh -s -- --tag v2.5.1

# report what would happen, without changing anything
curl -fsSL https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh -s -- --check

# print the plan, without changing anything
curl -fsSL https://github.com/TkgJamuKeliling/opencode-hop/releases/latest/download/install.sh | sh -s -- --dry-run
```

Windows:

```powershell
& $p --tag v2.5.1
& $p --check
& $p --dry-run
```

The installer needs `curl` or `wget` on macOS and Linux, and PowerShell 5.1 on Windows.
It never installs stock `opencode`.

### Manual install

Five steps: download the right file, verify it, install it, put it on your `PATH`, and run it.

#### Step 1 — Download

Open the [latest release](https://github.com/TkgJamuKeliling/opencode-hop/releases/latest)
and download the file that matches your machine, plus `SHA256SUMS`.

| Asset | Machine | Check yours with |
|---|---|---|
| `opencode-hop-darwin-arm64` | macOS, Apple Silicon (M1/M2/M3/M4) | `uname -sm` → `Darwin arm64` |
| `opencode-hop-darwin-x64` | macOS, Intel | `uname -sm` → `Darwin x86_64` |
| `opencode-hop-linux-x64` | Linux, x86_64 | `uname -sm` → `Linux x86_64` |
| `opencode-hop-linux-arm64` | Linux, ARM64 | `uname -sm` → `Linux aarch64` |
| `opencode-hop-windows-x64.exe` | Windows, x86_64 | `$env:PROCESSOR_ARCHITECTURE` → `AMD64` |
| `opencode-hop-windows-arm64.exe` | Windows, ARM64 | `$env:PROCESSOR_ARCHITECTURE` → `ARM64` |

Still unsure on macOS? `uname -m` prints `arm64` on Apple Silicon and `x86_64` on Intel.

#### Step 2 — Verify the download

Put `SHA256SUMS` next to the file you downloaded, then run the check from that folder:

```bash
cd ~/Downloads
shasum -a 256 -c SHA256SUMS --ignore-missing      # Linux: sha256sum -c SHA256SUMS
```

Expected output is one line, `opencode-hop-darwin-arm64: OK`. Anything else means the
download is incomplete — get it again. `--ignore-missing` only skips the other platforms'
entries, it does not skip yours.

#### Step 3 — Install the file

Pick your platform. The same commands work for every asset name; only the file name
changes.

macOS and Linux:

```bash
mkdir -p ~/.local/bin
mv ~/Downloads/opencode-hop-darwin-arm64 ~/.local/bin/opencode-hop
chmod +x ~/.local/bin/opencode-hop
```

macOS only: the first run may be blocked by Gatekeeper, because this binary is not signed
with a paid Apple certificate. Clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine ~/.local/bin/opencode-hop
```

Prefer the mouse? Try to open it once, then go to **System Settings → Privacy &
Security**, scroll down, and click **Open Anyway** next to the blocked-item notice. The
same applies to any file you downloaded again later: the flag travels with the file.

Windows (PowerShell, current user only, no administrator rights):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\bin" | Out-Null
Move-Item "$env:USERPROFILE\Downloads\opencode-hop-windows-x64.exe" `
          "$env:USERPROFILE\bin\opencode-hop.exe"
Unblock-File "$env:USERPROFILE\bin\opencode-hop.exe"
```

#### Step 4 — Make it callable from anywhere

Add the folder to `PATH` once, in your shell config. No `sudo`, and it survives reboots:

```bash
# zsh (default on macOS)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# bash on Linux
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# fish (either OS)
fish_add_path ~/.local/bin
```

For every user on the machine, link it where the system already looks instead:

```bash
sudo mkdir -p /usr/local/bin
sudo ln -sf "$HOME/.local/bin/opencode-hop" /usr/local/bin/opencode-hop
```

A symlink keeps working after an upgrade, because it points at the path, not at the old file.

Windows:

```powershell
setx PATH "$env:USERPROFILE\bin;$env:Path"     # future sessions
$env:Path = "$env:USERPROFILE\bin;$env:Path"   # this session
```

#### Step 5 — Check it works

```bash
which opencode-hop        # -> /home/<you>/.local/bin/opencode-hop
opencode-hop --version    # -> opencode v2.5.1
cd / && opencode-hop run "say ok"
```

`which` printing a path inside your home folder is the proof it is global for your shell.
Command not found means the shell config from step 4 has not been reloaded, or the wrong
file was added there.

Windows:

```powershell
where.exe opencode-hop
opencode-hop --version
```

Notes for Windows:

- The ARM64 build uses the x64 companion binary, since that is the only build published
  upstream. Windows emulates it transparently.
- There is no `chmod` step on Windows.
- A running `.exe` cannot be overwritten, so stop the service before replacing the binary:
  `opencode-hop service stop`, replace the file, then `opencode-hop service start`.

#### Native Termux (Android)

The published Linux asset is a glibc Bun build, while Termux is bionic. It runs natively —
no proot, no chroot — once the ELF is pointed at Termux's glibc and `LD_PRELOAD` is cleared
for the process, because termux-exec preloads a shim that makes the glibc loader look for a
plain `libc.so`:

```bash
pkg install glibc patchelf
unset LD_PRELOAD
patchelf --set-interpreter "$PREFIX/glibc/lib/ld-linux-aarch64.so.1" \
         --set-rpath "$PREFIX/glibc/lib" \
         ~/.local/libexec/opencode-hop
```

Keep the real binary under `~/.local/libexec/` and put this launcher at
`~/.local/bin/opencode-hop`, so the byte patches under [Known issues](#known-issues) can be
re-applied on upgrade without changing your `PATH` entry:

```bash
#!/data/data/com.termux/files/usr/bin/bash
unset LD_PRELOAD
# keep the pool this install/farm uses (2.4.6 otherwise reads tjk-pool.txt
# and would fold tjk-hop-pool.txt into it and delete the source)
export OPENCODE_TJK_POOL="$HOME/.config/opencode/tjk-hop-pool.txt"
exec "$HOME/.local/libexec/opencode-hop" "$@"
```

Two patches have been needed on this platform, both described under
[Known issues](#known-issues): the client-channel rewrite (free-tier buckets, all versions)
and the TokenHarbor provider guard (farm models in `/models`, releases up to 2.3.5 only —
2.4.5 merges the existing provider and needs no patch). Both byte patches must preserve the
file size.

Android hides `/proc/net` from apps and ships no `ip`, so transport checks have to use
`curl -w '%{local_ip}'` plus `ifconfig`; toggling a radio needs root
(`su -c 'svc wifi disable'`). Private DNS must be off or the registrar cannot resolve
anything.

#### If something goes wrong

| What you see | Why | Fix |
|---|---|---|
| "cannot be opened because Apple cannot check it for malicious software" | macOS quarantine on a downloaded, unsigned file | step 3: `xattr -dr com.apple.quarantine <file>`, or **Open Anyway** in Privacy & Security |
| `killed: 9`, or `rc=137` with no output | binary replaced while a process was still using it, or the wrong architecture | `rm` the file first, then copy; check `uname -m` against step 1 |
| `command not found: opencode-hop` | folder not on `PATH`, or shell not reloaded | step 4, then open a new terminal |
| checksum mismatch | incomplete download | download the file again |
| `Free usage limit reached — retrying` in the footer | the model belongs to OpenCode's own free tier, not to a pooled provider; it counts requests per caller and a key pool does not help there | let the retry through, or switch to a pooled model |
| `/models` shows only `opencode/…` even though the pool has keys | models.dev registered a `tokenharbor` stub before the built-in provider plugin ran, so its guard skipped the pool models | apply the provider-guard patch in [Known issues](#known-issues) (2.3.5 and older), then `opencode-hop service restart` |
| `Failed to update CLI config` when changing `/settings` | `~/.config/opencode/cli.json` is not one JSON document (for example two objects concatenated); 2.4.5 validates it on every write | `python3 -m json.tool ~/.config/opencode/cli.json` to confirm, then merge the objects into a single object |
| `error: Script not found "service"` (or any subcommand) after patching the binary | the edit changed the file size; Bun's standalone trailer holds offsets into the embedded script | reinstall the release asset and re-apply byte-length-preserving patches |
| rotation logs `hop failed` / `Unable to update bind: permission denied` | wireproxy v1.1.3 cannot bind on an unprivileged Android process, or the network drops the chosen port | point `OPENCODE_WARP_PROXY` at a patched helper and keep `OPENCODE_WARP_HOME` stable; try another endpoint port |
| a leftover helper process from a crashed reconnect | nothing frees it while the service holds it | `opencode-hop service restart` |

From here the examples just say `opencode-hop`.

#### Keeping it global after an upgrade

The automatic installer is also the upgrade path: run the same command again. It stops the
service, replaces the binary, and starts it again. The manual steps below do the same by
hand.

Replace the target file in place, so every shell and any symlink keeps resolving to it.

macOS / Linux:

```bash
rm -f ~/.local/bin/opencode-hop
cp <new-binary> ~/.local/bin/opencode-hop
chmod +x ~/.local/bin/opencode-hop
opencode-hop service restart
```

Windows:

```powershell
opencode-hop service stop
Remove-Item "$env:USERPROFILE\bin\opencode-hop.exe"
Copy-Item .\opencode-hop.exe "$env:USERPROFILE\bin\opencode-hop.exe"
opencode-hop service start
```

Remove first on macOS and Linux too: `cp -f` over a file a live process is using makes
macOS kill the new binary with `rc=137`, and every command then exits without printing
anything.

## Usage

Start the TUI:

```bash
opencode-hop
```

One-shot, no TUI:

```bash
opencode-hop run "explain what this repository does"
opencode-hop run --model opencode/deepseek-v4.1-flash-free "say ok"
```

Background service (the TUI uses it; without it the TUI starts one itself):

```bash
opencode-hop service status
opencode-hop service start
opencode-hop service stop
opencode-hop service restart
```

After replacing the binary with a newer build, run `service restart` once — the running
process keeps the code it already loaded in memory.

## Running next to a stock install

This build keeps its own slots, so it can run alongside an installed
[opencode](https://github.com/anomalyco/opencode):

| | owned by this binary |
|---|---|
| service registration | `~/.local/state/opencode/service-hop.json` |
| port | `127.0.0.1:20672` |
| session database | `~/.local/share/opencode/opencode-hop.db` |
| credential pool | `~/.config/opencode/tjk-hop-pool.txt` |
| account farm output | `~/.config/opencode/tjk-hop-harvest/` |
| WARP logs and device | `~/.local/share/opencode/tjk-hop-warp/` |
| config, plugins, models | `~/.config/opencode` (shared) |

Session history stays separate; config and API keys are the same for both.

## 9router

[9router](https://github.com/decolua/9router) serves an OpenAI-compatible endpoint and writes the
opencode provider block into `~/.config/opencode/opencode.json`. Both builds read that file, so
there is nothing to connect twice:

| your machine | what to do |
|---|---|
| a stock opencode is already connected to 9router | nothing — this build sees the `9router/*` models on its next start |
| no opencode installed at all | the automatic installer does step 1 for you; manual steps below |

9router looks for the `opencode` name on the PATH of its own process, and falls back to the
existence of `~/.config/opencode/opencode.json`. With only this build installed neither is true,
so the CLI Tools page reports **not installed** even though the connection itself is fine. Give it
the config file:

1. If `~/.config/opencode/opencode.json` does not exist, create it with the two bytes `{}`.
2. Refresh the 9router dashboard, then CLI Tools → OpenCode. The status becomes **Not Configured**.
3. Pick the models and press Apply. The status becomes **Connected**, and the provider block is
   written into the file from step 1.
4. Restart this build. The models are listed as `9router/<model>`.

Notes:

- The automatic installer creates this marker when it cannot find a stock `opencode`. If the
  file already exists, it leaves it alone.
- Step 1 is a marker only: at that point 9router checks that the file exists and does not read it.
  The real content arrives with Apply.
- Use real model IDs. The `provider/model-id` in 9router's manual snippet is a placeholder, and a
  `model` pointing at it does not resolve.
- Apply also sets the top-level `model` and `agent.explorer` to the 9router model. Back the file up
  first if it already holds a config you want to keep.
- `options.baseURL` is whatever the dashboard reports. On the same machine
  `http://127.0.0.1:20128/v1` answers faster than the tunnel URL and survives a tunnel restart.
- Installing stock opencode later changes nothing: it reads the same file, and 9router's check then
  resolves to the stock binary. The two keep their own service, port and session database.
- Prefer a real binary over the empty file? Put an `opencode` symlink where 9router looks, for
  example `/usr/local/bin/opencode` → this binary, and skip step 1. Both names then run the same
  program.

## Known issues

### Free models answer 429 with channel `hop`

The `hop` channel keeps its own free-tier buckets, and on some networks they are already
spent on every reachable WARP address. The automatic installer rewrites the client channel
to `latest` while installing; a manual copy does not. The template literal is
length-sensitive for the same Bun-trailer reason as the guard below:

```bash
python3 - "$HOME/.local/libexec/opencode-hop" <<'PY'
import sys
path = sys.argv[1]
data = bytearray(open(path, "rb").read())
old = b"`opencode/${e.channel}/${e.version}/${e.name}`}"
idx = data.find(old)
if idx < 0:
    sys.exit("channel template not found; already patched or renamed")
core = b"`opencode/latest/${e.version}/${e.name}`"
size = len(data)
data[idx:idx + len(old)] = core + b" " * (len(old) - len(core) - 1) + b"}"
assert len(data) == size
open(path, "wb").write(data)
PY
```

### `/models` shows only `opencode/*` although the pool has keys

Affects releases up to 2.3.5; 2.4.5 removes the guard and merges the existing provider
(`c.get(pN)` / `c.update(pN, …)` / `c.models.set(pN, …)`), so nothing below is needed there.

The built-in `opencode.provider.tokenharbor` plugin starts with a guard that means "leave a
provider someone else already registered alone":

```js
if (g.get(Vl)) return;   // Vl = "tokenharbor"
```

models.dev now publishes a `tokenharbor` integration, and `opencode.models.dev` runs first,
so that automatic stub always exists. The guard fires, the pooled models are never attached,
the provider stays `activation: "auto"` without a connection, and the available list only
contains `opencode/…`.

The registry's `add()` is an upsert, so the guard is the only blocker. Because Bun's
standalone trailer stores offsets into the embedded script, the replacement must have the
same byte length:

```bash
python3 - "$HOME/.local/libexec/opencode-hop" <<'PY'
import os, stat, sys
path = sys.argv[1]
old = b"if(g.get(Vl))return;"
new = b"if(!1)       return;"            # same length, always false
data = bytearray(open(path, "rb").read())
if data.count(old) != 1:
    sys.exit("guard not found or already patched")
size, idx = len(data), data.find(old)
data[idx:idx + len(old)] = new
assert len(data) == size
tmp = path + ".new"
open(tmp, "wb").write(data)
os.chmod(tmp, stat.S_IMODE(os.stat(path).st_mode))
os.replace(tmp, path)
PY
opencode-hop service restart
opencode-hop models | grep tokenharbor
```

Expected four entries: `deepseek-v4.1-flash:free`, `deepseek-v4-flash:free`,
`mimo-v2.6-flash:free`, `mimo-v2.5:free`, shown as `TH-…` in the TUI. The patched guard
also overrides a hand-written `tokenharbor` provider block on every start — pool settings
and rotating keys win.

### `error: Script not found "<subcommand>"` after editing the binary

Any edit that changes the file size breaks the standalone trailer. Restore the release
binary and re-apply patches with equal-length replacements; do not add or remove bytes.

### Rotation connects but no request data arrives

On some Android/CGNAT networks the WireGuard handshake succeeds while SOCKS5 data never
returns. The log shows `rotated`/`hunt` lines followed by timeouts. Upstream also fetches
wireproxy v1.1.3, which on an unprivileged Android process dies with
`Unable to update bind: permission denied`. Reuse a directory with a patched helper and a
port the network accepts, and point `OPENCODE_WARP_PROXY` at it:

```bash
export OPENCODE_WARP_HOME="$HOME/.local/share/opencode/tjk-warp"
# :500 is dropped, :2408 is intermittent, :3138 usually works on this network
```

Pooled keys still work while the direct address has budget; rotation only matters after
that budget is exhausted.

### Android private DNS breaks the registrar

A DoT hostname in Private DNS (strict mode) makes every lookup fail, including the
registrar's. Turn it off before farming:

```bash
su -c 'settings put global private_dns_mode off'
```

### Farm limits observed in the field

- TokenHarbor allows roughly four sign-ups per source network per hour; beyond that the
  registrar returns `Too many sign-ups from this network. Please try again in an hour.`
  Stop the helper on that line instead of retrying.
- TokenHarbor rejects inboxkitten and Guerrilla Mail addresses. VoltMail works, including
  custom domains, but allows one address per IP every four minutes.
- Playwright refuses an Android host. A small preload that reports `linux` (loaded through
  `NODE_OPTIONS=--require=…`) is enough to drive headless Chromium installed from the
  Termux X11 repo (`pkg install x11-repo chromium`).
- When the registrar's own WARP cannot carry data (see above), keep the farm on direct
  egress; tunnelling it only adds a failure mode.

## Logs and settings

Every rotation trace lives in `~/.local/share/opencode/tjk-hop-warp/`:

```
warp.log          rotated / hop failed / cooldown entries
warp-device.json  saved device
warp-burned.json  refused addresses (each expires 30 minutes after its first refusal)
wireproxy         companion binary, fetched on the first rotation
```

Watch it live:

```bash
tail -f ~/.local/share/opencode/tjk-hop-warp/warp.log
```

Environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `OPENCODE_WARP_HOME` | `~/.local/share/opencode/tjk-hop-warp` | where logs, device and companion binary live |
| `OPENCODE_WARP_HOSTS` | `tokenharbor.ai,bazaarlink.ai` | hosts routed through the tunnel, comma separated. OpenCode's own free tier is not one of them: its refusal is a rate window a hop cannot move past |
| `OPENCODE_WARP_PROXY` | `$OPENCODE_WARP_HOME/wireproxy` | reuse a companion binary already on the machine |
| `OPENCODE_WARP_PROXIES` | none | HTTP proxies tried after every WARP reconnect fails, comma separated |
| `OPENCODE_WARP_SOCKS` | none | SOCKS5 endpoints (`host:port`) for the same role; a local Tor works directly |
| `OPENCODE_WARP_PREPARE` | `1` | set `0` to stop the background pre-registration done at start when the pool is not empty |

The first rotation needs internet access once to fetch the companion binary; it is cached
after that. If downloads are blocked on your machine, put one in place yourself and point
`OPENCODE_WARP_PROXY` at it.

## License

MIT, inherited from the [upstream project](https://github.com/anomalyco/opencode).
`LICENSE` must travel with any binary taken from here, and `NOTICE` lists third-party
components and the non-affiliation statement. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Folder contents

```
README.md    this file
LICENSE      MIT license of the upstream project plus this distribution
NOTICE       non-affiliation and third-party notices
install.sh   automatic installer for macOS and Linux
install.cmd  Windows entry point
install.ps1  Windows installer used by install.cmd
.gitignore   ignores everything else; releases carry the binaries
```

The binary is not stored in this repository. GitHub rejects files over 100 MB and this one
is close to 200 MB, so each build is attached to a release instead. The automatic installer
fetches the asset for you; the manual section starts at the Releases page.
