# TODO

> [!IMPORTANT]
> **Always keep this list sorted by Priority (High > Medium > Low).**

**Legend**:

- **Priority**: 🚨 High | ⚠️ Medium | 💡 Low | 🤖 Agent
- **Type**: ✨ Feature | 🔧 Refactor | 🐛 Bug | ⚡ Performance | 📦 Infra | 📚 Docs | ✅ Check | ❓ Quest
- **Scope**: [S] 1-2 files | [M] 3-5 files | [L] 6+ files | [I] Idea/Research

---

## Active

- [ ] 🚨🐛[M] 入力境界の実行時バリデーション: `importData` (storage.ts:465) と `getGroupsFromFirebase` (firebase.ts:124) が型アサーションのみで、不正/破損データが 3-way merge 経由で全デバイスに伝播し得る。共通の型ガード（`id`/`title`/`items` 必須、`url` は http/https のみ許可）を追加。restore 時の `chrome.tabs.create` / `chrome.windows.create` への防御も兼ねる。

- [ ] ⚠️🐛[S] `processRemoteData` の並行実行ガード: storage.ts:408-413 で `localWriteInProgress` 解除後、Firebase callback 直接実行と `processPendingRemoteData` が並行し得る（await 境界で interleave）。mutex/直列キューで `processRemoteData` を直列化。
- [ ] ⚠️🔧[M] `sync.ts` デッドコード解消: 本番コードから未参照（`sync.test.ts` のみが import）。ARCHITECTURE.md 記載の retry/exponential backoff は実質無効化されている。`storage.ts` の sync ロジックへ統合して retry を復活させるか、削除してドキュメント修正するかを判断。
- [ ] ⚠️🐛[S] DnD グループ並び替えの pinned 境界チェック: useDashboardDnD.ts:115-121 が `arrayMove` + order 再割当のみで、logic.ts の `reorderGroup`（境界チェック付き、PR #35 で抽出済み）を使っていない。pinned↔unpinned 跨ぎドラッグで order 不整合の可能性。`reorderGroup` を再利用する。
- [ ] ⚠️🔧[S] Firebase REST の auth トークンを URL クエリからヘッダーへ: firebase.ts:112 の `?auth=${token}` はログ/履歴に残るリスク。RTDB REST が `Authorization: Bearer` + ID token をサポートするか検証の上移行。

- [ ] 💡🔧[S] `App.tsx` named export 化: `export default App` (App.tsx:13) が CLAUDE.md の「named exports のみ」に違反。main.tsx の import も更新。
- [ ] 💡🔧[S] pinned-first ソートロジックの重複統合: useGroups.ts:21 / useKeyboardNav.ts:108,129 / useDashboardDnD.ts:168 に同一の「pinned→order ソート」が4箇所重複。logic.ts に純粋関数として抽出して共有。
- [ ] 💡🔧[S] `constants.ts` 整理: 全5定数が本番コード未使用。`STORAGE_KEY`('staaaash-storage') は storage.ts の `LOCAL_STORAGE_KEY`('staaaash_groups') と値も不一致、`DND_TYPE_*`('group'/'tab') はコード直書きの 'Group'/'Tab' と大文字小文字も不一致。削除するか参照に統一。
- [ ] 💡🔧[S] GroupCard.tsx:145 の無意味な三項演算子 `group.collapsed ? "h-auto" : "h-auto"` を削除（または意図した高さ制御を実装）。
- [ ] 💡✅[S] `formatRelativeTime` テスト追加: utils.ts:9 の時間帯境界（分/時間/昨日判定の重複ロジック/7日/月跨ぎ）。現状テストゼロで i18n キーの取り違えに気づけない。
- [ ] 💡✅[M] firebase.test.ts 正常系拡充: auth モックが常に `currentUser: null` のため token 有効パスが全滅。`getGroupsFromFirebase`（200/null/4xx/network error）、`saveGroupsToFirebase`（成功/失敗 throw）、`signInWithGoogle` 成功系をカバー。
- [ ] 💡✅[M] useKeyboardNav テスト拡充: 現6件のみ。Enter/⌘Enter/Delete/P/Shift+矢印（タブ並び替え・グループ間移動・グループ並び替え）/←→/⌘F が未カバー。
- [ ] 💡📚[S] ARCHITECTURE.md 更新: sync.ts の扱い（デッドコード）、Key Modules の不足（firebase.ts, migration.ts）、Sync Strategy の記述を実装（storage.ts 内の startSync/stopSync）に合わせる。sync.ts 解消タスクとセットで。
- [ ] 💡❓[I] index.css カスタム CSS と CLAUDE.md の矛盾解消: `@layer components`（empty-state-bg, card-enhanced 等7クラス）が「no custom CSS files」と矛盾。Tailwind ユーティリティ化するか、CLAUDE.md を「@layer 許可」に更新するか方針決定。
- [ ] 💡❓[I] OAuth implicit flow → code+PKCE 移行調査: firebase.ts:40 の `response_type=token` は deprecated (RFC 9700)。`launchWebAuthFlow` での PKCE 対応可否と Google クライアントタイプ制約を調査。

---

## ✅ Done

- [x] 🚨✨[H] グループ作成時にタイトル入力欄が画面中央にスクロールされる: `GroupCard.tsx` の `autoFocusName` useEffect内にスクロール処理を追加し、`element.scrollIntoView({ behavior: 'smooth', block: 'center' })` を呼び出す。`prefers-reduced-motion`対応含む。[詳細設計](../plans/radiant-stargazing-haven.md) - PR #77

- [x] 🚨🐛[S] 古いローカルデータによるFirebase上書き防止: 3-way mergeでstaleness検出をoverlapping groups比較に変更。extension reload後のデータ消失を防止。[PR #70](https://github.com/mtskf/Staaaash/pull/70)

- [x] ⚠️🐛[S] グループマージ時のタブ消失: ドラッグ中のFirebase syncによるrace conditionを修正。storage.get()で最新データを取得してからマージ実行。[PR #68](https://github.com/mtskf/Staaaash/pull/68)

- [x] ⚠️🐛[S] Pinnedグループ削除時のフリッカー修正: storage.setでBase更新をFirebase sync完了後に移動。3-way mergeが削除を正しく検出できるように。[PR #67](https://github.com/mtskf/Staaaash/pull/67)

- [x] ⚠️🔧[S] PIN操作時のグループ位置: PinしたらPINNEDリストの最後に、Unpinしたらコレクションのトップに追加。[PR #66](https://github.com/mtskf/Staaaash/pull/66)
- [x] ⚠️🐛[M] PINされたグループをマージしたらマージ元が削除されない: 3-way mergeでLocal Deletionを検出し、Firebaseに反映。[PR #65](https://github.com/mtskf/Staaaash/pull/65)
- [x] 💡✨[S] PINしたアイテムはリストアしてもCollectionに残る。[PR #64](https://github.com/mtskf/Staaaash/pull/64)
- [x] 💡✨[S] 同期ステータス表示: Firebase同期中/完了/エラーを示すインジケータをヘッダーに追加。[PR #61](https://github.com/mtskf/Staaaash/pull/61)

- [x] 💡✅[S] `migration.ts` テスト追加: `migrateAddUpdatedAt` の正常/異常パターン (6 tests)。 [PR #60](https://github.com/mtskf/Staaaash/pull/60)
- [x] 💡🔧[S] i18n残り: `AuthButton.tsx` と `formatRelativeTime` のハードコード文言を `messages.json` へ移行。 [PR #56](https://github.com/mtskf/Staaaash/pull/56)
- [x] 💡✨[S] Favicon欠落時のフォールバック: `TabCard` で `favIconUrl` が無い/読込エラー時にデフォルトアイコンを表示。 [PR #55](https://github.com/mtskf/Staaaash/pull/55)
- [x] ⚠️✨[S] Undo削除: グループ/タブ削除後に5秒間「元に戻す」トーストを表示。誤削除防止。 [PR #54](https://github.com/mtskf/Staaaash/pull/54)
- [x] ⚠️✨[M] UX強化: Empty state/Pinned/Collections の視覚階層を改善。淡いグラデ/アイコン/カード影でリッチ化。 [PR #53](https://github.com/mtskf/Staaaash/pull/53)
- [x] 💡🔧[M] テストの `any` 型を適切な型に置換。`GlobalWithChrome`, `ChromeStorageLocal`, `User` 型を追加。 [PR #47](https://github.com/mtskf/Staaaash/pull/47)
- [x] 💡🐛[S] GroupCard.tsx setTimeout にcleanup関数を追加。メモリリークを防止。
- [x] 🚨🔧[S] ESLint修正: Fast Refresh違反、空interface、useEffect内setState、未使用変数を修正。badge/button/input/kbd/Dashboard/storage 各ファイル。
- [x] 💡🔧[M] テストカバレッジ拡充: `useAuth.ts` (8 tests), `GroupCard.tsx` (15 tests), `firebase.ts` (5 tests) を追加。合計28テスト追加で108テストに。
- [x] 💡✨ UI文言 i18n 完了: 残りのハードコード文言を `messages.json` に追加し `t()` で参照。Dashboard, DashboardHeader, GroupCard を更新。
- [x] ⚠️🔧 `initFirebaseSync` ref-counting テスト追加: 複数サブスクライバの追加/削除で start/stop が正しく呼ばれることを検証。 [PR #42](https://github.com/mtskf/Staaaash/pull/42)
- [x] 💡🔧 `initFirebaseSync`: ref-counting パターンを実装。複数コンシューマーがサブスクライブ可能に。最後のサブスクライバーがアンサブスクライブしたときのみクリーンアップ。 [PR #42](https://github.com/mtskf/Staaaash/pull/42)
- [x] 💡🐛 `constants.ts`: `chrome.runtime` 参照にガードを追加し、テスト環境での例外を防止。テストも追加。 [PR #41](https://github.com/mtskf/Staaaash/pull/41)
- [x] 💡✨ i18n対応基盤: `chrome.i18n` ラッパー作成、`messages.json` 導入、コンポーネントのハードコードテキスト置換。 [PR #39](https://github.com/mtskf/Staaaash/pull/39)
- [x] ⚠️❓ migration.ts調査: `migrateToFirebase` は存在せず (`migrateAddUpdatedAt` が使用中)。対応不要。 [PR #38](https://github.com/mtskf/Staaaash/pull/38)
- [x] ⚠️✨ useGroups: `chrome.storage.onChanged` でライブ更新を追加。 [PR #38](https://github.com/mtskf/Staaaash/pull/38)
- [x] ⚠️🔧 GroupCard: `newTitle` を外部更新と同期。 [PR #38](https://github.com/mtskf/Staaaash/pull/38)
- [x] 💡🐛 useGroups: `updateGroupData` 失敗時にストレージからリロードして整合性を復元。 [PR #38](https://github.com/mtskf/Staaaash/pull/38)
- [x] 💡✨ GroupCard/TabCard: 6つのアイコンボタンに `aria-label` を追加。 [PR #38](https://github.com/mtskf/Staaaash/pull/38)
- [x] 💡🔧 useKeyboardNav: 到達不能な Enter 分岐 (6行) を削除。 [PR #38](https://github.com/mtskf/Staaaash/pull/38)
- [x] 🚨🔧 Hooksテスト追加: `useDashboardDnD.test.ts` (5 tests), `useKeyboardNav.test.ts` (6 tests) を追加。fake timers でテスト高速化。 ✅ [PR #37](https://github.com/mtskf/Staaaash/pull/37)
- [x] 🚨🔧 Sync分割: `sync.ts` モジュールを追加。retry with exponential backoff, race condition handling (syncId), auth state change protection。 ✅ [PR #36](https://github.com/mtskf/Staaaash/pull/36)
- [x] 🚨🔧 GroupOps集約: `reorderGroup` を `logic.ts` に追加し、`useKeyboardNav` をリファクタリング。pinned-first invariant を `useGroups` で保証。 ✅ [PR #35](https://github.com/mtskf/Staaaash/pull/35)
- [x] 🚨🔧 mergeGroups命名: `mergeGroups` → `mergeGroupsIntoTarget` にリネーム。 ✅ [PR #34](https://github.com/mtskf/Staaaash/pull/34)
- [x] 🚨🔧 logic.ts整理: `mergeGroups`, `moveTabToGroup`, `reorderTabInGroup` を純粋関数として `logic.ts` に抽出し、`useDashboardDnD` からDRY化。テストも追加。 ✅
- [x] 🚨🐛 `archiveTabs` が `await` 中に再実行されるとタブ保存と削除が競合し、データ重複やエラーが起きる。処理中の重複実行をロックする。 ✅
- [x] 🚨🐛 `initFirebaseSync` の購読解除がなく、アンマウント後もポーリングが残る。クリーンアップ用の unsubscribe を `useGroups` から返して破棄する。 ✅
- [x] 🚨🐛 既存グループのローカル変更が「Remote Wins」で上書きされる。LWW実装。 ✅ [PR #27](https://github.com/mtskf/Staaaash/pull/27)
- [x] 🚨🐛 `storage.set` が Firebase 失敗時に例外。Fire-and-forget化。 ✅ [PR #29](https://github.com/mtskf/Staaaash/pull/29)
- [x] 🚨🐛 ポーリングが未変更でも書き戻し。ハッシュ検出でスキップ。 ✅ [PR #30](https://github.com/mtskf/Staaaash/pull/30)
- [x] 🚨🔧 Storage統合: `background/storage.ts` が `lib/storage.ts` と重複している。background から lib/storage を直接使用し、重複ファイルを削除する。 ✅
- [x] ⚠️🔧 キーボード並び替えで `order` が更新されず、再読み込みで並びが戻る可能性。`reorderGroup` に order 正規化を追加して修正。 ✅
