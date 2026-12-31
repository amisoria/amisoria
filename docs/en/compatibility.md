# OpenClaw compatibility

OpenClaw ships several releases a month. Amisoria does **not** chase every one of them. Instead:

- **The app depends on a small, stable surface** of the gateway (listed below), not on a version number. A release that leaves that surface alone keeps working.
- **We run one version end-to-end at a time** — voice, lip-sync, model switching, API-key writes, device pairing — and mark it *verified*. New releases wait about a week after they ship (so the community finds the regressions first), then get tested.
- **The app tells you where you stand.** From Amisoria 1.3, Settings → 連線網址 shows the connected gateway's version with a dot: green = verified, orange = untested but everything the app needs is present, red = something the app calls is missing (with the reason). Older app versions simply try to connect.

## What Amisoria actually uses

| Surface | Detail |
|---|---|
| WebSocket protocol | `4` (checked in the `connect` handshake) |
| Connect params | control-ui style client, `client.buildId` present (required since 2026.9.1), Ed25519 device identity v2, gateway token |
| RPC methods | `chat.startup`, `chat.send`, `sessions.messages.subscribe`, `sessions.patch`, `models.list`, `tts.status`, `tts.providers`, `tts.convert` (with `provider` and `voiceId` per request from Amisoria 1.5; 1.4.x used `tts.setProvider` on connect instead), `config.get`, `config.patch`, `health` |
| Streamed events | `session.message` (assistant deltas may be rewritten mid-run; the app handles that) |
| Files (via the bridge) | TTS output under `~/.openclaw/media/` (2026.9.1+) or `/private/tmp/openclaw/` (older) |
| Host | `openclaw devices approve` for pairing; `gateway.tailscale.mode: "off"` and `gateway.trustedProxies` when behind Tailscale Serve |

If a future release renames or removes one of those methods, the app shows a red dot naming the missing method, and this page will say what to do.

## Known issues

### Microsoft voice returns 403 (since 2026-10-12)

Microsoft moved the Edge "Read Aloud" endpoint on 2026-10-12. OpenClaw up to **2026.10.9** (10.4 confirmed by a Linux user in [issue #1](https://github.com/amisoria/amisoria/issues/1)) bundles `node-edge-tts` 1.2.10, which still talks to the old host, so every `tts.convert` with the Microsoft provider fails with `Unexpected server response: 403`. In the app you hear the iPhone's built-in voice instead. Amisoria 1.4 read even English replies with a Chinese device voice in that case; **1.4.1 (live since 2026-10-13)** uses the right language for the fallback and shows a notice in the chat so you know the server voice failed.

**OpenClaw 2026.11.35 bundles `node-edge-tts` 1.2.12 and needs no fix** (checked on 2026-12-26; we have not checked which release between 10.9 and 11.35 was the first to ship it). On 2026.10.9 or older, either upgrade or swap the bundled copy for 1.2.11 (new endpoint, same API). On the Mac:

```bash
cd "$(npm root -g)/openclaw"
cp -a node_modules/node-edge-tts ~/node-edge-tts-backup
npm pack node-edge-tts@1.2.11 --silent && tar xzf node-edge-tts-1.2.11.tgz
rm -rf node_modules/node-edge-tts && mv package node_modules/node-edge-tts && rm node-edge-tts-1.2.11.tgz
openclaw gateway restart --force
```

Verified on 2026-10-13 (OpenClaw 2026.9.8, zh-TW and en-US voices, 0.5–0.8 s per sentence), again on 2026-10-31 on 2026.10.9, and on 2026.10.4 by a user (Linux, 453 conversions, p50 ≈ 0.5 s). The next `npm i -g openclaw@…` overwrites the patch, so check the voice after upgrading; to undo, restore the backup folder and restart. If the voice list is empty afterwards, the gateway's own voice-list fetch (still on the old host) may be next to break — tell us in Issues.

### "speech provider microsoft is not registered"

The Microsoft voice needs **two** switches: `tts.providers.microsoft.enabled` *and* `plugins.entries.microsoft.enabled`. With the plugin entry off, the gateway rejects the app's `tts.setProvider("microsoft")` with `Invalid provider`, every conversion then runs through whatever provider the gateway was left on (often ElevenLabs, "not configured"), and the app falls back to the device voice. `setup-host.sh` enables the plugin; on a manual install set it yourself and **fully restart** the gateway (a config hot-reload does not load the plugin). Amisoria 1.4.x only shows the rejected switch as a small note under Settings → Voice engine. 1.5 no longer switches the host at all — the provider travels with each request — and shows the gateway's reason in the chat with a hint pointing at this setting.

### Managed Tailscale Serve blocks `/bridge`

If `gateway.tailscale.mode` is `"serve"` (OpenClaw's own docs recommend it), OpenClaw runs a *foreground* `tailscale serve` on port 443 and the bridge cannot be added: `tailscale serve --set-path=/bridge …` fails with `foreground listener already exists for port 443`. Without the bridge, `/bridge/tts?…` falls through to the gateway, which answers **HTTP 200 with the Control UI web page** — the app gets no audio, falls back to the device voice, and nothing on the phone says why. Amisoria needs the hand-managed route:

```jsonc
// openclaw.json
"gateway": { "tailscale": { "mode": "off" }, "trustedProxies": ["127.0.0.1", "::1"] }
```

```bash
# restart the gateway, then:
tailscale serve --bg --https=443 http://127.0.0.1:18789
tailscale serve --bg --https=443 --set-path=/bridge http://127.0.0.1:18790
```

**Gotcha:** changing `gateway.tailscale.mode` needs a gateway restart, and OpenClaw may **defer** that restart until running agent turns finish — a user waited about 30 minutes, and `openclaw gateway restart --force` did not skip the wait. Between the old route going down and the new one coming up, phones cannot connect. Do it when nothing is running. To check the route from the phone side: `curl -s -o /dev/null -w "%{content_type}" "https://<host>/bridge/tts?path=x"` should print `text/html` only when the bridge is *missing*; a live bridge answers 404 with no HTML.

## Status by OpenClaw version

| OpenClaw | Status | Amisoria | Notes |
|---|---|---|---|
| **2026.11.35** | **Verified** | 1.7.2 – 1.7.3 | Verified on the Mac mini on 2026-12-26 (in-place from 10.9 on Node 26.13: `npm i -g openclaw@2026.11.35`, then `openclaw doctor --fix`, which restarts the service itself). This is OpenClaw's `extended-stable` release. Every method the app calls answered (protocol 4), `tts.convert` passed with the Microsoft voice in Chinese, English and Japanese and with a local OpenAI-compatible speech server, the bridge fetch over Tailscale Serve and the reply stream passed, and hands-free device rounds in Chinese and English on Amisoria 1.7.2 (voice, lip-sync, barge-in) passed the same day. Amisoria 1.7.3 was developed and device-tested on it (2026-12-28 to 2026-12-30 in Chinese and English: no sentence is skipped while a reply is spoken in the background, a reply still being spoken goes on when you return to the app, the sentence that was being spoken when the link dropped is said again from its start after reconnecting). **Bundles `node-edge-tts` 1.2.12, so the 1.2.11 swap above is no longer needed.** The upgrade moves the Skill Workshop setting from `skills.workshop.autonomous.mode` to `plugins.entries.skill-workshop.config.autonomous.mode`; a mode set to `off` stays off. `plugins.entries`, `gateway.tailscale.mode`, `trustedProxies`, the default model and device pairings survived the upgrade. `openclaw doctor` now warns when Node is behind the latest security patch release (26.13 still runs); the host moved to Node 26.15.1 the same day and every check above passed again. Moving the service to a new Node needs `openclaw gateway install --force --runtime-path "$(which node)"`: without `--runtime-path` the service keeps the old Node executable. `setup-host.sh` was re-run on 11.35 afterwards: it leaves an already configured host unchanged and repoints the bridge at the new Node. **Heartbeat:** on our host the built-in `Heartbeat (main)` automation, which had never run on 10.9, began running a model turn in the main conversation every 30 minutes after the upgrade. That costs tokens around the clock, and one run landed in the middle of a chat, where the app showed a reply reading `⚠️ Bash failed`. Look with `openclaw automations list --all`; `openclaw automations disable <id>` turns it off and `enable` brings it back. **The app shows the green dot for 11.35 from Amisoria 1.7.3**; 1.7.2 shows the orange "not verified" dot because its built-in list ends at 10.9, with nothing missing. |
| **2026.10.9** | **Verified** | 1.5.1 – 1.7.2 | Verified on the Mac mini on 2026-10-31 (in-place from 9.8, Amisoria 1.5.1): every method the app calls answered, `tts.convert` with the Microsoft voice and the bridge fetch over Tailscale Serve passed, and a hands-free device round (voice, lip-sync, barge-in) on Amisoria 1.5.1 passed the same day. Amisoria 1.6 was developed and device-tested on it (2026-11-01 to 11-02: pairing wait, agent picker via `agents.list`, eight casual rounds across two agents), and so was 1.6.1 (2026-11-16 to 11-17: number ranges read as 到 in Chinese, one more retry for a sentence the Microsoft voice refuses, a connection attempt given up after 10 s) and 1.7 (device rounds on 2026-12-15: hands-free in English and Chinese with barge-in, voices of their own for the two US characters), 1.7.1 (device rounds on 2026-12-20 in English and Chinese: numeric dates read as dates, abbreviations no longer cut a sentence short) and 1.7.2 (device rounds from 2026-12-23 to 2026-12-25 in English and Chinese: lips move with the built-in device voice, a reply finished while the link was down is spoken from the sentence that was cut off, the app reconnects by itself after more than half a minute offline). Two 10.9 behaviours worth knowing: `chat.startup` on a never-used session returns no `sessionId` (the first `chat.send` creates the session — 1.6 handles it, 1.5.1 could not send the first message to a new agent), and the **Skill Workshop** background review (`skills.workshop.autonomous.mode`, default `auto`) posts "💾 Learned: …" notices into the conversation as assistant messages — 1.6 shows them as status lines; set the mode to `off` if you do not want background skill writing. **Requires Node 24.22.1+ or 26.12.1+** (since 2026.10.6 — the October 2026 Node security releases; the gateway refuses to start on older Node): `nvm install 26 && nvm alias default 26`, reinstall OpenClaw under the new Node (global packages are per Node version), then `openclaw gateway install --force` so the launchd service picks up the new runtime — and repoint anything else that hard-codes the old Node path (our bridge LaunchAgent did). **Still bundles `node-edge-tts` 1.2.10** — redo the 1.2.11 swap above after upgrading. `tts.convert` now also returns `voiceCompatible` (ignored by the app). `plugins.entries`, `gateway.tailscale.mode`, `trustedProxies` and device pairings survived the upgrade. The app shows the green dot for 10.9 from Amisoria 1.6; 1.5.1 shows orange with every method present. |
| 2026.10.6 – 2026.10.8 | Not tested | — | Maintenance releases (update/recovery paths, security dependency patches); changelogs reviewed, nothing touching the surface above. 10.6 introduces the Node requirement and times out slow hosted speech synthesis; 10.8 makes Tailscale Serve recover after tailscaled restarts. Superseded by 10.9. |
| 2026.10.4 | Works (user report) | 1.4.3 – 1.5 | Reported working on a **Linux** host with a manual install ([issue #1](https://github.com/amisoria/amisoria/issues/1), 2026-10-20): voice, lip-sync, barge-in, iPhone and iPad. The same user then ran Amisoria 1.5 (TestFlight builds 13 and 14, identical to the App Store release) on it: AirPods in all three modes, "Gateway default" with a local Piper (2026-10-26). Still bundles `node-edge-tts` 1.2.10 (Microsoft 403 — swap to 1.2.11 as above). Not run on our own host yet, so not marked verified. Everything the app calls answered. |
| **2026.9.8** | **Verified** | 1.4 – 1.5.1 | Amisoria 1.5 and 1.5.1 were developed and device-tested against this version (1.5: 2026-10-23 to 10-27 — provider picker, per-request `provider`, two `tts.convert` in flight, Bluetooth headsets; 1.5.1: 2026-10-28 to 10-30 — barge-in and reconnect fixes, three Chinese rounds and ten English dialogues). Verified on the Mac mini (Node 26, 2026-10-05): in-place upgrade from 9.6 (`npm i -g openclaw@2026.9.8` + `openclaw doctor --fix`), config stayed valid, API keys and the model allowlist survived; every gateway method the app calls answered; a 10+ turn hands-free conversation with server voice, lip-sync, barge-in and web search passed. **Requires Amisoria 1.4** for live streaming (9.7 changed the stream format, see below); on 1.3 replies only appear once complete. Writing a new API key from the app was not re-run on this version. |
| 2026.9.7 | Not tested | — | **Changes live reply streaming.** `agent` assistant events now carry only the new text (`data.delta`) instead of the full text so far; the protocol version is still 4. Amisoria 1.3 and earlier read the full text, so on 9.7+ a reply may not be shown and spoken until the model has finished writing it, and OpenClaw's own notes say older clients can lose reply text. Amisoria 1.4 reads both shapes and is verified on 2026.9.8 (above); 9.7 itself was not run. On Amisoria 1.3, stay on 2026.9.6. Also removes the Tasks/TaskFlow panels and APIs (unused by us); run `openclaw doctor --fix` after a manual upgrade. |
| 2026.9.6 | Verified | 1.3 – 1.4 | Full flow passed on a fresh Mac mini (Node 26, 2026-09-27): text, server voice + lip-sync, mic, character switch, model switch, API-key write, 10-turn conversation. Retires `sessions.compaction.*` (unused by us); invalid config now points to `openclaw doctor --fix`. On a brand-new install the very first reply can take noticeably longer (the agent runs its bootstrap ritual and the Gateway may still be downloading the model catalog) — wait it out once. **Retires `agents.defaults.compaction.reserveTokensFloor`** and rejects it if present (config invalid → CLI refuses, API-key apply fails, Gateway won't restart); `setup-host.sh` from 2026-09-28 on prunes it automatically, older copies wrote it — run `openclaw doctor --fix` or re-run the script. OpenAI models now run through the codex plugin and the reply stream re-sends the completed text with `replace:true`; Amisoria 1.3 handles that, 1.2 shows and speaks such replies twice. |
| 2026.9.5 | Not tested | — | Changelog reviewed; no changes to the surface above. Upgrade notes: 9.5 defers legacy pairing/session repairs to `openclaw doctor --fix` — run it once after upgrading if the Gateway reports pending repairs. |
| 2026.9.4 | Not tested | — | Changelog reviewed; nothing touching the surface above. |
| 2026.9.3 | Not tested | — | **Breaking for hosts:** requires Node 24.16+ (24.x) or Node 26.1+ (26 recommended). Upgrade Node *before* OpenClaw or SQLite text truncation can corrupt history. |
| 2026.9.2 | Not tested | — | Adds WebSocket payload compression for large chat startups; we want to test this explicitly before marking it verified. |
| 2026.9.1 | Verified | 1.1 – 1.2 | The version our host script and guides were first written against. Amisoria 1.3 was verified on 2026.9.6 only and has not been re-run against 9.1; nothing in 1.3 depends on a newer gateway, so it is expected to work. Upgrade pitfalls from 2026.7 are documented in the [install guide](install-mac-mini.md#upgrading-openclaw--things-to-check). |
| 2026.7.x | Worked with 1.0 | 1.0 | Amisoria 1.0 was developed against it. Not re-tested since 1.1 started sending `client.buildId`. |

"Not tested" means exactly that — not "broken". If you run one of those versions and it works (or doesn't), a note in [Issues](https://github.com/amisoria/amisoria/issues) helps everyone.

## Upgrading

1. Read the version's row above and the [upgrade checklist](install-mac-mini.md#upgrading-openclaw--things-to-check).
2. Back up `~/.openclaw/openclaw.json`. Releases retire keys (2026.9.6: `agents.defaults.compaction.reserveTokensFloor`, `gateway.controlUi.allowInsecureAuth`); a retired key left in the file makes the config invalid and the Gateway refuses to start. `openclaw config validate` tells you; do not re-add keys by hand.
3. Upgrade Node first if the release requires it, then `npm i -g openclaw@<version>`.
4. Run the Gateway in the foreground once (`openclaw gateway`) and read the first screen of output — the launchd service sends stderr to `/dev/null`, so a config error otherwise looks like a silent restart loop.
5. Re-run `host/setup-host.sh`; it re-applies the settings the app depends on and updates the bridge.
6. Open Amisoria → Settings and check the Gateway version dot.

## Policy in one paragraph

Verified versions are the ones listed as such above; everything else is best-effort. We pin our own host to the newest verified version, test new releases about a week after they appear, and move the *verified* mark forward when the full flow passes. We do not backport fixes to old OpenClaw versions, and we will say so here if a release ever breaks the surface the app needs.
