# Amisoria 安裝手冊 — Mac mini 主機 + iPhone

本手冊以 **一台全天候開機的 Mac mini(Apple Silicon)** 作為 Iris 的大腦(OpenClaw gateway),
**iPhone** 作為互動介面。整套流程約 30 分鐘。不需要公網 IP、不需要開防火牆埠、不需要架網站:
iPhone 透過 **Tailscale** 私人加密網路找到你的 Mac mini。

> 架構一句話:`iPhone (Amisoria app) ──Tailscale HTTPS──▶ Mac mini (OpenClaw + Amisoria bridge) ──▶ 各家 AI 模型`
>
> 你的對話只在你的手機與你的 Mac mini 之間流動,不經過 Amisoria 的任何伺服器。

---

## 0. 準備清單

| 項目 | 說明 |
|---|---|
| Mac mini | macOS 14 以上,Apple Silicon(M1 以上;本地模型建議 16 GB RAM 以上) |
| iPhone | iOS 17 以上 |
| Tailscale 帳號 | 免費方案即可(https://tailscale.com) |
| 至少一家 AI 供應商的 API key | OpenAI / Anthropic / Google AI Studio / OpenRouter 任一;可之後在 app 內新增 |
| 時間 | 約 30 分鐘 |

---

## 1. 在 Mac mini 安裝 OpenClaw

1. 安裝 Node.js(建議用 nvm):
   ```bash
   xcode-select --install   # 全新 Mac 才需要：對話框按「安裝」並等它裝完（下面的步驟需要 git）
   touch ~/.zshrc           # 全新 Mac 才需要：nvm 要有 shell 設定檔才能寫入，新機器沒有這個檔
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
   source ~/.zshrc
   nvm install 26
   nvm alias default 26
   ```
   OpenClaw 2026.10.6 起需要 Node 24.22.1 以上或 26.12.1 以上（2026.9.3 ～ 10.5：24.16／26.1 以上）；OpenClaw 官方建議 26，所以上面裝的是 `nvm install 26`。之後若升級 Node，要在新 Node 下重裝 OpenClaw，執行 `openclaw gateway install --force --runtime-path "$(which node)"`（不加 `--runtime-path` 的話，2026.11.35 的服務會繼續用舊的 Node 執行檔），再重跑一次 `setup-host.sh`，讓 bridge 也指向新的 Node。
2. 安裝 OpenClaw 並完成初始設定(會問你要用哪家模型、並產生 gateway token):
   ```bash
   npm install -g openclaw@2026.11.35
   openclaw onboard
   ```
   `2026.11.35` 是 Amisoria 目前驗證過的最新版本（用 Amisoria 1.7.2 和 1.7.3 驗證；1.7.3 對它顯示綠燈，1.7.2 還是顯示橘燈「尚未驗證」）。npm 可能會警告有幾個套件的安裝腳本沒有執行，gateway 不需要它們也能運作。直接執行 `npm install -g openclaw` 會裝到最新版，可能還沒測過，請先看[相容性](compatibility.md)。
3. 把 gateway 裝成開機自動啟動的常駐服務:
   ```bash
   openclaw gateway install
   ```
4. 確認它在跑:
   ```bash
   openclaw models status
   ```

> **金鑰放哪裡?** 用 `openclaw models auth paste-api-key --provider openai`(或 anthropic / google / openrouter)
> 逐一貼上。之後也可以直接在 iPhone app 的「設定 → 金鑰」更換,不必再碰終端機。

---

## 2. 安裝 Tailscale 並開啟 HTTPS

1. 在 Mac mini 安裝 **Tailscale.app**(https://tailscale.com/download/mac),用你的帳號登入。
2. 在 iPhone 安裝 **Tailscale** app(App Store),用**同一個帳號**登入並開啟連線。
3. 到 Tailscale 管理後台 **https://login.tailscale.com/admin/dns** → 找到 **HTTPS Certificates** → 按 **Enable HTTPS**(一次性,免費)。
   這一步讓 Mac mini 能提供 `https://<你的機器名>.<tailnet>.ts.net` 的加密連線。

---

## 3. 執行 Amisoria 主機設定腳本

這個腳本把所有「踩過坑」的設定一次做完(可重複執行):

```bash
git clone https://github.com/amisoria/amisoria.git
cd amisoria/host
bash setup-host.sh
```

它會:
- 把 OpenClaw 設為只聽本機、透過 Tailscale Serve 對外;把你的 MagicDNS 名稱加進允許的來源(沒做這步會出現 `origin not allowed`);
- 啟用 openai / anthropic / google / openrouter / ollama / microsoft 外掛;
- 安裝 **Amisoria bridge**(提供語音音檔、金鑰更換、餘額查詢)為常駐服務;
- 設定 Tailscale Serve 把 gateway 與 bridge 掛在 HTTPS 下;
- 最後**印出你要填進 iPhone 的 Host / Port / Token**。

---

## 4. 在 iPhone 設定 Amisoria app

1. 從 App Store 安裝 **Amisoria**,走完首次導引(可先按「試試示範模式」認識 Iris)。
2. 右上角 ⚙️ 設定 → **Gateway**:
   - Host:腳本印出的 MagicDNS 名稱(例如 `mac-mini.tail1234.ts.net`)
   - Port:`443`
   - 使用 TLS:**開**
   - 金鑰 → Gateway Token:腳本印出的 token
3. 回到聊天頁按「**連線**」。第一次會顯示「等待主機核准…」(紫點),並印一行 🔐,裡面就是要在主機輸入的完整指令(含 request ID)。設定 → Gateway 也會顯示這條指令並附複製鍵(用 Universal Clipboard 可直接貼到 Mac)。Amisoria 1.5.1 以前的版本這一步看起來像連續的連線錯誤,其實是同一個配對步驟。
4. 回到 Mac mini 終端機核准這支手機(**只需做一次**):
   ```bash
   openclaw devices list              # 看到 Pending 的 request id
   openclaw devices approve <request-id>
   ```
   > 注意:待核准清單會在 gateway 重啟時清空,看到 ID 就盡快核准。若真的重啟了,App 會印一行新的 🔐 與新的 ID。
5. 約 5 秒內 App 會自己連上 →「✅ 主機已核准這支手機。」接著綠燈「已連線」(1.5.1 以前要再按一次「連線」)。跟 Iris 打個招呼吧。

---

## 5. 選用:本地離線模型(Ollama)

在 Mac mini 上:

```bash
curl -fsSL https://ollama.com/install.sh | sh        # 或從 ollama.com 下載 app
ollama pull qwen3:14b                                 # 約 9 GB,18 GB RAM 機器的甜蜜點
echo ollama-local | openclaw models auth paste-api-key --provider ollama
```

然後把模型加進 OpenClaw 的清單(`~/.openclaw/openclaw.json` → `agents.defaults.models` 加入 `"ollama/qwen3:14b": {"alias": "Local Qwen"}`)並重啟 gateway。
app 的模型選單會出現「Local Qwen」。

> **誠實的限制**:目前版本的 OpenClaw 對 Ollama 模型**不會注入人格設定(系統提示)**,因此本地模型不會自稱 Iris、也不會用工具(如查天氣)。
> 這是 OpenClaw 的已知問題([#74579](https://github.com/openclaw/openclaw/issues/74579)),請把本地模型當作「斷網備援」,日常請用雲端模型。

---

## 6. 驗證與疑難排解

| 症狀 | 原因 / 處理 |
|---|---|
| `origin not allowed` | `gateway.controlUi.allowedOrigins` 缺 `https://<MagicDNS>`。重新執行 `setup-host.sh`,或手動加入後重啟 gateway。 |
| `control ui requires device identity` | 你用的是舊版 app 或非 TLS 連線。請用 Port 443 + TLS 開。 |
| 「等待主機核准…」一直不結束(1.6 以前則是 `pairing required` 一直出現) | 還沒核准,或核准前 gateway 重啟了。`openclaw devices list` 取得 ID(以 App 最新一行 🔐 為準)再 approve。 |
| 突然冒出一句英文 `💾 Learned: created …  Say "undo" to revert` | OpenClaw 的 Skill Workshop（2026.10.9 起） 在背景檢討對話、寫入「學到的 skill」。Amisoria 1.6 會把它顯示成灰色狀態行而不是念出來。想在主機關掉這個功能:2026.11.35 用 `openclaw config set plugins.entries.skill-workshop.config.autonomous.mode off`,2026.10.9 用 `openclaw config set skills.workshop.autonomous.mode off`(10.9 不用重啟)。 |
| 連上了但**沒聲音**,且每句都變成女聲 | 伺服器語音取不到 → app 退回 iPhone 內建語音。檢查 bridge:`curl -s -o /dev/null -w "%{http_code}" https://<MagicDNS>/bridge/tts?path=x` 應回 `404`(服務活著);`000` 代表 bridge 掛了 → `launchctl kickstart -k gui/$(id -u)/com.amisoria.bridge`。若回 `200`,表示是 Gateway 在回應而不是 bridge(回的是網頁不是音檔):`gateway.tailscale.mode` 是 `"serve"`,見[相容性 → Tailscale 託管模式](compatibility.md#tailscale-託管模式會擋掉-bridge)。 |
| 沒聲音,Gateway 記錄寫 `speech provider microsoft is not registered` 或 `Invalid provider` | `plugins.entries.microsoft.enabled` 沒開。設為 `true` 並完整重啟 Gateway(腳本會做)。 |
| 模型回 `402` / `429` | 402 = OpenRouter 未儲值;429 = 免費配額用盡或該 key 無此模型權限(Google 免費層只有 Flash,沒有 Pro)。 |
| 本地模型 `Auto-compaction could not recover` | OpenClaw 2026.9.1 以前 `agents.defaults.compaction.reserveTokensFloor` 預設太大(對 33k 視窗模型致命)，腳本在那些版本會設 6000。2026.9.6 起這個鍵已退役(改用內建預設)，腳本不會再寫入。也可在 app 按 ✏️ 開新對話。 |
| 回覆變成「Audio reply」 | 伺服器端自動 TTS 開著。腳本已把 `tts.auto` 設為 off。 |
| Mac mini 重開機後 app 連不上 | gateway 與 bridge 都是 launchd 服務會自動起來;Tailscale Serve 設定也會保留。若仍不行,重跑 `setup-host.sh`。 |

完成!接著請看 [使用說明](user-guide.md)。

## 手動安裝或既有安裝（Linux，或不想讓腳本動的 Mac）

`setup-host.sh` 只支援 macOS（launchd、`sed -i ''`），但 Amisoria 本身不需要 Mac。有使用者在 Ubuntu 系主機上用 OpenClaw 2026.10.4 跑起來了（[issue #1](https://github.com/amisoria/amisoria/issues/1)）。腳本做的事全部列在這裡，可以自己照做：

**1. `~/.openclaw/openclaw.json`**

| 鍵 | 值 | 原因 |
|---|---|---|
| `gateway.bind` | loopback | Tailscale Serve 由 localhost 轉發 |
| `gateway.tailscale.mode` | `"off"` | App 需要手動管理、含 `/bridge` 的 Serve 路由，見[相容性](compatibility.md#tailscale-託管模式會擋掉-bridge)。要完整重啟 Gateway，OpenClaw 可能把重啟延後到進行中的回合結束。 |
| `gateway.trustedProxies` | `["127.0.0.1", "::1"]` | 否則連線被 `proxy_attribution_required` 拒絕 |
| `gateway.controlUi.allowedOrigins` | 加入 `https://<你的 MagicDNS>` | 否則 `origin not allowed` |
| `plugins.entries.<供應商>.enabled` | `microsoft` 與你用的每個模型供應商都設 `true` | **`microsoft` 就是伺服器語音**；沒開的話 App 的供應商切換會被拒絕，只聽得到裝置語音 |

**2. `~/.openclaw/settings/tts.json`**：`tts.auto = "off"`（語音由 App 自己驅動，否則回覆會變成「Audio reply」）、`tts.provider = "microsoft"`。

**3. 人格規則**：把 `host/workspace/AMISORIA-RULES.md` 接到 `~/.openclaw/workspace/AGENTS.md` 後面（腳本只做一次，以 `AMISORIA-RULES:BEGIN` 標記判斷）。沒有它，代理不知道自己有臉和聲音；見 [persona-prompt.md](persona-prompt.md)。

**4. bridge**（`host/amisoria-bridge.py`）：複製到 `~/.amisoria/`，當服務跑——Linux 用 `host/amisoria-bridge.service`（`systemd --user`）。設定都是環境變數：`AMISORIA_BRIDGE_PORT`（18790）、`AMISORIA_BRIDGE_BIND`（127.0.0.1）、`AMISORIA_OPENCLAW_BIN`（預設用 `which openclaw`）、`AMISORIA_BRIDGE_PRUNE_HOURS`（24；bridge 會刪掉超過這個時數的音檔，因為 OpenClaw 從不清理 `~/.openclaw/media/tool-speech-synthesis/`）。管理端點（`/model-auth`、`/balance`）需要把 Gateway token 放在 `~/.bridge-secret`（權限 600）；沒有這個檔案會回 401，只是 App 內的金鑰編輯和餘額顯示不能用。

**5. Tailscale Serve**，在 Gateway 以 `mode: "off"` 重啟之後：
```bash
tailscale serve --bg --https=443 http://127.0.0.1:18789
tailscale serve --bg --https=443 --set-path=/bridge http://127.0.0.1:18790
```

**6. Microsoft 403**：OpenClaw 版本 ≤ 2026.10.9 的話，升級到 2026.11.35，或把 `node-edge-tts` 換成 1.2.11（[相容性](compatibility.md#microsoft-語音回應-4032026-10-12-起)）。

**7. 手機端**：Host 填 MagicDNS 名稱、Port 443、TLS 開、Token 填 `gateway.auth.token`。用 `openclaw devices approve <id>` 核准一次。

## 讓主機保持清醒（必要）

Mac 一旦進入**系統睡眠**，Tailscale 與 Gateway 就不再回應——iPhone 送出的訊息會卡住，直到主機醒來。Tailscale 的流量叫不醒睡著的 Mac，所以主機必須設定為永不睡眠（顯示器可以關，只有系統睡眠會斷線）。

**Mac mini（建議做法，寫入電源設定、重開機仍有效）**：
```bash
sudo pmset -c sleep 0 disksleep 0
```
或到「系統設定 → 能源」開啟「**顯示器關閉時防止自動進入睡眠**」。顯示器睡眠（`displaysleep`）不用改，沒接螢幕也沒關係。

**用 MacBook 暫代主機時**：除了上面的設定，**蓋子必須開著**（闔蓋會強制睡眠，任何設定都擋不住）；臨時測試可用 `caffeinate -is`（`-d`/`-u` 不需要，顯示器可以睡），但終端機關掉就失效。

驗證：`pmset -g | grep -E " sleep|disksleep"` 應顯示 `sleep 0`。

## 升級 OpenClaw 時的注意事項

升級前請先看[相容性](compatibility.md)確認目前驗證到哪一版。`npm i -g openclaw@<版本>` 之後，請務必檢查以下幾點（我們在 2026.7 → 2026.9.1 升級時全部踩到）：

1. **Gateway 起不來、exit code 78（EX_CONFIG）**：2026.9.1 起 OpenClaw 會「驗證」Tailscale 443 路由的所有權，看到我們手動設定的 `tailscale serve`（根路徑 + `/bridge`）就拒絕啟動。解法：`openclaw.json` 裡把 `gateway.tailscale.mode` 設為 `"off"`（`setup-host.sh` 已改為此設定），**不要**照錯誤訊息把根路徑移除——那會拆掉 App 需要的路由。
2. **不要手動補回已退役的鍵。** 2026.9.6 把數值調校鍵（`agents.defaults.compaction.reserveTokensFloor`、`gateway.controlUi.allowInsecureAuth`）退役，而且會**拒絕**它們：設定被判定無效後，所有 `openclaw` 指令都不執行（App 的「套用 API 金鑰」會變成 ⚠️），Gateway 下次重啟也起不來。`openclaw config validate` 會指出是哪個鍵；執行 `openclaw doctor --fix` 或重跑 `setup-host.sh`（現在會自動移除被拒絕的鍵）即可修復。在 2026.9.1 以前這個鍵反而是必要的（`6000`），否則 33k 上下文的本地模型會壞掉。
3. **確認 `plugins.entries`** 仍有 `microsoft`（伺服器語音）與你用的模型供應商。
4. 真正的錯誤訊息在 `~/Library/Logs/openclaw/gateway.log`（stderr 預設丟到 /dev/null）；查看方式：`launchctl bootout gui/$(id -u)/ai.openclaw.gateway` 後前景執行 `openclaw gateway` 幾秒。
5. Amisoria App 需 **1.1 以上**才能連 OpenClaw 2026.9.1（新版要求 `client.buildId`）。
6. **App 連線被 403 拒絕、訊息 `proxy_attribution_required`**：新版要求宣告信任的代理。`gateway.trustedProxies` 設為 `["127.0.0.1", "::1"]`（Tailscale Serve 由 loopback 轉發；`setup-host.sh` 已包含）。
7. **伺服器語音變成裝置語音、嘴形不動**：2026.9.1 起 TTS 音檔改存 `~/.openclaw/media/tool-speech-synthesis/`，舊版 bridge 只允許 `/private/tmp/openclaw/` 會回 403。請更新 bridge（重跑 `setup-host.sh` 即可）。
8. **2026.9.3 起需要較新的 Node**：Node 24.16 以上（24.x）或 Node 26.1 以上（建議 26）。**先升 Node 再升 OpenClaw**，舊版 Node 會截斷 SQLite 文字、弄壞對話紀錄。用 `node -v` 檢查。
9. **2026.9.5 不再於啟動時自動修復舊資料**：舊的配對記錄與對話資料改成手動修復。升級後若 Gateway 提示有待修復項目，先停掉 Gateway，執行一次 `openclaw doctor --fix`。
10. **看 App 怎麼判定**：Amisoria 1.3 起，「連線設定」會顯示所連 Gateway 的版本與綠／橘／紅圓點。哪些版本我們真的完整跑過、每一版對我們的影響，見 [compatibility.md](compatibility.md)。
