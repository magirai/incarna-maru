# Maru Bridge Design（Incarnaの脳をマルへ繋ぐ橋の設計）

> 本ドキュメントは設計提案のみを目的としており、既存コード（`server.js`、`index.html`、`js/` 配下等）への変更は含まない。
> 既存実装に関する記述は、本リポジトリのコミットパッチ（unified diff）から直接確認できた範囲のみを根拠とし、パッチから確認できなかった事項は「未確認」と明記する。

---

## 1. 現状（パッチで確認できた範囲で）

コミットパッチ（`8f818ceb`、`7388fda7`、`f2f14782`、`55d583c1`、`5ffda901`、`ca4df521`）から確認できた現行アーキテクチャは以下の通り。

### 全体構成
- **バックエンド**: 外部依存ゼロ（zero-dependency）の Node.js プロキシ `server.js`（Node 18+ 想定、CI は Node 20 を使用）。`.env` と `process.env` から設定を読み込む（`.env` が優先、不足分を `process.env` で補完、`ca4df521` で確認）。
- **フロントエンド**: ビルド不要の静的 WebXR アプリ（`index.html`、`studio.html`、A-Frame + `three-vrm` + `three-vrm-animation`、`js/voice-chat.js`、`js/lobby.js`、`js/board.js`、`js/md.js`、`js/components/vrm-actor.js` 等）。

### 会話経路（現行）
1. **音声入力・STT**: ブラウザ（`js/voice-chat.js`）が `MediaRecorder` で録音し、`POST /api/stt` へ送信。`server.js` が OpenAI Whisper（`whisper-1`、現行パッチ `8f818ceb` では `language: 'pt'` 指定）へ転送してテキスト化する。
2. **脳呼び出し（`POST /api/agent`）**:
   - クライアントは `{ persona, text, brain }` を `POST /api/agent` へ送信する（クライアント側 `postJson` タイムアウトは `120000` ms = 120秒、`f2f14782` で確認）。
   - `server.js` の `apiAgent` は `OPENCLAW_URL`（既定 `http://127.0.0.1:18789`）の `/v1/chat/completions` へ OpenAI 互換リクエストを送る（サーバ側 `AbortController` タイムアウトは `180000` ms = 180秒、`7388fda7`・`f2f14782` で確認）。
   - リクエストの `user` フィールドに安定セッションキーを付与する（`7388fda7` では `incarna:${p?.id || brain}`、`f2f14782` で `brainOverride` 対応に伴い `incarna:${brain}` へ更新）。これにより履歴はエージェント側で保持され、Incarna 側は会話履歴を持たない。
   - 送信テキスト末尾に `voicePreamble()` を付与する（音声向けの短文応答、`[action:tag]` によるアバター動作指示、`<<<incarna:panel ... >>>` による The Board 表示指示を含む、`7388fda7`・`55d583c1` で確認。現行文面はポルトガル語）。
   - 応答は `{ reply, source, session }`（エラー時は HTTP 200 で `{ reply: '', error, source }`）として返る。
3. **待機時の遅延マスク（現行）**:
   - `js/voice-chat.js` は `/api/agent` 呼び出し中にアバターへ `think` ポーズ（`hold: true`）を取り、`1500` ms を超えて応答が返らない場合、事前生成されたキャッシュ音声（`assets/voz/<phrases>/pensa-*.mp3` + `.json`）を1回再生して間を繋ぐ（`7388fda7` で確認）。
   - なお初期コミット `8f818ceb` では `gpt-4o-mini` による高速応答・要約層（`/api/persona/route`、`/api/persona/summarize`）が存在したが、`7388fda7` で廃止され直接エージェント呼び出しに統一された。
4. **音声合成・TTS（`POST /api/tts`）**:
   - `server.js` が ElevenLabs `/v1/text-to-speech/${voice}/with-timestamps`（既定モデル `eleven_flash_v2_5`、420文字で `clampSpeech`）を呼び、`{ audioBase64, alignment }` を返す（未設定・失敗時は `{ fallback: true }` でブラウザの `speechSynthesis` へフォールバック）。
   - `js/components/vrm-actor.js` が `alignment` の文字タイムスタンプを viseme（`aa` / `ih` / `ou` / `ee` / `oh`）に変換して口パクを駆動する。

### セキュリティ・保護機構（現行）
- **API キーのサーバ閉域化**: OpenClaw / OpenAI / ElevenLabs のキーはすべて `server.js` 側のみで保持し、ブラウザへは渡さない（`docs/security.md`、`server.js` で確認）。
- **`SESSION_TOKEN` ゲート**: `SESSION_TOKEN` 設定時、`GET /api/status` を除く全 `/api/*` に `?k=<token>` または `x-incarna-token` ヘッダが必須（未認証は `401`）。
- **IP レート制限**: `/api/agent`、`/api/tts`、`/api/stt` に対し IP 単位のトークンバケット制限（既定 `RATE_LIMIT_CAPACITY=40`、`RATE_LIMIT_REFILL_MS=1500`、超過時は `429`）。
- **静的配信の保護**: `.env`、`agents.local.json`、`*.local.json` は静的配信から `403` で拒否される。設定書込系 API は `ALLOW_DEV_WRITES=true`（既定 `false`）で保護される。

### 現状で未確認の項目
- `actions.json`、`agents.schema.json`、`docs/adding-an-agent.md` の全文（パッチ未取得のため未確認）。
- `7492e7d6` で `server.js` に追加された `/api/assets`・`/api/upload` の実装詳細（統計情報のみ確認、パッチ未取得のため未確認）。
- 日本語環境での現行 `whisper-1`（`language: 'pt'` 固定）および `voicePreamble()` の実機挙動（未確認）。

---

## 2. 課題

1. **OpenAI 互換エンドポイントの不在**
   - 差し替え先のマル（Muse 個人エージェント）には、OpenClaw のような OpenAI 互換の公開 HTTP エンドポイント（`/v1/chat/completions`）が存在しない。
   - したがって、現行 `server.js` の `OPENCLAW_URL` の向き先を書き換えるだけでは接続できない。
2. **応答レイテンシのミスマッチ（同期前提との衝突）**
   - マル側の応答は人間のチャット応答と同程度に遅くなり得る（数十秒〜数分）。
   - 現行 Incarna は「1回の `POST /api/agent` の HTTP リクエスト内で同期的に返信を受け取り、そのまま TTS 再生へ進む」前提（クライアント側 120 秒、サーバ側 180 秒タイムアウト）であり、数分級の応答や途中で切れた接続に耐えられない。
   - また、現行の待機マスクは 1.5 秒経過後のキャッシュ音声 1 回のみであり、数十秒〜数分の沈黙には不十分である。

---

## 3. 設計案の比較と推奨

### 案A: ローカルリレー＋ロングポーリング型キュー（推奨）
- `server.js` の横に独立した橋モジュール（例: `maru-bridge.js`、またはローカルリレーサービス）を配置する。
- 環境変数スイッチ（例: `BRAIN_MODE=openclaw|maru`、既定値 `openclaw`）により、`/api/agent` の脳呼び出し先を OpenClaw と橋モジュールで切り替え可能にする。既定値を `openclaw` とすることで現行動作を一切壊さない。
- **動作概要**:
  1. `/api/agent` が発話を受け取ると、橋モジュールがジョブ（`requestId`, `agentId`, `sessionKey`, `text`, `createdAt`）をメモリ（または軽量ファイル）キューへ積む。
  2. マル側のワーカーが橋のワーカー用エンドポイントに対してポーリング／ロングポーリング（例: `GET /api/bridge/next?waitMs=25000`）で未処理ジョブを取得する。
  3. マルが返答を生成し、ワーカーが `POST /api/bridge/reply`（`requestId`, `reply`）で橋へ戻す。
  4. 橋が待機中の `/api/agent`（またはクライアント側の状態ポーリング）へ返答を引き渡す。

### 案B: メール経由（マル宛て専用アドレスへ送信 → 返信を回収）
- `server.js` からマル宛ての専用メールアドレス（例: `<maru-agent>@<domain>` ※Public リポジトリのため実アドレスは記載しない）へ発話テキストを送信し、返信メールを IMAP/Gmail API 等で回収して `/api/agent` へ戻す方式。
- **長所**: ネットワーク越しの到達性が高く、インバウンド公開トンネルが不要。
- **課題**:
  - **遅延が大きい**: SMTP 配送・受信ポーリング・マル側処理の合算で遅延が増幅され、音声対話のテンポを損なう。
  - **対応付けの脆さ**: 件名や `In-Reply-To` / `Message-ID` に `requestId` を埋め込んでも、メールクライアントや転送経路でスレッドが崩れる・引用文や署名が混入して TTS が読み上げてしまうリスクがある。
  - **プライバシーと認証管理**: 発話内容が外部メールサーバ・メールボックスに永続保存されやすく、SMTP/IMAP 認証情報の管理面も増える。

### 案C: GitHub リポジトリをキューにする（Issue / コミットファイル）
- 発話ごとに GitHub Issue やブランチ上の JSON ファイルを作成し、マル側が GitHub 経由で読み取ってコメント／ファイル更新で返信する方式。
- **長所**: すべてのやり取りが GitHub 上に残り監査性・可視性が高い。既存の GitHub MCP 等との親和性がある。
- **課題**:
  - **Public リポジトリにおける深刻なプライバシー問題**: **本リポジトリ（`magirai/incarna-maru`）は Public である。** 発話や返答を Issue やファイルに書くと、日常会話や個人的な依頼内容が全世界へ公開・永続履歴化される（別 Private リポジトリを用意しても、Git 履歴に会話が残る構造的リスクは残る）。
  - **遅延とレート制限**: GitHub API のポーリング間隔・レート制限（Secondary rate limits 含む）があり、リアルタイム対話には不向き。

### 比較表

| 観点 | 案A: ローカルリレー＋ロングポーリング（推奨） | 案B: メール経由 | 案C: GitHub リポジトリキュー |
|---|---|---|---|
| 応答遅延 | 低〜中（マル処理時間のみが支配的） | 高（メール配送＋ポーリング遅延が加算） | 高（API ポーリング＋レート制限） |
| 既存 Incarna との整合性 | 高（zero-dependency・Node 単体で完結） | 低（SMTP/IMAP 連携・本文パースが必要） | 低（GitHub API 依存が増える） |
| プライバシー／データ最小化 | 高（インメモリ保持・TTL で自動破棄可能） | 低（外部メールボックスに永続残存） | 不可〜低（Public リポジトリでは情報漏洩） |
| 公開エンドポイント要否 | ワーカーが別環境ならトンネル等が必要 | 不要 | 不要 |
| 冪等性・対応付け | 容易（`requestId` を JSON で厳密管理） | 煩雑（メール引用除去・スレッド追跡） | 中（Issue 番号等で管理可能） |

### 推奨案の決定理由
- **案A（ローカルリレー＋ロングポーリング型キュー）を推奨する。**
  - Incarna の設計思想（zero-dependency の軽量 Node サーバ、API キーをサーバ側へ閉じる、履歴をアプリ側に溜めない）に最も合致する。
  - `requestId` による厳密な対応付けと TTL 付きインメモリ管理により、遅延・二重応答・プライバシーのすべてを制御しやすい。
- **案B・案C を採らない理由**:
  - 案Bは配送遅延と本文パースの不安定さ、メールボックスへの会話永続化が音声対話の要件と合わない。
  - 案Cは本リポジトリが Public である点からプライバシー上許容できず、API レート制限・遅延の面でも音声対話のトランスポートには不適。

---

## 4. 推奨案（案A）の詳細設計

### 4.1 全体シーケンス

```mermaid
sequenceDiagram
    participant Q as Quest / Browser (voice-chat.js)
    participant S as Incarna Server (server.js)
    participant B as Maru Bridge Queue (maru-bridge)
    participant W as Maru Worker (Muse側)
    participant E as Whisper / ElevenLabs

    Q->>S: POST /api/stt (音声)
    S->>E: Whisper API
    E-->>S: 発話テキスト
    S-->>Q: { text }

    Q->>S: POST /api/agent { persona, text, brain, requestId }
    S->>B: enqueue(requestId, agentId, sessionKey, text, createdAt)
    Note over Q: 1.5s経過で think ポーズ + 相づち/待機音声を再生

    W->>B: GET /api/bridge/next?waitMs=25000 (ロングポーリング)
    B-->>W: 200 { requestId, agentId, sessionKey, text, createdAt }
    Note over W: マルが思考・返答生成（数秒〜数分）
    W->>B: POST /api/bridge/reply { requestId, reply }
    B-->>W: 200 { ok: true, idempotent: false }

    B-->>S: 返答解決 { reply, requestId }
    S-->>Q: 200 { reply, source: "maru", session: "incarna:<agentId>", requestId }

    Q->>S: POST /api/tts { text, voiceId }
    S->>E: ElevenLabs with-timestamps
    E-->>S: { audioBase64, alignment }
    S-->>Q: { audioBase64, alignment }
    Note over Q: 音声再生 + viseme 口パク + [action:*] 実行
```

※ Phase 3 で数十秒〜数分の応答に対応する場合、単一の `POST /api/agent` を長時間保持し続けるとプロキシ／トンネル（Cloudflare Tunnel 等）のアイドルタイムアウト（例: 60〜100秒）に引っかかる可能性がある。そのため、Phase 1 は既存フロント無変更で動く「`/api/agent` のロング待機（既定 90 秒等）」で疎通し、Phase 3 で「`202 Accepted` + `GET /api/agent/result?requestId=...` ポーリング」への拡張を検討する。

### 4.2 設定スイッチと後方互換性
- 環境変数（`.env` または `process.env`）:
  - `BRAIN_MODE`: `openclaw`（既定）または `maru`。未指定時は現行の OpenClaw 経路をそのまま使用する。
  - `MARU_BRIDGE_TOKEN`: マル側ワーカーが `/api/bridge/*` を叩くための共有シークレット（必須、後述）。
  - `MARU_BRIDGE_TIMEOUT_MS`: 橋での応答待ちタイムアウト（例: 既定 `90000` ms = 90秒、Phase 3 で調整可）。
  - `MARU_BRIDGE_POLL_WAIT_MS`: ワーカーのロングポーリング 1 回あたりの最大待機時間（例: 既定 `25000` ms = 25秒）。
- `/api/status` の `services` に `brainMode` および `maruBridge`（ワーカーの最終ハートビートが一定時間以内か等）を追加表示できるようにすると、HUD のヘルスバッジで橋の疎通状態が即座に判別できる。

### 4.3 遅延対策
1. **即時の相づち／待機応答**
   - **既存機構の流用**: `js/voice-chat.js` には既に「`think` ポーズ保持＋1.5 秒超過時にキャッシュ済みフィラー音声（`assets/voz/<phrases>/pensa-*.mp3`）を再生する」仕組みがある（`7388fda7` で確認）。マル向けに日本語の相づち音声（例: 「ちょっと待ってね、考えてるよ」「今確認してるね」）を `scripts/gen-frases.mjs` で事前生成すれば、追加 API 課金・追加遅延なしで即座に反応できる。
   - **高速応答層の流用検討**: 初期コミット `8f818ceb` に存在した `/api/persona/route`（軽量 LLM による即時相づち・挨拶分類）の考え方を部分的に復活させ、「マルへ投げる前の 1 行相づち生成」に使う案もあるが、発話内容が OpenAI にも送信される点・遅延/コスト増・設計複雑化の点から、**Phase 1〜2 では事前生成キャッシュ音声を優先し、必要になった場合のみ Phase 3 以降でオプトイン検討**とする。
   - **長待機時の追加フィードバック（Phase 3）**: 20〜30 秒以上応答が返らない場合、2 回目の待機音声（「もう少し時間かかりそう、このまま待っててね」）や HUD ステータス更新（経過秒数表示）を挟み、フリーズと誤認されないようにする。
2. **タイムアウト値の案**
   - **ワーカー側ロングポーリング 1 回**: `25` 秒（HTTP プロキシのアイドル切断を避けつつ、未処理がなければ `204 No Content` で即再接続）。
   - **橋の応答待ちタイムアウト（Phase 1 同期モード）**: サーバ側 `90` 秒（現行クライアント `postJson` の `120` 秒より短く設定し、クライアント側が先に `AbortError` で落ちる前にサーバから明確なタイムアウト応答を返せるようにする）。
   - **ジョブ TTL（非同期拡張時 / 遅延返信の破棄）**: `300` 秒（5分）経過した未完了ジョブはキューから自動破棄し、メモリリークを防ぐ。
3. **タイムアウト時のフォールバック文**
   - サーバはタイムアウト時に `{ reply: '', error: 'maru_timeout', timeout: true, requestId }` を返すか、あるいは設定されたフォールバック文（例: 「ごめんね、今マルからの返事に時間がかかってるみたい。少ししてからもう一回聞いてみてね。」）を返す。
   - クライアント側は既存の `playCachedPhrase('problema', 'sad')` と同様に、音声と HUD の両方で失敗を明示する。
4. **再送・二重応答の防止（`requestId` による冪等性）**
   - 1 発話ごとに一意な `requestId`（UUID v4 等）を採番する（クライアント未指定時は `server.js` 側で `crypto.randomUUID()` を生成）。
   - 橋モジュールはジョブ状態を `queued` → `leased`（ワーカー取得中、リース期限付き）→ `completed` / `timed_out` の状態機械で管理する。
   - **二重取得防止**: ワーカーが `/api/bridge/next` で取得したジョブは `leased` に遷移し、リース期限（例: 60秒）内は他ワーカーへ払い出さない。
   - **二重応答防止**: `/api/bridge/reply` が同じ `requestId` で複数回呼ばれた場合、既に `completed` なら最初の返信を維持して `200 { ok: true, idempotent: true }` を返す。既に `timed_out` なら `409 Conflict`（または `200 { ok: false, expired: true }`）を返し、遅れて届いた返信が別ターンの会話に混入しないようにする。

### 4.4 セッション対応と履歴の持ち方
- **セッションキーの対応付け**:
  - 現行 `server.js` は `sessionId = "incarna:<brain>"`（`7388fda7` 時点では `"incarna:<agentId>"`、`f2f14782` で `brain` 基準に変更）を使用している。
  - 橋モジュールのジョブには `agentId`（アバター ID）と `sessionKey`（`"incarna:<agentId>"` または `"incarna:<brain>"`）の両方を含めてマル側ワーカーへ渡す。
  - マル側ワーカーは `sessionKey` をマル内部の会話スレッド／セッション識別子へマッピングして応答を生成する（具体的なマッピング実装はマル側の仕様に依存するため現時点で**未確認**）。
- **会話履歴の保持場所**:
  - 現行 Incarna の原則（`ARCHITECTURE.md` / `server.js` で確認: 「アプリ側は履歴を保存せず、エージェント側が保持する」）を踏襲する。
  - 橋モジュールは**直近の進行中ジョブ（と冪等性判定用の短時間 TTL キャッシュ）のみ**をインメモリで保持し、会話ログの永続保存は行わない。

### 4.5 認証と鍵管理
- **クライアント ↔ `server.js` 間**: 既存の `SESSION_TOKEN` ゲート（`?k=` または `x-incarna-token`）と IP レート制限をそのまま適用する。
- **マル側ワーカー ↔ 橋エンドポイント（`/api/bridge/*`）間**:
  - 既存の `SESSION_TOKEN` とは分離した専用の共有シークレット `MARU_BRIDGE_TOKEN`（`Authorization: Bearer <MARU_BRIDGE_TOKEN>` または専用ヘッダ `x-maru-bridge-token`）を**必須**とする。
  - `BRAIN_MODE=maru` のときに `MARU_BRIDGE_TOKEN` が未設定であれば、橋エンドポイントは全拒否（fail-closed、`503` または `401`）とする。
  - 比較時は `crypto.timingSafeEqual` を用いてタイミング攻撃を防ぐ。
- **キーをブラウザへ出さない原則の維持**:
  - `MARU_BRIDGE_TOKEN` を含むすべての認証情報は `.env` / `process.env` に置き、`server.js` 側でのみ参照する。フロントエンド JS・`/api/status`・静的ファイルには一切露出させない。

### 4.6 データ最小化
- 橋を通すペイロードは最小限に限定する：
  - **要求（Incarna → 橋 → マル）**: `{ requestId, agentId, sessionKey, text, createdAt }`（発話テキストと最小限のルーティング情報のみ）。
  - **応答（マル → 橋 → Incarna）**: `{ requestId, reply, createdAt }`（返答テキストのみ。必要に応じて `[action:tag]` や `<<<incarna:panel>>>` は返答テキスト内に含める）。
- **流さない情報**: 音声バイナリ（STT 前データ）、API キー・トークン類、クライアント IP アドレス、端末情報、不要な個人情報。
- ログ出力（標準出力や `incarna.log`）にも、認証トークンや必要以上の発話本文を出さない運用ルールを設ける（デバッグ時のみ明示フラグで有効化）。

---

## 5. 段階計画

### Phase 1: テキスト往復のみ（最小疎通）
- **範囲**: STT/TTS は既存のまま（またはブラウザ／curl のテキスト送信で代替）とし、脳の呼び出し先だけを `BRAIN_MODE=maru` で橋モジュールへ繋ぐ。
- **実装イメージ**: `maru-bridge.js`（インメモリキュー + `/api/bridge/next` + `/api/bridge/reply`）と、`server.js` の `apiAgent` 内での `BRAIN_MODE` 分岐のみ。既存 OpenClaw モードは無変更。
- **成立条件**:
  - Quest またはデスクトップブラウザのデバッグ画面（あるいは `POST /api/agent` 直接送信）から発話テキストを送り、マル側ワーカー経由でマルの返答テキストが返ること。
  - `BRAIN_MODE` 未指定（または `openclaw`）時は既存動作に回帰がないこと。

### Phase 2: 音声往復（STT / TTS 連携の確認）
- **範囲**: マイク録音 → `/api/stt`（Whisper）→ `/api/agent`（橋経由でマル）→ `/api/tts`（ElevenLabs）→ `vrm-actor` 口パク再生の一連の往復を確認する。
- **確認・調整ポイント**:
  - 日本語発話を使う場合、`server.js` の `/api/stt` における `language: 'pt'` ハードコード（`8f818ceb` で確認）や `voicePreamble()` の言語設定（ポルトガル語）を環境変数等で切り替え可能にする必要がある。
  - `[action:tag]` によるアバター動作や `<<<incarna:panel>>>` による The Board 表示がマルの返答でも機能するか確認する。

### Phase 3: 運用品質（待機応答・タイムアウト・再接続）
- **範囲**: 数十秒〜数分の応答遅延やネットワーク瞬断に耐える品質へ引き上げる。
- **主な項目**:
  - 日本語キャッシュ相づち音声の整備と、長待機時の段階的フィードバック。
  - 必要に応じた非同期ポーリング（`202 Accepted` + `GET /api/agent/result`）導入によるプロキシタイムアウト回避。
  - ワーカーの自動再接続（指数バックオフ）、ヘルスチェック（`/api/status` へのワーカー接続状態反映）、リース期限切れ時の扱い、タイムアウト後の遅延返信破棄。

---

## 6. 受け入れ条件とテスト計画

既存の CI（`.github/workflows/ci.yml`、`5ffda901` で確認）は `node --check`、JSON 構文検証、`PORT=8123 node server.js` 起動スモークテストを実行する構成になっている。これを踏まえ、テストを自動テストと実機テストに分離する。

### 6.1 自動テストで確かめる項目（Node.js ローカル / CI で完結）
- **構文・起動**: `node --check` が全 JS ファイルで通ること。`BRAIN_MODE=openclaw`（既定）および `BRAIN_MODE=maru` の両方で `server.js` が起動し `GET /api/status` が `ok: true` を返すこと。
- **認証（fail-closed）**:
  - `MARU_BRIDGE_TOKEN` 未設定時に `/api/bridge/next`・`/api/bridge/reply` が拒否されること。
  - 不正なトークンで `401` が返ること。
  - `SESSION_TOKEN` 設定時、`/api/agent` が未認証リクエストを `401` で弾くこと。
- **キュー往復（モックワーカー）**:
  - `POST /api/agent` 送信 → モックワーカーが `GET /api/bridge/next` でジョブ取得 → `POST /api/bridge/reply` で返答 → 元の `POST /api/agent` が期待通りの `{ reply, source: 'maru', requestId }` を返すこと。
- **冪等性・二重応答防止**:
  - 同一 `requestId` に対する二重 `POST /api/bridge/reply` で最初の返答が維持され、クラッシュや二重送信が起きないこと。
  - タイムアウト後に遅れて届いた `POST /api/bridge/reply` がエラー／破棄扱いとなり、次のリクエストに混入しないこと。
- **タイムアウト・フォールバック**:
  - モックワーカーが応答しない場合に設定時間（テスト時は短縮値、例: 500ms）でタイムアウトし、規定のエラー／フォールバック応答が返ること。
- **後方互換**:
  - `BRAIN_MODE` 未設定時に OpenClaw 経路が従来通り選ばれること。

### 6.2 Quest 実機でしか確かめられない項目（手動 E2E）
- **WebXR パススルー＋マイク入力**: Quest 3 ブラウザ上で HTTPS トンネル経由のアクセス、パススルー表示、コントローラ（トリガー / A / X ボタン）の press-to-talk 録音が安定動作すること。
- **音声品質と口パク同期**: Whisper の文字起こし精度（実環境ノイズ下）、ElevenLabs 音声再生、および `vrm-actor` の viseme 口パク・`[action:*]` モーションが違和感なく同期すること。
- **体感遅延と待機体験**: マル応答に数十秒〜数分かかった際の `think` ポーズ・相づち音声・HUD 表示が、HMD 装着中に「固まった」と感じさせないこと。
- **実トンネル越しの切断耐性**: 実ネットワーク環境でロングポーリングや HTTPS トンネルがアイドル切断されないこと、およびスリープ復帰後の挙動。

---

## 7. 未決事項・リスク

1. **マル側ワーカーの常駐方法（未決）**
   - マル（Muse 個人エージェント）側でポーリングワーカーをどの実行環境で常駐させるか（ローカル PC 常駐プロセス、別ホスト、スケジューラ連携等）は本リポジトリ外であり**未確認・未決**。
   - ワーカーが常駐できない場合、応答開始までの遅延がさらに増えるため、Phase 1 着手前にワーカーの実行場所と起動方式を確定させる必要がある。
2. **公開トンネルを使う場合の公開範囲とリスク**
   - Quest からのアクセスには HTTPS が必須であり（`docs/security.md` で確認）、多くの場合 Cloudflare Tunnel 等の公開トンネルを用いる。
   - トンネルを張ると `/api/bridge/*` もインターネットから到達可能になるため、以下を徹底する必要がある：
     - `MARU_BRIDGE_TOKEN` を十分長いランダム値にし、未設定時は fail-closed にする。
     - 可能であれば、ワーカー用エンドポイントは別ポート（ローカル専用または別トンネル）に分離し、Quest 用公開 URL から `/api/bridge/*` へ到達できない構成を検討する。
     - 未使用時はトンネルを停止する。
3. **Public リポジトリに設計を置くこと自体の注意**
   - 本リポジトリ（`magirai/incarna-maru`）は **Public** である。
   - 設計ドキュメント・PR・Issue・コミットメッセージに、実運用 URL、トンネルホスト名、個人メールアドレス、トークン、API キー、プライベートな個人情報を一切記載してはならない。
   - 本ドキュメントでもメールアドレスやトークン値はプレースホルダのみを用いている。
4. **言語設定の差異（補足リスク）**
   - パッチから確認した現行 `server.js` は Whisper の `language: 'pt'` およびポルトガル語の `voicePreamble()` を前提としている。マルとの日本語対話を行う場合は、Phase 2 までに言語設定の外部化（環境変数化）が必要になる。

---

## 8. Self-check（このドキュメント作成で確認したこと／できなかったこと）

### 確認できたこと（コミットパッチ経由）
- `get_file_contents` で `server.js` を参照したところ、本文は返らず `successfully downloaded text file (SHA: 354c8233b5bc46591998d2333587ab41d9cf2245)` のみが返ることを確認した。
- そのため `list_commits` および `get_commit`（`detail: "full_patch"`）を用いて以下のコミットパッチを直接確認した：
  - `8f818ceb`: 初期実装（`server.js` 全文、`.env.example`、`docs/security.md`、`index.html`、`js/voice-chat.js`、`js/lobby.js`、`js/components/vrm-actor.js`、`scripts/gen-frases.mjs`、`voz/frases.secretaria.json` 等）
  - `7388fda7`: 直接エージェント呼び出しへの移行（`/api/persona/route`・`/api/persona/summarize` 廃止、`user: "incarna:<id>"` 安定セッション、`voicePreamble()` 追加、1.5 秒超過時のキャッシュフィラー再生、`ARCHITECTURE.md` 更新）
  - `f2f14782`: Incarnate picker 追加（`/api/openclaw-agents`、`brainOverride`、`sessionId = "incarna:" + brain` への更新、`js/voice-chat.js` の 120 秒タイムアウト）
  - `55d583c1`: Studio・設定ホットリロード・The Board 追加（`voicePreamble()` への `<<<incarna:panel>>>` 追記、`js/board.js`、`js/md.js`、`js/voice-chat.js` 更新、`server.js` の `/api/config`・`/api/voices`）
  - `5ffda901`: GitHub Actions CI（`.github/workflows/ci.yml`）の検証内容
  - `ca4df521`: `server.js` の `process.env` 補完対応
- `list_branches` により既存ブランチが `main` のみであることを確認し、`design/maru-bridge` ブランチを新規作成した。

### 確認できなかったこと（未確認）
- `7492e7d6`（`/api/assets`、`/api/upload` 追加）の `server.js` パッチ本文（ファイル変更統計のみ確認）。
- `actions.json`、`agents.schema.json`、`docs/adding-an-agent.md` の全文。
- マル（Muse 個人エージェント）側のワーカー実行環境・セッション管理仕様（本リポジトリ外のため未確認）。
- 実機（Meta Quest 3）および各外部 API（OpenClaw / OpenAI / ElevenLabs）での動作検証。

### 変更範囲の自己確認
- 追加ファイルは `docs/MARU_BRIDGE_DESIGN.md` の 1 件のみ。
- 既存ファイル（`server.js`、`index.html`、`js/` 配下等）は一切変更していない。
- 秘密情報（トークン、API キー、個人情報・実メールアドレス）は記載していない。
