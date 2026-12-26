# Amisoria Setup Guide — Mac mini host + iPhone

This guide uses an **always-on Mac mini (Apple Silicon)** as Iris's brain (the OpenClaw gateway) and an
**iPhone** as her face and voice. Budget about 30 minutes. No public IP, no port-forwarding, no web server:
the iPhone reaches your Mac mini over a private, encrypted **Tailscale** network.

> In one line: `iPhone (Amisoria app) ──Tailscale HTTPS──▶ Mac mini (OpenClaw + Amisoria bridge) ──▶ AI providers`
>
> Your conversations travel only between your phone and your Mac mini. Amisoria runs no servers of its own.

---

## 0. Checklist

| Item | Notes |
|---|---|
| Mac mini | macOS 14+, Apple Silicon (M1+); 16 GB RAM+ recommended if you want a local model |
| iPhone | iOS 17+ |
| Tailscale account | Free plan is enough (https://tailscale.com) |
| At least one AI provider API key | OpenAI / Anthropic / Google AI Studio / OpenRouter — you can add more later inside the app |
| Time | ~30 minutes |

---

## 1. Install OpenClaw on the Mac mini

1. Install Node.js (nvm recommended):
   ```bash
   xcode-select --install   # fresh Mac only: click "Install" in the dialog and wait until it finishes (git is needed below)
   touch ~/.zshrc           # fresh Mac only: nvm needs a shell profile to hook into, and a new Mac has none
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
   source ~/.zshrc
   nvm install 26
   nvm alias default 26
   ```
   OpenClaw 2026.10.6 and later require Node 24.22.1+ or 26.12.1+ (2026.9.3–10.5: 24.16+ / 26.1+); Node 26 is what OpenClaw recommends, so `nvm install 26` above is deliberate. If you later upgrade Node, reinstall OpenClaw under it, run `openclaw gateway install --force --runtime-path "$(which node)"` (without `--runtime-path`, 2026.11.35 keeps the old Node executable in the service), and re-run `setup-host.sh` so the bridge points at the new Node too.
2. Install OpenClaw and run its onboarding (picks a model, creates the gateway token):
   ```bash
   npm install -g openclaw@2026.11.35
   openclaw onboard
   ```
   `2026.11.35` is the newest release Amisoria has been verified against (with Amisoria 1.7.2, which still shows an orange "not verified" dot for it; the green dot comes with the next app release). npm may warn that some packages have install scripts it did not run; the gateway works without them. A plain `npm install -g openclaw` installs the newest release, which may not have been tested yet — see [Compatibility](compatibility.md) first.
3. Install the gateway as a login service so it survives reboots:
   ```bash
   openclaw gateway install
   ```
4. Sanity check:
   ```bash
   openclaw models status
   ```

> **Where do API keys go?** `openclaw models auth paste-api-key --provider openai` (or anthropic / google / openrouter).
> You can also change them later from the iPhone app (Settings → Keys) — no terminal needed.

---

## 2. Install Tailscale and enable HTTPS

1. Install **Tailscale.app** on the Mac mini (https://tailscale.com/download/mac) and sign in.
2. Install the **Tailscale** app on the iPhone (App Store), sign in with the **same account**, switch it on.
3. In the Tailscale admin console, open **https://login.tailscale.com/admin/dns** → **HTTPS Certificates** → **Enable HTTPS** (one-time, free).
   This lets the Mac mini serve `https://<machine>.<tailnet>.ts.net`.

---

## 3. Run the Amisoria host setup script

One script applies every setting we learned the hard way (safe to re-run):

```bash
git clone https://github.com/amisoria/amisoria.git
cd amisoria/host
bash setup-host.sh
```

It will:
- bind OpenClaw to loopback and publish it through Tailscale Serve; add your MagicDNS name to the allowed origins (without this you get `origin not allowed`);
- enable the openai / anthropic / google / openrouter / ollama / microsoft plugins;
- install the **Amisoria bridge** (voice audio, key updates, balance) as a launchd service;
- configure Tailscale Serve for gateway + bridge over HTTPS;
- **print the Host / Port / Token to type into the iPhone.**

---

## 4. Set up the Amisoria app on the iPhone

1. Install **Amisoria** from the App Store and go through the first-run guide (try **Demo mode** first if you like).
2. Tap ⚙️ → **Gateway**:
   - Host: the MagicDNS name the script printed (e.g. `mac-mini.tail1234.ts.net`)
   - Port: `443`
   - Use TLS: **on**
   - Keys → Gateway Token: the token the script printed
3. Back in chat, tap **Connect**. The first time, the app shows "Waiting for host approval…" (purple dot) and one 🔐 line with the exact command to run, including the request ID. Settings → Gateway also shows the command with a copy button (Universal Clipboard carries it to the Mac). On Amisoria 1.5.1 and earlier this looked like repeated connection errors instead — that is the same pairing step.
4. On the Mac mini, approve this phone (**once**):
   ```bash
   openclaw devices list              # shows the pending request id
   openclaw devices approve <request-id>
   ```
   > The pending list is cleared whenever the gateway restarts — approve promptly. If it did restart, the app prints a new 🔐 line with the new ID.
5. Within about 5 seconds the app connects by itself → "✅ The host approved this phone." and the green "Connected" (on 1.5.1 and earlier, tap **Connect** again). Say hi to Iris.

---

## 5. Optional: local offline model (Ollama)

On the Mac mini:

```bash
curl -fsSL https://ollama.com/install.sh | sh        # or download the app from ollama.com
ollama pull qwen3:14b                                 # ~9 GB; the sweet spot for an 18 GB machine
echo ollama-local | openclaw models auth paste-api-key --provider ollama
```

Then add the model to OpenClaw's roster (`~/.openclaw/openclaw.json` → `agents.defaults.models` → `"ollama/qwen3:14b": {"alias": "Local Qwen"}`) and restart the gateway.
"Local Qwen" appears in the app's model picker.

> **Honest limitation:** current OpenClaw does **not** inject the persona (system prompt) for Ollama models, so a local model
> won't call itself Iris and can't use tools (e.g. weather). Known upstream issue
> ([#74579](https://github.com/openclaw/openclaw/issues/74579)). Treat local models as an offline fallback; use cloud models day to day.

---

## 6. Verify & troubleshoot

| Symptom | Cause / fix |
|---|---|
| `origin not allowed` | `gateway.controlUi.allowedOrigins` lacks `https://<MagicDNS>`. Re-run `setup-host.sh` or add it and restart the gateway. |
| `control ui requires device identity` | Old app build or a non-TLS connection. Use port 443 with TLS on. |
| "Waiting for host approval…" never ends (or, before 1.6, `pairing required` keeps appearing) | Not approved yet, or the gateway restarted before approval. `openclaw devices list` → approve the id shown in the app's latest 🔐 line. |
| A reply in English like `💾 Learned: created …  Say "undo" to revert` | OpenClaw's Skill Workshop (2026.10.9 and later) reviewing the conversation in the background and writing a "learned skill". Amisoria 1.6 shows it as a grey status line instead of reading it aloud. To turn the feature off on the host: `openclaw config set plugins.entries.skill-workshop.config.autonomous.mode off` on 2026.11.35, `openclaw config set skills.workshop.autonomous.mode off` on 2026.10.9 (no restart needed on 10.9). |
| Connected but **no voice**, every reply female | Server voice unreachable → app fell back to iPhone's built-in voice. Check the bridge: `curl -s -o /dev/null -w "%{http_code}" https://<MagicDNS>/bridge/tts?path=x` should print `404` (alive); `000` means it's down → `launchctl kickstart -k gui/$(id -u)/com.amisoria.bridge`. If it prints `200`, the gateway is answering instead of the bridge (a web page, not audio): `gateway.tailscale.mode` is `"serve"` — see [compatibility → Managed Tailscale Serve](compatibility.md#managed-tailscale-serve-blocks-bridge). |
| No voice, gateway log says `speech provider microsoft is not registered` or `Invalid provider` | `plugins.entries.microsoft.enabled` is off. Set it to `true` and fully restart the gateway (the script does this). |
| Model returns `402` / `429` | 402 = OpenRouter has no credits; 429 = free quota exhausted or the key lacks that model (Google's free tier has Flash only, no Pro). |
| Local model: `Auto-compaction could not recover` | On OpenClaw ≤ 2026.9.1 `agents.defaults.compaction.reserveTokensFloor` was too large for 33k-context models; the script sets 6000 there. 2026.9.6 retired the key (built-in defaults apply) and the script leaves it out. You can also tap ✏️ New conversation in the app. |
| Replies show "Audio reply" | Server-side auto-TTS is on. The script sets `tts.auto` to off. |
| App can't connect after a Mac mini reboot | Gateway and bridge are launchd services and come back on their own; Tailscale Serve config persists. If not, re-run `setup-host.sh`. |

Done — next, read the [User Guide](user-guide.md).

## Manual or existing install (Linux, or a Mac you don't want the script to touch)

`setup-host.sh` is macOS-only (launchd, `sed -i ''`), but nothing in Amisoria needs a Mac. One user runs it on an Ubuntu-family host with OpenClaw 2026.10.4 ([issue #1](https://github.com/amisoria/amisoria/issues/1)). This is the complete list of what the script does, so you can do it by hand:

**1. `~/.openclaw/openclaw.json`**

| Key | Value | Why |
|---|---|---|
| `gateway.bind` | loopback | Tailscale Serve proxies from localhost |
| `gateway.tailscale.mode` | `"off"` | the app needs the hand-managed Serve route with `/bridge`; see [compatibility](compatibility.md#managed-tailscale-serve-blocks-bridge). Needs a full gateway restart, which OpenClaw may defer until running turns finish. |
| `gateway.trustedProxies` | `["127.0.0.1", "::1"]` | otherwise connections are rejected with `proxy_attribution_required` |
| `gateway.controlUi.allowedOrigins` | add `https://<your-MagicDNS>` | otherwise `origin not allowed` |
| `plugins.entries.<provider>.enabled` | `true` for `microsoft` and each model provider you use | **`microsoft` is the server voice**; without it the app's provider switch is rejected and you only hear the device voice |

**2. `~/.openclaw/settings/tts.json`**: `tts.auto = "off"` (the app drives speech itself; otherwise replies show as "Audio reply"), `tts.provider = "microsoft"`.

**3. Persona rules**: append `host/workspace/AMISORIA-RULES.md` to `~/.openclaw/workspace/AGENTS.md` (the script does this once, guarded by the `AMISORIA-RULES:BEGIN` marker). Without it the agent does not know it has a face and a voice; see [persona-prompt.md](persona-prompt.md).

**4. The bridge** (`host/amisoria-bridge.py`): copy it to `~/.amisoria/`, run it as a service — `host/amisoria-bridge.service` is a `systemd --user` unit for Linux. Settings are environment variables: `AMISORIA_BRIDGE_PORT` (18790), `AMISORIA_BRIDGE_BIND` (127.0.0.1), `AMISORIA_OPENCLAW_BIN` (defaults to `which openclaw`), `AMISORIA_BRIDGE_PRUNE_HOURS` (24; the bridge deletes served clips older than this because OpenClaw never cleans `~/.openclaw/media/tool-speech-synthesis/`). The admin endpoints (`/model-auth`, `/balance`) need the gateway token in `~/.bridge-secret` (mode 600); without the file they answer 401, which only disables the in-app key editor and balance display.

**5. Tailscale Serve**, after the gateway restarted with `mode: "off"`:
```bash
tailscale serve --bg --https=443 http://127.0.0.1:18789
tailscale serve --bg --https=443 --set-path=/bridge http://127.0.0.1:18790
```

**6. Microsoft 403**: if the OpenClaw version is ≤ 2026.10.9, upgrade to 2026.11.35 or swap `node-edge-tts` to 1.2.11 ([compatibility](compatibility.md#microsoft-voice-returns-403-since-2026-10-12)).

**7. On the phone**: host = your MagicDNS name, port 443, TLS on, token = `gateway.auth.token`. Approve the device once with `openclaw devices approve <id>`.

## Keep the host awake (required)

Once the Mac enters **system sleep**, Tailscale and the gateway stop responding — messages from the iPhone hang until the host wakes. Tailscale traffic does not wake a sleeping Mac, so the host must never sleep (the display may turn off; only system sleep breaks the connection).

**Mac mini (recommended — persisted in power settings, survives reboots)**:
```bash
sudo pmset -c sleep 0 disksleep 0
```
or System Settings → Energy → enable **"Prevent automatic sleeping when the display is off"**. Leave display sleep alone; a headless mini is fine.

**If a MacBook is standing in as the host**: apply the same setting and **keep the lid open** (closing it forces sleep regardless of settings). For a quick test `caffeinate -is` works (`-d`/`-u` are unnecessary — the display may sleep) but it dies with the terminal window.

Verify: `pmset -g | grep -E " sleep|disksleep"` should show `sleep 0`.

## Upgrading OpenClaw — things to check

Check [Compatibility](compatibility.md) for the newest verified version before upgrading. After `npm i -g openclaw@<version>`, verify the following (we hit every one of these going 2026.7 → 2026.9.1):

1. **Gateway won't start, exit code 78 (EX_CONFIG)**: since 2026.9.1 OpenClaw verifies ownership of the Tailscale port-443 route and refuses to start when it finds our hand-managed `tailscale serve` config (root + `/bridge`). Fix: set `gateway.tailscale.mode` to `"off"` in `openclaw.json` (`setup-host.sh` now does this). Do **not** follow the error's advice to remove the root handler — that would tear down the route the app needs.
2. **Do not hand-add retired keys.** 2026.9.6 retired the numeric tuning keys (`agents.defaults.compaction.reserveTokensFloor`, `gateway.controlUi.allowInsecureAuth`) and *rejects* them: the config is reported invalid, every `openclaw` CLI command refuses to run (the app's "apply API key" then fails with ⚠️) and the Gateway will not start after its next restart. `openclaw config validate` names the offending key; `openclaw doctor --fix` or re-running `setup-host.sh` (which now prunes rejected keys) repairs it. On ≤ 2026.9.1 the same key was needed (`6000`) to keep 33k-context local models usable.
3. **Check `plugins.entries`** still lists `microsoft` (server voice) and your model providers.
4. The real error goes to `~/Library/Logs/openclaw/gateway.log` (stderr is /dev/null by default); to see it: `launchctl bootout gui/$(id -u)/ai.openclaw.gateway`, then run `openclaw gateway` in the foreground for a few seconds.
5. The Amisoria app needs **1.1 or later** to connect to OpenClaw 2026.9.1 (it now requires `client.buildId`).
6. **App connections rejected with 403 `proxy_attribution_required`**: the new version requires declaring trusted proxies. Set `gateway.trustedProxies` to `["127.0.0.1", "::1"]` (Tailscale Serve forwards from loopback; `setup-host.sh` now does this).
7. **Server voice silently falls back to the device voice, lips stop moving**: since 2026.9.1 TTS files are written to `~/.openclaw/media/tool-speech-synthesis/`; an older bridge only allows `/private/tmp/openclaw/` and answers 403. Update the bridge (re-run `setup-host.sh`).
8. **2026.9.3 and later need a newer Node**: Node 24.16+ (on 24.x) or Node 26.1+ (26 recommended). Upgrade Node **before** OpenClaw — older Node builds truncate SQLite text and can corrupt session history. Check with `node -v`.
9. **2026.9.5 defers legacy repairs**: older pairing records and conversation data are no longer migrated on ordinary startup. If the Gateway reports pending repairs after the upgrade, stop it and run `openclaw doctor --fix` once.
10. **Check what the app sees**: Amisoria 1.3+ shows the connected Gateway version in Settings with a green / orange / red dot. Which versions we have actually run end-to-end, and what each release changed for us, is in [compatibility.md](compatibility.md).
