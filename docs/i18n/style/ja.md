# Japanese (ja): Volumio OS UI style guide

This guide covers the strings in `strings_ja.json`: the device's settings pages, the
first-run wizard, the classic web UI, the MyVolumio account and plan pages, and the
system's toasts and dialogs. The translation tool sends it to the model with every
Japanese batch. If it disagrees with the existing `strings_ja.json`, follow the guide.

Most rules here come from a native Japanese review of all 1,290 strings (December 2026,
volumio/translations#34), which rewrote 189 of them. The examples quote the reviewer's
own fixes. The voice, jargon and typography rules start from the Nova UI's Japanese guide
(`docs/i18n/style/ja.md` in the Nova theme repository). Nova and the OS appear side by
side on the same device and quote each other's menu names, so one concept should get one
Japanese word in both. The points where the two guides still differ are listed at the end.

## Voice

- Polite but plain, like the Japanese UI of iOS, macOS or Android: **です/ます** in every
  full sentence (help texts, errors, toasts, dialogs). Light 美化語 is fine (`お試しください`,
  `お問い合わせください`, `お送りしました`). No heavy keigo, no である/だ, no casual speech.
- No subject and no **あなた**. Leave the user implicit.
- Write what a Japanese UI writer would write for that screen, not a word-for-word
  rendering of the English. Most of the review's rewrites fixed strings that were
  correct but read as translations.
- No `！`: `制限はありません！` → `紹介人数に上限はありません。`
- One idea per sentence. Never join two sentences or two requests with `、`:
  `お待ちください、この検索には最大20秒かかります...` → `検索には最大20秒かかります。しばらくお待ちください。`
  Two alternatives become one sentence with `か`: `もう一度接続するか、有線接続をお試しください。`

## Never translate developer jargon literally

English UI borrows process words (*kill*, *dead*, *crash*, *hang*). Translated literally
they read as violent or alarming. Translate the user-facing meaning:

| English idea | Use | Never |
|---|---|---|
| kill / force quit | `停止`, `終了` | 殺す, キル |
| dead / unresponsive | `応答しません`, `接続できません` | 死んでいる, デッド |
| crash | `予期せず終了しました`, `問題が発生しました` | クラッシュしました |
| hang / freeze | `応答しません` | ハング, フリーズ |
| abort | `キャンセル`, `中止` | アボート |
| fatal error | `重大な問題が発生しました` | 致命的なエラー |
| broken / failed (the device) | `〜できませんでした`, `接続できません` | 壊れた, 故障, 不良, 欠陥 |
| master / slave (multiroom) | `リーダー` / `メンバー` | マスター, スレーブ |

Never describe a device problem as a hardware fault. Prefer network or connection wording
(`ネットワークから切断されました`, `現在接続できません`).

## Say exactly what the control does

This was the most common fix in the review. A label that names a concept without saying
what it does or what it applies to leaves a Japanese user guessing:

| English | Literal (rejected) | Reviewed |
|---|---|---|
| Hidden (Wi-Fi network checkbox) | 非表示 | SSIDを公開していないネットワーク |
| Clear and play | クリアして再生 | キューを空にして再生 |
| Last 100 | 最近の100件 | 最近再生した100曲 |
| Skip Backwards / Skip Forward (15-second buttons) | 巻き戻し / 早送り | 15秒戻る / 15秒進む |
| Hotspot fallback | ホットスポットフォールバック | Wi-Fi切断時にホットスポットを起動 |
| Password Protected Hotspot | パスワード保護ホットスポット | ホットスポットへの接続にパスワードを要求 |
| Automatic IP | 自動IP | IPアドレスを自動取得 |
| DSD Auto Volume Level | DSD自動音量レベル | DSD再生時に音量を自動で100にする |
| Display on | ディスプレイ表示 | フロントディスプレイを点灯 |
| I have an I2S DAC | I2S DACを持っています | I2S DACを接続している |
| Email (sign-up field) | メール | メールアドレス |
| Functionalities control | 機能制御 | 音楽ソース |

- A toggle label says what turning it on does. It may be longer than the English: the
  short-label limit is for buttons, tabs and chips, not for setting labels.
- A count names what it counts (`100曲`, not `100件`). A unit names its scope
  (`ハイレゾFLAC（24ビット、最大96 kHz）`: the maximum applies to the sample rate).
- No stacked-noun calques: `リサンプリングアルゴリズム品質` → `リサンプリングの処理品質`,
  `Bluetoothオーディオ再生入力` → `Bluetoothで受信した音声を再生`.
- Katakana that only transliterates an English label (`アピアランス`, `エクスペリエンス`,
  `フォールバック`, `スーパースターフィーチャー`) is not a translation. Use the Japanese word,
  or name the thing: Appearance → `外観`, Experience (basic or advanced settings) → `設定モード`.
- Pick the sense the screen means: a password cannot be recovered, only reset
  (`パスワードの再設定`); a newsletter is `メールニュース`, not `メールリスト` (a list of
  addresses); Save before a yearly saving is `年間の割引額`, not `保存`.

## Removing is not deleting

`削除` tells a Japanese user that data is erased. Use it only when something is erased.

| Action | Use |
|---|---|
| Remove a network drive from the player | `共有フォルダーの登録を解除` (the files stay on the host) |
| Eject or unmount a disk | `取り出す`; done: `メディアを安全に取り外せます` |
| Remove a player from a multiroom group | `グループから外す` |
| Remove an output from the current playback | `再生先から外す` |

The same goes for success messages: say what happened (`共有フォルダーの登録を解除しました`),
not `正常に削除されました`.

## Grammar by UI role

- **Buttons and menu items:** short noun or verb forms (`保存`, `再起動`, `キャンセル`,
  `閉じる`, `キューに追加`). No ます, てください or 命令形 on a button.
- **Setting labels and toggles:** noun phrases or a plain verb phrase that says what the
  setting does (see above). No `。`.
- **Help texts (`*_DOC`):** one or two full です/ます sentences ending in `。`. Say what the
  setting does and when to change it, and never repeat the label
  (`自動更新の開始時間` under the same label → `この時刻から自動更新を許可します。`). For a
  switch, say what each position does: `オンにするとDHCPでIPアドレスを取得します。固定IPアドレスを入力する場合はオフにしてください。`
- **Spell out what the screen needs** when the English leaves it implicit: which device
  (`この機器のMyVolumioを有効にしてください`), which field
  (`登録したメールアドレスを入力してください`), which Wi-Fi network to rejoin.
- **Add no claims.** Don't make a technical claim stronger than the English
  (`理想的な波形にします` for a DAC filter was removed).
- **Status and progress:** `〜中` (`ネットワークドライブを検索中`, `プラグインのファイルを更新中`).
  Name the object, so steps of one process can be told apart.
- **Errors:** what happened, then what to do: `ネットワークドライブを追加できませんでした`,
  `このプランの有料契約を確認できませんでした。サポートにお問い合わせください。`
  Never `〜時のエラー`, never `エラーが発生しました。` followed by a vague cause.
- **Buttons named in text:** quote the exact Japanese label in `「」` and say what each one
  does: `手動で設定するには「手動設定」、有線で設定するには「有線設定」を選んでください。`
- **Confirmations:** a direct question: `次のディスクにVolumioをインストールしますか？`
- **Toasts:** past polite, without `正常に`: `ネットワークドライブを追加しました`,
  `メールニュースの購読を登録しました`.
- **Pressing:** `押す` for buttons, `タップ` only in the phone app, `クリック` only for a mouse
  target (the upload area in the web UI).
- **Accessible names (`ACCESSIBILITY.*`):** the same words as the visible label of the
  same item (`再生設定`, `ライブラリ設定`).

## Fragments joined in code

Many strings are pieces that the code joins to a name, number, price or date in English
word order. Japanese puts the verb last, so a fragment that ends its sentence before the
value leaves the value hanging (`バージョンへの更新が完了しました` + version). The context
line says when a string is a fragment. Keep every leading and trailing space the English
fragment has.

1. **Turn a lead-in into a label.** A fragment followed by a value becomes a noun label,
   with `：` when it reads better:
   - Successfully updated to version → `更新後のバージョン`
   - System name is now → `変更後のシステム名`
   - Image size must be less than → `画像ファイルのサイズ上限：`
   - Upgrade from → `アップグレードの最低料金：`
   - Cannot list → `一覧を表示できません。対象：`
   - [track] to playlist [name] → ` を追加しました。追加先のプレイリスト： `
2. **A fragment after a number or price is a unit:** Per Month → `／月`, Per Year → `／年`,
   Free days trial → `日間無料` (renders `30日間無料`).
3. **Rebuild sibling fragments as one sentence**, split where the value goes:
   - Please connect + [device] + to the unit or select a different output device… →
     `選択した出力機器` + [device] + `を本機に接続するか、「再生設定」で別の出力機器を選んでください。`
   - The unit will connect to network + [SSID] + when first setup will be completed. →
     `初回設定が完了すると、この機器は` + [SSID] + `に接続します。`
   - Sleep timer toast: `スリープタイマー`, the action (`電源オフ`, `再生停止`), `まであと`, the
     time, so it reads `電源オフまであと15分`.

4. **Place the value with a placeholder** where the string has one. `MYVOLUMIO.TOS_AGREE`
   and `MYVOLUMIO.LOGIN_WITH` take `{{terms}}` and `{{service}}` for the link and the
   service name: `{{terms}}に同意します`, `{{service}}でログイン`. Copy the placeholder
   exactly, once. An interface that predates it drops the placeholder and shows the
   fragment alone, as before.

`MYVOLUMIO.SIGNUP_WITH` (`で登録`) still gets the service name after it, so its order
cannot be fixed from the string. Keep it as it is.

## Glossary (one word per concept)

| English | Japanese |
|---|---|
| Network drive / NAS | ネットワークドライブ (never NAS: a computer's shared folder counts too, and Japanese audiophile products are sold as music servers or network drives, not NAS) |
| Network share (folder) | 共有フォルダー |
| Host of a share | 共有元 |
| Device (the Volumio player, any hardware) | 機器; this device `この機器`; output device `出力機器` |
| Track | 曲 (`曲名`, `曲ファイル`, `100曲`); トラック only for CD track numbers (`トラック番号`) |
| Queue | キュー |
| Playlist / Favorites / Library | プレイリスト / お気に入り / ライブラリ |
| Appearance | 外観 |
| Playback Options (menu) | 再生設定 |
| Sources (menu) | ライブラリ設定 |
| Music sources (enable/disable list) | 音楽ソース |
| Onboarding (first-run tour) | クイックガイド |
| Basic / advanced settings | 基本の設定項目 / 詳細設定; the choice: 設定モード |
| Volume | 音量 (never ボリューム) |
| Volume step | 音量の調整幅 |
| Volume curve | リニア（直線） / ナチュラル（対数） |
| Quality levels | 低 / 中 / 高 / 最高; Lossless ロスレス; Hi-Res ハイレゾ; Highest Possible 利用できる最高音質 |
| Buffer before play | 再生開始前のバッファ量 |
| Signal (Wi-Fi) | 電波強度 |
| Static IP | 固定IPアドレス |
| Internal storage | 内部ストレージ (never 内部メモリ, which reads as RAM) |
| Rip a CD | 取り込み (`CDの取り込み`); the button keeps its label 「リッピング」 |
| Eject | 取り出す |
| Zoom factor | 表示倍率 |
| Update window | 自動更新を許可する時間帯 |
| Front display | フロントディスプレイ |
| Restart / Update / Settings | 再起動 / 更新 / 設定 |
| Sign in / Sign up | ログイン / 登録 (never サインイン, サインアップ) |
| Authorize a service | アクセスを許可 (not the same as ログイン) |
| Recover password | パスワードの再設定 |
| Confirm password (field) | パスワード（確認用） |
| Accept / Decline (terms) | 同意する / 同意しない |
| Subscribe (to a paid plan) | 有料プランに申し込む |
| Paid plan (generic) | 有料プラン |
| Signed up on (plan) | プランの契約開始日 |
| Checkout (payment not finished) | 支払い手続き |
| Newsletter | メールニュース |
| Integration with a service | 連携 (`各種サービスとの連携`, `標準連携`) |
| Referral / ranking | 紹介 / ランキング |
| Remote control of another player | リモート操作 |
| Multiroom group / leave it | グループ / グループから外す |
| DAC filter | デジタルフィルター |
| User manual / manufacturer | 取扱説明書 / メーカー |

## Product, feature and plan names

- These stay in Latin letters: Volumio, MyVolumio, Nova, Manifest, TIDAL, TIDAL Connect,
  Qobuz, Qobuz Connect, Spotify, AirPlay, Roon, UPnP, DLNA, Bluetooth, Alexa, Amazon Music,
  Raspberry Pi, SuperSearch, Wi-Fi.
- Write **TIDAL** in capitals and **Qobuz** in this casing, even where the English writes
  `Tidal` or `QOBUZ`: `Qobuz` is how Qobuz writes its name on its Japanese website, and
  `TIDAL` is how the other Volumio screens write it.
- **Raspberry Pi**, never `Raspberry PI`.
- **SuperSearch** is the feature name, always in Latin letters (never 高度な検索, スーパーサーチ).
  **Infinity Play** is `インフィニティプレイ` (never 無限再生, which reads as repeat).
- Plan names stay English: `Premiumにアップグレード`, `Superstarプランの機能`. A paid plan in
  general is `有料プラン`.

## Typography

- **Long vowels:** words from English *-er, -or, -ar* keep `ー` (`サーバー`, `フォルダー`,
  `共有フォルダー`, `ユーザー`, `プレイヤー`). Words in *-ry* keep the short form
  (`ライブラリ`, `メモリ`, `カテゴリ`).
- **Punctuation:** full-width `、` `。` `？` `（）` `：` `／` `＋` `－`. Half-width `:` only in times.
- **Quotes:** `「」` for button, menu and network names (`「再試行」`, `「Volumio-XXXXX」`) and
  for user content. Never `""` or `“”`.
- **Ellipsis:** the single character `…`, never `...`. A "please wait..." line becomes two
  full sentences ending in `。`.
- **Latin next to Japanese:** no space (`TIDALがVolumioと`, `Qobuzアーティスト`, `Wi-Fiの一覧`,
  `MyVolumioにログイン`). This is what the reviewer wrote and what most existing strings do.
  A URL takes a space on both sides: `詳しくは help.volumio.com/help/ をご覧ください。`
- **Numbers:** half-width digits. Japanese counters attach (`15秒`, `100曲`, `30日間`); Latin
  units take a space (`96 kHz`, `3 MB`). Bit depth: `24ビット`.
- `・` lists short parallel nouns (`追加・変更・削除`, `M3U・PLS形式`).
- No `。` on buttons, labels, titles or tabs; `。` after every full sentence.

## Differences from Nova's guide (not settled yet)

Nova's Japanese guide was written before the native review. Until one wording is chosen
for both products, these OS strings follow the review:

| Topic | This guide (native review) | Nova guide |
|---|---|---|
| The Volumio player | 機器 | デバイス, never 機器 |
| Latin next to Japanese | no space | half-width space on both sides |
| Qobuz | Qobuz, Qobuz Connect | lists `QOBUZ Connect` |
| Checkout | 支払い手続き | 購入手続き |

The existing OS strings still mix 機器 and デバイス, and キュー with 再生キュー (the review
wrote 再生キュー once, in `PLAYBACK_OPTIONS.PERSISTENT_QUEUE_DOC`). New text uses 機器 and キュー.
