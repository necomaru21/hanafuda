# プロジェクト概要

* **アプリ名**：花札「八八」六高ルール（画面タイトル表記：`八八` / `Ver 2.2` / `監修：花札を広める会`）
* **アプリの目的**：花札「八八」の独自ローカルルール（六高ルール）に完全準拠した、ブラウザで手軽に遊べる 1人用（対COM）およびオンライン対人戦（最大4人・不足枠はCOM補完）Webゲーム。
* **ターゲット**：スマートフォン縦画面での片手・タップ操作を最優先としたレスポンシブ設計（`max-w-lg mx-auto`、`user-scalable=no`、`overscroll-behavior: none`）。PCブラウザでもそのまま動作する。
* **公開環境**：GitHub Pages（`https://necomaru21.github.io/...` `[要確認：正確な公開URLおよびGitHubリポジトリ構成]`）
* **現在のバージョン・完成度**：`Ver 2.2`
  * 1人用モード（12ヶ月戦、2年目以降の持ち金・戦績引き継ぎ、破産終了、CSV出力、自動保存・再開）は完成済み。
  * オンライン対人戦モード（Firebase Realtime Database による4桁部屋番号マッチング、1〜4人人間＋不足枠CPU、全フェーズ同期・アニメーション・カットイン・ホスト引き継ぎ・タブ復帰対策）は実装完了。複数人での本格テストプレイを控えている段階。
  * COM AI 3段階（`よわい` / `ふつう` / `つよい`）および難易度別のCOMプレイヤー名を実装済み。
  * 1人用・対人戦で重複していたルール計算・精算・初期化・花合わせ／演出ロジックを共通関数へ集約済み（`Ver 2.2`）。

---

# 技術構成とファイル一覧

## 使用言語・外部ライブラリ・API

| 区分 | 技術・ライブラリ | 詳細 |
| :--- | :--- | :--- |
| フロントエンド | HTML5 / CSS3 / Vanilla JavaScript | **単一HTMLファイル完結構成**（ビルドツール・バンドラ不使用） |
| CSS フレームワーク | Tailwind CSS (CDN) | `https://cdn.tailwindcss.com` |
| データベース / 同期 | Firebase Realtime Database (compat SDK v10.12.2) | `firebase-app-compat.js` / `firebase-database-compat.js`、`projectId: "hanafuda-88"`、`databaseURL: "https://hanafuda-88-default-rtdb.asia-southeast1.firebasedatabase.app"` |
| 認証・識別 | Firebase Auth 不使用 | クライアント初回アクセス時に `p_` + ランダム8文字の `clientId` を生成し `localStorage` に永続保存 |
| 音声 | Web Audio API (`AudioContext`) | 外部音声ファイルは一切不使用。ノイズ＋バンドパスフィルタ＋オシレータで厚紙のペチッ音・太鼓・ファンファーレ・破産音・チョン音をリアルタイム合成 |
| ローカル保存 | `localStorage` | 1人用対局状態の自動保存、直前モード記憶、COM難易度、クライアントID、プレイヤー名 |

## ファイル一覧・アセット参照パス

* `index.html`
  * ゲームのUI・CSS・全ロジック（1人用／オンライン対人戦／COM AI／Web Audio音声合成／CSV出力）を含む単一ファイル。
* `./hanafuda.png`
  * 花札48枚を **4列 × 12行** に並べたスプライトシート画像（CSS変数 `--sprite-url: url('./hanafuda.png')`、`background-size: 400% 1200%`）。
  * 座標計算は `cardPosStyle(card)`：`x = (card.col / 3) * 100`、`y = (card.month / 11) * 100`。
  * 起動時 `checkSprite()` で読み込み可否を確認し、失敗時は `spriteFailed = true` にして `.card-fallback` クラスで枠のみ描画する。
* `backup/`
  * `index.html` 編集前に保存するバックアップ退避フォルダ（例：`backup/index_YYYYMMDD_HHMM_before_<作業名>.html`）。GitHub 公開時はアップロード対象外とする。

## 共通関数構成（1人用／対人戦共用：Ver 2.2）

1人用（`state`）とオンライン対人戦（`gs`）の重複を排除するため、以下の共通関数を定義している。ルール・表示・演出を変更する際は、まずこれら共通関数への反映を確認すること。

| カテゴリ（配置セクション） | 関数名 | 役割 | 主な呼び出し元 |
| :--- | :--- | :--- | :--- |
| プレイヤー・月次初期化（3 / 4.5） | `createEmptyStats()` | 初期戦績オブジェクトを生成 | `createPlayerData()` |
| プレイヤー・月次初期化（3 / 4.5） | `createPlayerData(name, isCpu, clientId, useSet)` | 初期50貫・各配列/`Set` を含むプレイヤーを生成 | `createDefaultSoloPlayers()` / `hostStartOnlineGame()` / `hostHandleOnlineAction()`（リセット再戦） |
| プレイヤー・月次初期化（3 / 4.5） | `dealMonthToPlayers(players, oyaIdx, useSet)` | 月次リセット・シャッフル・各7枚＋場6枚配札・手役候補算出 | `startMonth()` / `buildOnlineMonthState()` |
| 宣言・おり・手役公開（4.5 / 5） | `applyFoldDeclaration(players, pIdx, costKan, preNotes)` | 「おりる」宣言の精算・`preNotes` 追記・ログ文生成 | `processNextDeclare()` / `humanDeclare()` / `hostApplyDeclare()` |
| 宣言・おり・手役公開（4.5 / 5） | `resolveOriBuyAndApply(players, declareOrder, preNotes)` | 4番手「おり」の買い／タダおり判定・公開札選定・精算 | `processNextDeclare()` / `hostHandleOri()` |
| 宣言・おり・手役公開（4.5 / 5） | `returnFoldedHandsToDeck(players, deck)` | おりた手札を山札へ戻してシャッフル | `processNextDeclare()` / `finishOriAndReveal()` / `hostFinishOriAndReveal()` |
| 宣言・おり・手役公開（4.5 / 5） | `buildOriBuyModalBodyHtml(oriPlayer, info, buyVerb)` | 買いモーダル本体のHTML生成 | `processNextDeclare()` / `showOnlineBuyModal()` |
| 宣言・おり・手役公開（4.5 / 5） | `buildTeyakuRevealCardsHtml(holders)` | 手役公開モーダル本体のHTML生成（`Set`/`Array`両対応） | `beginRevealPhase()` / `showOnlineRevealModal()` |
| 宣言・おり・手役公開（4.5 / 5） | `getTeyakuDisplayOrder(p)` | 手役公開順の並び替え（ピカ一中央配置・`Set`/`Array`両対応） | `buildTeyakuRevealCardsHtml()` / `renderAll()` |
| 花合わせ・判定（4.5） | `resolveFieldPlacement(field, playerName, card, targetObj)` | 3枚マッチ・1〜2枚マッチ・場出し判定、仮ペア生成、ログ文生成 | `resolveSinglePlay()` / `hostApplyPlayHand()` / `hostHandleOnlineAction()`（`chooseDeckTarget`） |
| 花合わせ・判定（4.5） | `commitPendingFieldPlacement(container, res)` | `field` 更新と `pendingCaptures` 追記 | `resolveSinglePlay()` / `hostApplyPlayHand()` / `hostHandleOnlineAction()`（`chooseDeckTarget`） |
| 花合わせ・判定（4.5） | `flushPendingCapturesToPlayer(container, pIdx)` | `pendingCaptures` を獲得札へ一括回収し場から `pendingPair` を除去 | `playCard()` / `resumeFromTitle()` / `hostApplyPlayHand()` / `hostHandleOnlineAction()`（`chooseDeckTarget`） |
| 花合わせ・判定（4.5） | `formatBrokenTanText(color, isMe)` | 赤タン・青タン割れカットイン文言生成 | `playCard()` / `applyOnlineGameStateCore()` |
| 花合わせ・判定（4.5） | `evaluateTurnEndEvents(players, pIdx, brokenSet)` | 出来役 → 確定四光 → 割れ → チョン判定（順序厳守・`Set`/`Array`両対応） | `playCard()` / `hostFinalizeTurnAfterDeck()` |
| 花合わせ・判定（4.5） | `getNextActiveTurnIdx(players, declareOrder, curTurnIdx)` | 参加中プレイヤーの反時計回り次手番を算出 | `advanceTurn()` / `hostFinalizeTurnAfterDeck()` |
| UI・演出・手札操作（7） | `resolveTargetCardForPlay(field, card, source, isCpu)` | 3枚／2枚（人間選択）／1枚以上／場出しの合わせ先を決定 | `handleHumanHandCardTap()` / `resolveSinglePlay()` |
| UI・演出・手札操作（7） | `handleHumanHandCardTap(card)` | 手札2枚マッチ選択解除・切り替えと1人用／対人戦打牌ディスパッチ | `renderAll()`（`#my-hand` の `onclick`） |
| UI・演出・手札操作（7） | `captureAndHideMyHandCardRect(cardId)` | 自分の手札飛行開始座標取得＋`visibility: hidden` による並び維持 | `animatePlayStepOnDom()` |
| UI・演出・手札操作（7） | `animatePlayStepOnDom(viewPIdx, step, pendingPairs)` | 飛行→手札除去→仮ペア置換→3枚マッチ残り除去→場出しDOM追加（**`renderAll()` 不使用**） | `resolveSinglePlay()` / `playOnlineEventAnimation()` |
| UI・演出・手札操作（7） | `animatePendingPairsCapture(viewPIdx, capturedCards, pairEls, anchorEl, guardFn)` | 仮ペア380ms静止→回収飛行アニメーション | `playCard()` / `playOnlineEventAnimation()` |
| UI・演出・手札操作（7） | `showCardChoicePreview(card, sourceLabel)` / `hideCardChoicePreview()` | `#deck-drawn-preview` の表示・非表示 | `promptChooseFieldCard()` / `applyOnlineGameStateCore()` / `returnToTitle()` |
| 月末精算（4.5） | `detectRoundEndDekiyaku(players, activeIdxs)` | 終局時の四光 → フケ判定 | `finishRound()` / `hostFinishRound()` |
| 月末精算（4.5） | `settleRoundAndUpdateStats(players, oyaIdx, yearNum, monthNum, yearlyHistory, winnerIdx, dekiList)` | 出来役／88点・手役精算、持ち金・親・戦績・履歴更新 | `finishRound()` / `hostFinishRound()` |
| 月末精算（4.5） | `buildRoundSummaryBodyHtml(players, yearNum, monthNum, preNotes, summary)` | 月末精算モーダル見出し・テーブル・メモのHTML生成 | `finishRound()` / `showOnlineRoundEndModal()` |

---

# 明示的に仕様変更を指示しない限り変更・破壊してはいけない仕様

## 1. 通貨・基本進行（六高ルール）

* **通貨単位**：**1貫 = 6文**。内部の所持金 `mon`・収支 `preDelta` / `roundDeltas` はすべて **「文」単位の整数** で保持する。
  * 表示フォーマット：`formatMon(mon)`（符号付き、`0貫` / `+1貫3文` / `-2文`）、`formatAbsMon(mon)`（符号なし）。
  * 初期持ち金：`50 * 6`（300文 = 50貫）。
* **月・年の進行**：
  * 1年 = 12ヶ月（`monthNum: 1..12`）。背景フェルト色は `MONTH_THEMES[(state.monthNum - 1) % 12]` で月ごとに変化する。
  * 12ヶ月終了時は総決算モーダル（`showYearlySummaryModal(false)`）へ進み、持ち金・戦績を引き継いで2年目以降へ継続可能。
  * **破産終了**：月末精算後に `p.mon <= 0` のプレイヤーが1人以上いると即座に破産終了（`showYearlySummaryModal(true)`）。
* **親の決定と座席シャッフル**：
  * 1年目1月開始時：1人用（`startFromTitle()`）は自分を席0固定でCPU3人を `shuffle()`、対人戦（`hostStartOnlineGame()`）は4人全員を `shuffle(players)` し、`oyaIdx = Math.floor(Math.random() * 4)`。
  * 次月の親（`nextOya`）：**`preDelta`（事前収支）を除いた `roundDeltas[idx]` が最大のプレイヤー**。同率1位の場合は先に該当したプレイヤーが親となり、`stats.winCount` は `roundDeltas[idx] === bestDelta` の全員に加算する。
  * 2年目移行時：12月の勝者（`state.oyaIdx` / `roundSummary.nextOya`）のオブジェクトを保持したまま席順をシャッフルし、その勝者を2年目1月の親にする。
* **手番の進行方向（特殊条件：反時計回り）**：
  * 画面上部 `#cpu-bar` は `[3, 2, 1]` の順（左から 席3・席2・席1）、下部が 席0（自分）で描画される。
  * **手番は反時計回り**（`0 → 1 → 2 → 3 → 0`、画面上では 下→右→中央→左→下 の順）に進行する。
* **配札と山札**：
  * 親から `declareOrder = [0, 1, 2, 3].map(i => (oyaIdx + i) % 4)` の順（画面上は反時計回り：`0 → 1 → 2 → 3`）に各7枚（計28枚）、場札6枚、残り山札14枚。
  * おりた1名（または4番手「おり」）の手札7枚は山札に戻してシャッフルするため、花合わせ開始時の山札は21枚。
* **基準点**：**88点**。出来役なしで全員の手札が尽きた場合、参加3名は各自 `cardPoints(captured) - 88` 文を精算する。
* **ピキ（最終手番）バッジ**：参加3名が確定した後（`activeInOrder.length === 3`）に、参加3名のうち末尾（3番手）に水色の `ピキ` バッジを表示する（参加3名が確定する前の宣言中は `ピキ` バッジを表示しない）。

## 2. 札マスタと柳（雨：`month === 10`）の例外ルール

* `createDeck()` の構成（`month: 0..11` = 松・梅・桜・藤・菖蒲・牡丹・萩・芒・菊・紅葉・柳・桐、`col: 0..3`）：
  * 素点：`pika = 20`, `tane = 10`, `tan = 5`, `kasu = 1`。
  * 赤タン月：`[0, 1, 2]`（松・梅・桜）、青タン月：`[5, 8, 9]`（牡丹・菊・紅葉）。
  * 乾きピカ月：`[0, 2, 7, 11]`（松・桜・芒・桐）、全ピカ月：`[0, 2, 7, 10, 11]`。
  * 柳（`month === 10`）：`col=0: pika`（小野道風）、`col=1: tane (willowKasu: true)`、`col=2: tan (plain)`、`col=3: kasu`。
* **柳（雨）の特殊扱い**：
  * `isKasuLike(c)`：`c.type === 'kasu' || c.month === 10`（**素十六の判定では柳4枚すべてをカス扱い**）。
  * `fukePoints(cards)`：`c.month === 10 ? 1 : c.points`（**フケ判定では柳の札はすべて1点として計算し、20点以下でフケ成立**）。
  * **手役における柳札の複数解釈（`evaluateTeyakuCandidates(hand)`）**：
    * `willowNonKasu = hand.filter(c => c.month === 10 && c.type !== 'kasu')` に対して全ビットマスク（`1 << willowNonKasu.length`）を総当たりし、`evaluateTeyakuWithMask(hand, asKasuSet)` で全解釈を列挙・重複排除・スコア降順ソートする。
    * ただし `キンキラ` のみ `realKasuCount === 0`（純粋な `c.type === 'kasu'` が0枚）で判定する。
    * 1つのマスクで複数手役が同時成立した場合は `(b.kan - a.kan) || ((a.cond ? 1 : 0) - (b.cond ? 1 : 0))` で最優先の1つのみ返す。
    * 有効な候補（`c.length > 0`）が2つ以上ある場合、人間プレイヤーには必ず `promptChooseTeyaku(validCands)` を表示して選ばせる（1人用は `startMonth()` 内、対人戦は `phase === 'chooseTeyaku'` + `pendingTeyakuPicks`）。`赤` で柳タンを含む場合は「柳タンを公開／柳タンを伏せる」のラベルを出し分ける。

## 3. 手役一覧・公開ルール・精算条件

| 手役名 | 貫数 | 成立条件（精算時含む） | 公開札（`revealIds`） | 表示・精算の特殊ルール |
| :--- | :---: | :--- | :--- | :--- |
| カラス | 5貫 | カス7枚 / `cond: 'under88'` | 全7枚 | 出来役終了時は無効。通常終了時 `pts >= 88` で無効 |
| ピカ一 | 5貫 | ピカ1・カス6 | カス6枚 | **`getTeyakuDisplayOrder()` で伏せ札1枚を中央に配置** |
| 十一 | 4貫 | タネ1・カス6 | カス6枚 | 公開札左寄せ・伏せ札右寄せ |
| タン一 | 4貫 | タン1・カス6 | カス6枚 | **伏せ札1枚を `.sideways` クラスで横向き（90度回転）表示** |
| 赤 | 3貫 | タン2以上かつ `tan + kasu === 7` | 通常カス優先で最大5枚（`pickKasu`） | 柳タンをカス扱いするかで公開札が変わる |
| キンキラ | 5貫 | `realKasuCount === 0` / `cond: 'over88'` | 全7枚 | 出来役終了時は無効。通常終了時 `pts < 88` で無効 |
| 手四 | 6貫 | 同月4枚 | 同月4枚 | \- |
| 三・三・一 | 6貫 | 3枚・3枚・1枚 | 3枚×2の6枚 | \- |
| 二・二・三 | 6貫 | 3枚・2枚・2枚 | 全7枚 | \- |
| 喰付 | 5貫 | 2枚組が3つ以上 | 2枚×3の6枚 | \- |
| 三本 | 3貫 | 同月3枚（単独） | 同月3枚 | **同月4枚をすべて獲得すると `三本・飛び込み` になり +1貫（計4貫）**。`formatTeyakuDisplay(p)` で対局中もリアルタイムにバッジ表記が変わる |
| ゾロ(...) | 出来役と同貫数 | 手札7枚で赤タン/青タン/四光/五光 | 該当構成札のみ | `evaluateDekiyaku(hand, true, false)` で判定 |

* 手役精算は参加3名間で行う（手役保持者が他2名から各 `effKan * 6` 文を受け取り、本人は `+mon * 2`、他2名は `-mon`）。
* 手役公開時の札の並び順は、1人用・対人戦の公開モーダル、他プレイヤーBOX、自分の手札の**すべてで `getTeyakuDisplayOrder(p)` を使用**する。

## 4. 宣言（「いく／おりる」）とおり（「買う／タダおり」）

* `declareOrder` の0〜2番手（`declareStep = 0, 1, 2`）が順に「いく／おりる」を宣言。
  * 「おりる」の支払いコスト：`costKan = declareStep + 1`（1番手：各1貫、2番手：各2貫、3番手：各3貫）を他3名全員へ支払う（`mon` と `preDelta` を更新）。
  * 誰か1人がおりた時点で参加者が3名になり、宣言フェーズ終了（おりた人の手札は山札へ戻してシャッフル）。
* 3名全員が「いく」した場合、親から4番手（`declareOrder[3]` = **おり**）は花合わせに参加できず自動的におりる：
  * **おり（4番手）に手役がある場合**：`buyMon = Math.round((sumKan * 6) / 2)`（手役貫数の半額）を参加3名から各々徴収。公開札は `partialOnlyNames`（`三本`, `手四`, `喰付`, `二・二・三`, `三・三・一`, `ゾロ(赤タン/青タン/四光/五光)`）のみ `revealIds` を公開、それ以外は全7枚公開。
  * **おり（4番手）に手役がなく、光・赤短・青短が2枚以上ある場合**：`buyMon = valueCards.length * 3`（1枚につき3文 = 0.5貫）を各々徴収し、該当札を公開。
  * **上記以外**：タダおり。
* **表記ルール**：
  * おり（4番手）「買う」モーダルのタイトルは、自分がおり（4番手）なら「買ってもらう」、他人がおり（4番手）なら「買う」。
  * 対人戦の上部ステータスログ（`gs.lastLog`）は全員共通文字列のため「買う」で統一。
  * モーダル内に案内文「以下の公開札を含む手札は山札に混ぜられます。」を1人用・対人戦共通で表示する。

## 5. 出来役・確定四光・赤青タン割れ・チョン・影札

* **出来役（`evaluateDekiyaku(cards, isTeyakuCheck, isRoundEnd)`）**：
  * タン系（排他）：`赤タン`（8貫） / `青タン`（8貫） / `七タン`（8貫）
  * 光系（排他）：`五光`（16貫） / `四光`（12貫・乾きピカ4枚。通常プレイ中は `isTeyakuCheck || isRoundEnd` のみ返却）
  * その他（`!isTeyakuCheck`）：`素十六`（`16 + (kasuCount - 16)` 貫）、`フケ`（20貫・`isRoundEnd && fukePoints(cards) <= 20`）
  * 出来役成立時の精算：勝者が参加他2名から各 `winKan * 6` 文（勝者 `+winMon * 2`、他2名 `-winMon`）。
* **四光の途中確定（`findConfirmedShikoWinnerIdxForPlayers`）**：
  * 誰かが乾きピカ4枚を保持している状態で、**別プレイヤーが柳ピカ（小野道風：`month === 10`）を獲得した瞬間**に五光の目が消えるため、その場で四光成立として即ラウンド終了する。
* **ターン終了時のチェック順序（厳守・デグレ注意）**：
  1. `evaluateDekiyaku(p.captured, false, false)`（出来役成立）
  2. `findConfirmedShikoWinnerIdxForPlayers()`（確定四光）
  3. **赤タン・青タン割れ判定**（参加者のうち2人以上が赤タン/青タンを1枚以上獲得したら `brokenShown` に `'red'` / `'blue'` を追加しカットイン表示。自分が割ったときは「〜を割った！」、他人が割ったときは「〜が割れた！」）
  4. **チョン（あと1枚）判定**（`p.hand.length > 0` のときのみ `evaluateChonForPlayers()` を実行。**割れ判定の後に実行しないと、割れた直後にチョンが誤爆する**）
* **チョン条件（`evaluateChonForPlayers`）**：
  * 赤タン2枚（`!brokenSet.has('red')`）、青タン2枚（`!brokenSet.has('blue')`）、七タン6枚（他者タン計 `< 4`）、五光4枚（他者ピカ0）、四光3枚（他者乾きピカ0）、素十六15枚。
* **ミニ札エリアの「影札」表示（`getChonShadowCards`）**：
  * 冒頭条件は **`state.phase !== 'play' && state.phase !== 'chooseDeckTarget'`**（山札2枚マッチ選択中に影札が一瞬消えないようにするため）。
  * 赤タン影・青タン影は未割れかつ未取得月がある間表示。四光影・五光影は誰かがチョンしているときのみ未取得ピカ月の非ピカ札を表示。

## 6. 花合わせ・アニメーション・2枚マッチ・3枚マッチ（過去にデグレ多発）

* **3枚マッチ（4枚総取り）**：場に同月3枚があるときは場札選択を出さず自動4枚総取り。アニメーション側では対象1枚目を `.pending-pair-slot` に置換すると同時に、`step.matchedIds` に含まれる残り同月2枚も場から即座に `remove()` してから4枚まとめて回収する。
* **手札2枚マッチの選択キャンセル・切り替え**：
  * `promptChooseFieldCard()` は `activeFieldChoiceCancel` / `activeFieldChoiceCardId` を保持する。
  * 2枚マッチ選択中に**同じ手札を再タップで選択解除**、**別の手札タップで前の場札選択をキャンセルして新しい手札で続行**する。
  * `handleHumanHandCardTap()` と `resolveTargetCardForPlay()` で選択を完了させてから1人用 `playCard()` / 対人戦 `sendOnlineAction()` を呼ぶため、1人用 `playCard()` では飛行中のみ `state.isAnimating = true` でロックする。
* **山札2枚マッチ時の仮ペア維持（`chooseDeckTarget`）**：
  * 手札が場札にマッチし、さらに山札も2枚マッチになった場合、手札分を先に回収せず `pendingCaptures` および場上の `.pending-pair-slot` として残したまま選択へ移行し、山札の合わせ先が決まったタイミングで**手札分と山札分をまとめて獲得・回収**する（対人戦では `hostApplyPlayHand()` で山札を先読みし、`holdPending: true` と `extraCaptured` で同一挙動を再現）。
* **自分の手札からの飛行アニメーションと並び維持**：
  * 自分の手札要素には `data-hand-card-id="${c.id}"` を付与する。
  * 自分の手札（`pIdx === 0 && source === 'hand'`）を出すときは、アニメーション開始前に `captureAndHideMyHandCardRect()` で `#my-hand [data-hand-card-id="${card.id}"]` の `getBoundingClientRect()` を `startRectOverride` として `animateCardPlay()` へ渡し、**飛行中は該当要素を `visibility: hidden` にして元の空きスペースを保持（並びを詰めない）**。飛行完了後に手札から削除して詰める。
  * **重要（対人戦固有の過去バグ注意）**：`animatePlayStepOnDom()` / `playOnlineEventAnimation()` 内で手札着地直後に **`renderAll()` を呼んではいけない**。呼ぶと `#field-area` が再描画されて仮ペア置換用の `targetEl` が失われ、2枚重なる表示（`.pending-pair-slot`）が出なくなる。代わりに `#my-hand [data-hand-card-id=...]` のみ直接 `remove()` し、場札DOMを直接 `.pending-pair-slot` へ `replaceWith()` する。
* **アニメーション間隔と4倍速早送り**：
  * 手札着地→山札開始の間：`wait(speedMs(320))`（1人用・対人戦共通）。
  * 場での仮ペア静止→回収開始の間：`wait(speedMs(380))`。
  * `isFastForward()`：1人用は `state.players[0].folded`、対人戦は人間プレイヤー全員が `folded` のとき `true` になり、`speedMs(ms)` が `Math.round(ms / 4)` の4倍速になる。

## 7. COM AI 仕様（`Ver 2.2`）

* **難易度設定（`cpuLevel`）**：`'weak'`（よわい・青ボタン・`太郎 / 次郎 / 花子`）、`'normal'`（ふつう・緑ボタン・`健太 / 美咲 / 大輔`、デフォルト）、`'strong'`（つよい・赤ボタン・`源五郎 / お凛 / 鉄蔵`）。
* 対人戦ではホストの `cpuLevel` でCPUが思考する。
* **おりる判断（`decideCpuDeclare(player, field, costKan, level)`）**：
  * 全難易度共通：手役ありなら絶対におりない（`return false`）。
  * `weak`：`pts < 35 && Math.random() < 0.35`。
  * `normal`：場のピカを取れる、または手札＋場に赤タン/青タンが2種以上見えていればいく。それ以外はコスト別に閾値・確率を下げる（1貫：`pts < 32 && 55%`、2貫：`pts < 22 && 25%`、3貫：`pts < 16 && 10%`）。
  * `strong`：`score = pts + ピカ枚数*14 + (赤/青タン2種以上?18:枚数*5) + (場ピカ取得可?26:0) + 場マッチ手札枚数*6` を算出し、コスト別閾値（1貫:`36`, 2貫:`22`, 3貫:`12`）未満ならおりる。
* **花合わせ打牌（`chooseCpuHandCard(pIdx, players, field, brokenSet, level)`）**：
  * `weak`：場と合う札の先頭、なければランダム。
  * `normal` / `strong`：全手札をスコア評価して最大を選択。
    * マッチ時：`30 + takePts * 1.4`、ピカ `+35`、未割れ赤/青タン `+28`（自陣手札＋取り札に同色月2枚以上で `+16`）、3枚マッチ `+40`。`strong` は相手チョン中の赤/青タン割りにさらに `+45`。
    * 非マッチ（捨て札）時：`-card.points * 1.2`、ピカ `-45`、未割れ赤/青タン影は相手チョン中 `-120`／通常 `-50(strong)` or `-35(normal)`。
    * `strong` 専用：
      * `countUnseenInMonth()` で未確認の同月札枚数を数え、捨て札リスク `-unseen * (pika:18, tan:8, other:3)` を減点。
      * **素十六モード**（`aimSujuroku`）：自分取り札＋手札の `isKasuLike` 合計が11枚以上で発動。カス獲得 `+22`、非カス捨て `+6`。
      * **フケモード**（`aimFuke`）：残手札4枚以下 かつ `fukePoints <= 16` かつ ピカ未取得で発動。10点以上札の獲得に `-40`。

## 8. 音声・カットイン演出

* すべてのボタンクリック（`mute-btn` と `disabled` 除く）で `document` キャプチャリスナーにより `playCardSound('slap')` が鳴る。
* 月開始時に配札音 `playCardSound('deal')` を 70ms 間隔で4回鳴らす（対人戦は `online.lastDealSoundKey` で1月1回に制限）。
* 精算画面のジングル：破産=`playBustedSound()`、出来役終了=`playDekiyakuSound()`、通常終了=`playTaikoOnlySound()`（対人戦は `online.lastSoundRoundKey` で1月1回に制限）。
* 出来役カットイン（`showDekiyakuCutin`）は自動では閉じず「確認」ボタンまたは背景タップで閉じる（`.dekiyaku-banner-hold`）。`getCutinThemeByNames()` で赤タン=rose / 青タン=blue / 七タン=purple / 複数役・光系=amber の配色に分岐。

---

# データ構造と状態管理

## 1. ローカル描画・1人用正本 `state`

対人戦時は `applyOnlineGameStateCore(gs)` がサーバーの座席インデックスを `rot(idx) = (idx - online.mySeatIdx + 4) % 4` で回転させ、**常に `state.players[0]` が自分になるようマッピング**する。

```js
state = {
  yearNum: 1,              // 年数（1〜）
  monthNum: 1,             // 月（1〜12）
  oyaIdx: 0,               // 親のインデックス（0〜3）
  preNotes: [],            // 事前収支メモ（おりる・買い・タダおり）
  yearlyHistory: [         // 月末持ち金履歴
    { year: 1, month: 1, monsByName: { 'あなた': 300, ... } }
  ],
  phase: 'init',           // 'init'|'chooseTeyaku'|'declare'|'oriBuy'|'reveal'|'play'|'chooseDeckTarget'|'roundEnd'|'gameEnd'
  turnIdx: 0,              // 現在手番（0〜3）
  declareOrder: [],        // 親から反時計回り（画面上）の席順配列（長さ4）
  declareStep: 0,          // 宣言進行度（0〜3）
  deck: [],                // 山札（Card[]）
  field: [],               // 場札（Card | { id: 'pair-...', pendingPair: [baseCard, topCard] }）
  pendingCaptures: [],     // 仮ペア回収待ち [{ targetId, cards: Card[] }]
  brokenShown: new Set(),  // 割れ済み色 Set<'red'|'blue'>
  isAnimating: false,      // 1人用アニメーションロック
  players: [               // 長さ4のプレイヤー配列
    {
      name: 'あなた',
      isCpu: false,
      clientId: null,      // 対人戦の人間のみ設定
      mon: 300,            // 現在持ち金（文）
      startMon: 300,       // 月開始時持ち金（文）
      hand: [],            // 手札（Card[]）
      captured: [],        // 取り札（Card[]）
      folded: false,       // おりた／4番手「おり」で不参加フラグ
      teyaku: [],          // 確定手役 [{ name, kan, cond?, month?, revealIds }]
      teyakuCandidates: [],// 柳札解釈の全候補
      revealedIds: new Set(), // 公開札ID（DB上は Array）
      chonShown: new Set(),   // カットイン表示済みチョン名（DB上は Array）
      preDelta: 0,         // 月内の事前収支（文）
      stats: { winCount, teyakuCount, teyakuMon, dekiyakuCount, dekiyakuMon, buyCount, buyMon }
    }
  ]
}
```

## 2. オンライン管理オブジェクト `online`

```js
online = {
  clientId,              // localStorage 'hanafuda88_client_id'
  playerName,            // localStorage 'hanafuda88_player_name'
  roomId,                // 4桁数字文字列
  roomRef,               // Firebase Reference: rooms/{roomId}
  membersListener,       // rooms/{roomId}/members の on('value') ハンドラ
  gameStateListener,     // rooms/{roomId}/gameState の on('value') ハンドラ
  actionsListener,       // rooms/{roomId}/actions の on('child_added') ハンドラ
  isHost: false,         // membersList[0].id === clientId
  inGame: false,
  mySeatIdx: 0,          // gameState.players 内での自分の席インデックス
  membersList: [],       // [{ id, name, ready, joinedAt }]（joinedAt昇順）
  latestGameState: null, // 最新のサーバー gameState
  cpuTimer: null,        // ホスト用CPU思考タイマー
  lastAnimatedEventId: 0,// 再生済み lastEvent.id
  skipNextEventAnim: false, // 再入室直後の古いアニメ・カットインスキップフラグ
  isProcessingState: false, // applyOnlineGameState 直列処理ロック
  queuedGameState: null, // 再生中に届いた最新スナップショット保持
  lastSoundRoundKey: '', // 精算ジングル二重再生防止キー (`year-month`)
  lastDealSoundKey: '',  // 配札4連音二重再生防止キー (`year-month`)
}
```

## 3. `localStorage` キー一覧

| キー名 | 保存内容 | 用途 |
| :--- | :--- | :--- |
| `hanafuda88_save_v1` | `state` のJSON（`Set` は配列変換、`isAnimating: false`） | 1人用モードの自動保存（`renderAll()` 末尾で保存） |
| `hanafuda88_last_mode_v1` | `{ mode: 'solo' \| 'online', roomId, updatedAt }` | タイトル画面の「続きから再開する」判定 |
| `hanafuda88_cpu_level_v1` | `'weak' \| 'normal' \| 'strong'` | COM難易度設定 |
| `hanafuda88_client_id` | `'p_' + ランダム8文字` | 対人戦のプレイヤー識別子 |
| `hanafuda88_player_name` | 文字列（最大10文字） | 対人戦ロビーのデフォルト表示名 |

## 4. Firebase Realtime Database スキーマ

```text
rooms/
  {roomId}/                  # 4桁の数字（/^\d{4}$/）
    members/
      {clientId}/            # onDisconnect().remove() を登録
        name: string
        ready: boolean
        joinedAt: ServerValue.TIMESTAMP
    actions/
      {pushId}/              # 非ホストが push、ホストが child_added で処理後即 remove()
        type: 'chooseTeyaku'|'declare'|'ackBuy'|'ackReveal'|'playCard'|'chooseDeckTarget'|'nextMonth'|'chooseEndAction'|'ackEndAction'
        clientId: string
        ts: number
        ...（action固有パラメータ）
    gameState/               # ホストが hostPushGameState() で丸ごと set()
      yearNum, monthNum, oyaIdx, preNotes, yearlyHistory,
      phase, turnIdx, declareOrder, declareStep,
      deck, field, pendingCaptures, brokenShown,
      pendingTeyakuPicks: number[],
      oriInfo: { oriIdx, each, totalBuy, reasonText, highlightIds } | null,
      deckChoice: { playerIdx, drawnCard, matchIds } | null,
      onlineAcks: string[],  # 確認済み clientId 配列
      endChoice: 'nextYear' | 'reset' | null,
      roundSummary: { winnerIdx, dekiList, headerMsg, roundDeltas, baseDeltas, teyakuDeltas, teyakuNotes, nextOya, isDekiyakuEnd } | null,
      lastEvent: {
        id: number,
        playerIdx: number,
        holdPending?: boolean,
        steps: [{ source, card, targetCard, matchedIds?, captured }],
        extraCaptured?: Card[],
        dekiCutin?: { playerIdx, playerName, dekiList, captured },
        broken?: [{ color: 'red'|'blue', capturerIdx }],
        chons?: { playerIdx, playerName, names: string[] }
      } | null,
      lastLog: string,
      players: [...],        # 配列化（revealedIds / chonShown は Array）
      updatedAt: number
```

## 5. リロード・通信切断・タブ復帰時の復旧仕様

* **1人用リロード復帰（`resumeFromTitle()`）**：
  * `pendingCaptures` が残っていたら現在手番プレイヤーの `captured` に強制回収し、`field` から `pendingPair` を除去してから各フェーズ（`declare` / `reveal` / `play` / `roundEnd`）を再開する。
* **対人戦リロード復帰**：
  * `LAST_MODE_KEY` に `mode === 'online'` と4桁 `roomId` が残っていれば、タイトルの「続きから再開する」で `joinOnlineRoom()` を自動実行。
  * `existingGs.players` に自分の `clientId` が含まれていれば途中復帰を許可（部外者は「この部屋はすでに対局中のため入室できません。」で拒否）。
  * 入室時に `online.skipNextEventAnim = true` を立て、古い `lastEvent` のアニメ・カットインを再生せず即最新盤面を描画する。
* **モバイルのタブ切り替え・スリープ復帰対策**：
  * `onDisconnect().remove()` で `members/{clientId}` から一時削除され `online.isHost` が `false` に落ちてボタンが効かなくなる問題への対策として、`ensureOnlineMemberPresence()` を実装済み。
  * `visibilitychange`（`visible` 復帰時）、`window.addEventListener('online')`、および `membersListener` 内で `online.inGame && !val[online.clientId]` を検知した際に自動再登録する。
  * さらに `sendOnlineAction()` でも `!online.membersList.some(m => m.id === online.clientId)` の場合はローカルホスト処理をフォールバック実行する。
* **ホスト切断時の自動引き継ぎ**：
  * `membersListener` で `!wasHost && online.isHost && online.inGame && online.latestGameState` を検知した場合、`scheduleOnlineCpuIfNeeded(online.latestGameState)` を呼んで停止中のCPUタイマーを再起動する。
* **部屋の自動解放条件**：
  * `joinOnlineRoom()` 時に `memberCount === 0 && existingGs.updatedAt && (Date.now() - existingGs.updatedAt > 5 * 60 * 1000)` を満たす場合のみ `roomRef.remove()` で古い部屋を破棄する（タイマーでの自動削除ではなく次回入室時チェック）。

---

# 既知の課題・バグ・今後の実装予定

## 既知の課題・潜在バグ

1. **人間プレイヤー名とCPU名の重複による履歴・総決算の衝突リスク**
   * 待機部屋では人間同士の名前重複を `isDupName` で弾いているが、人間がCPU名（`太郎 / 次郎 / 花子 / 健太 / 美咲 / 大輔 / 源五郎 / お凛 / 鉄蔵`）と同名で入室した場合、CPUと名前が重複する可能性がある。
   * `yearlyHistory` の `monsByName[p.name]`、`showYearlySummaryModal()`・`downloadSummaryCsv()` の `pByName[p.name]` が**名前をキー**にしているため、重複すると履歴・戦績・CSVが上書き破損する（将来的には座席インデックスまたは `clientId`/一意ID基準にするか、CPU名生成時に人間名と被らないよう回避するのが望ましい）。
2. **対人戦の部屋解放が空きにくいケース**
   * 無人（`members=0`）かつ5分経過後の次回入室時のみ解放されるため、誰かがタブを閉じずに残っていると部屋が占有されたままになる。現状は Firebase コンソールからの手動削除で運用するため仕様据え置き。
3. **対人戦の2枚マッチ選択・手札タップ時の通信遅延連打ガード**
   * `handleHumanHandCardTap()` は対人戦での送信直前にローカル操作ロック（`state.isAnimating` 等）を立てないため、通信遅延が大きい環境で連打すると同一アクションが複数回送信される可能性がある（ホスト側で `p.hand.findIndex(c => c.id === cardId) < 0` により2回目以降は無視されるが、UI上の連打抑止は薄い）。
4. **対人戦でのホスト交代時の `cpuLevel` 同期**
   * `cpuLevel` は各クライアントの `localStorage` のみで管理しており、`gameState` には保存していない。そのため対局中にホストが切断して別クライアントへ移ると、新ホストの `cpuLevel` 設定でCPUが動く。
5. **破産終了・12ヶ月終了の精算モーダル表示中にリロードした場合**
   * 対人戦では「タイトルへ戻る」を押すまで `LAST_MODE_KEY` が残るため、精算画面のままリロードすると終了済みの部屋へ再入室する。
6. **Firebase セキュリティルールおよび Google Cloud APIキー制限**
   * `[要確認：Firebaseコンソール上の Realtime Database ルール、および Google Cloud Console のリファラー制限が本番設定済みかどうか]`

## 今後の実装予定・テスト予定

* 複数人（2〜4人の実機）でのオンライン対人戦 本格テストプレイの実施と、そこで発見されたバグ修正。
* テストプレイの結果に応じた COM AI（`ふつう` / `つよい`）のスコア重み微調整。
* 必要に応じて上記の潜在バグ（CPU名との名前衝突回避、`cpuLevel` の `gameState` 共有など）の改修。

---

# AIエージェントへの開発・回答ルール

* **返答、作業計画、コード内コメントはすべて日本語で行うこと。**
* **コードを編集する前に必ず作業計画と変更対象箇所（関数名・影響フェーズ）を提示し、承認を得ること。**
* **1回の変更は最小限の差分にとどめ、指示していない箇所のリファクタリングや機能削除を勝手に行わないこと。**
* **テストを通すために既存ルールを緩めたり、例外処理（柳札の複数解釈、確定四光、割れ→チョン判定順、仮ペア維持など）を省いたりしないこと。**
* **バグ修正時は「原因の特定 → 修正案 → 影響範囲の確認」の順で説明すること。**
* **単一ファイル構成（`index.html`）を維持すること**（勝手に別 `.js` / `.css` ファイルへ分割しない）。
* **1人用モードと対人戦モードは進行制御が分かれている**（例：`startMonth` vs `buildOnlineMonthState`、`playCard` vs `hostApplyPlayHand` / `playOnlineEventAnimation`、`finishRound` vs `hostFinishRound`）ため、ルールや演出を修正する際は**共通関数群（セクション3 / 4.5 / 7）を活用しつつ、必ず両モードの呼び出し元への反映要否を確認すること**。
* **`index.html` を編集する前に、毎回 `backup/` フォルダへバックアップ（例：`backup/index_YYYYMMDD_HHMM_before_<作業名>.html`）を保存してから編集すること**（GitHub 公開時は `backup/` をアップロード対象外とする）。