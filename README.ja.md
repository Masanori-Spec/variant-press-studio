# VariantPress Studio — v0.1.0 開発プレビュー

**制作、審査、配布を一つにまとめるローカル静止画像制作環境。** 個人クリエイター、小規模ブランド、架空のゲーム広報等で、多言語 × 用途別サイズのバリエーションを管理します。コピー・素材→版管理テンプレート編集→全版検査→依存別再審査→検証できるリリースという一つのワークフローです。現状は統合実装・独立検証が完了した **開発プレビュー版**。実ブラウザUI/Canvas受入は未達です。後述の未検証条件を必ず確認してください。

![独立生成の合成出力例（UIスクリーンショットではない）](docs/evidence/interop-contact-sheet.png)

上記12作品は正常な自作SVG出力planから Inkscape 1.4 が独立に描画したもの。製品のChromium Canvas出力やブラウザ画面の実証とは異なります。

## 起動

リポジトリの[ソースZIP](./VariantPressStudio-v0.1.0-dev.zip)を取得し、展開したVariantPressStudioディレクトリ内で以下を実行します。全ソースを配置済みの場合はrepo rootでも可。

アプリ本体は標準Web APIを用いるES module型静的アプリ。ネットサービス、API料金、npm install不要。Python 3.10以降でlocalhost限定サーバを起動し、事前導入済みの対応ブラウザで開きます。file:// はmodules/WebCrypto/IndexedDBのorigin制約のため非対応です。

~~~
python3 tools/serve.py --port 8735
~~~

既存ブラウザで http://127.0.0.1:8735/ を開きます。サーバは127.0.0.1のみでlistenします。初回は自作の架空展示キャンペーン「LUMEN」デモ。ヘッダーで日本語/英語のUI切替。ブラウザ内IndexedDBとダウンロードできるローカルファイルで完結する設計です。

## 代表シナリオ（デモ）

1. コンテンツ画面で2カード×日本語/英語×正方形・縦・横3サイズ=12版を確認。2枚目には長すぎる日本語説明と英語画像の欠落を意図的に入れています。検査・審査画面で実際に修正すべき箇所を確認。
2. コンテンツ→「合成修復CSVを読み込む」→変更前プレビュー→変更確定。該当言語の文章と画像参照を修正。手動でテキストを変更したり、通常静止PNG/JPEG素材を明示IDで追加・置換したりできます。
3. テンプレートでサイズを選びドラフト開始。矩形・テキスト・画像を追加/並べ替え/削除し、固定値/field差込・x/y/w/h・font・色・fitを編集。キャンバス上のドラッグ・選択レイヤー矢印キー（Shift=10px）または数値入力。セッション内Undo/Redo、別サイズのレイアウト拡縮複製が可能。版名を付けて確定すると既存確定版が履歴に残り、過去版の再有効化もできます。
4. 検査・審査で各版を選択し、文字枠超過・欠落・セーフエリアなどのブロッカーを修正し、警告を目視確認。現在の依存fingerprintを承認、またはメモ付き変更依頼。1言語の1コピー変更は該当言語・カードの依存版だけ再審査、未使用fieldや表示名変更は承認維持。横長サイズのlayout修正は横長版だけに影響します。
5. リリースで対象テンプレートを明示。その全有効カード×言語×サイズの期待版が現在承認済みになってから、PNG/SVG・凍結snapshot・manifest・使用素材をZIP生成。候補の無言欠落は行いません。リリース再検証画面でZIPの整合を確認し、過去リリースとの差分を把握できます。
6. プロジェクトバックアップJSONを保存・復元。既存IDとの衝突時は別コピーとして読み込みます。前回スナップショットも別コピー復旧、revision競合による黙った上書きは拒否する設計です。

examples/ に合成修復CSV、元のデモproject内容、独立Inkscape描画のサンプルリリースZIP（independent-interop-release.zip）があります。後者はsynthetic test用の審査記録と独立の架空計測関数を使用し、製品Canvas出力とは区別して保存しています。

## 既存製品との差

Penpotのcomponent variants/asset export、ScribusGeneratorのデータ差込生成、InDesignのデータ結合/文字あふれ報告などは既存の確立した機能です。本作はそれら一般編集・一括生成の機能そのものではなく、固定された制作スコープ内で **成果物ごとの依存判定・再審査・全期待版の完全性・リリース独立検証** を連動させる狭い制作管理環境です。既存の小規模CLI群の集約ではありません。世界的な新規性を主張しません。公式資料・既存差分は docs/PRIMARY-SOURCES.md、設計は docs/ARCHITECTURE.md。

## 検証済みと未達

- Node 40テスト合格：構造・CSV・素材/バックアップhash・版管理・依存stale・完全scope・ZIP改変拒否・UI各画面の不活性DOM構築契約。
- 1,200版、1言語コピー変更で3版のみ再計算、1,197版再利用。pure JS合成文字測定による計測でありブラウザ速度ではありません。
- 正常自作SVG12作品を既存Inkscape1.4で独立PNG描画。28member ZIPの全hash/CRC・独立PythonによるSVG再生成・PNG実decode14枚（出力12＋素材2）を照合。
- 初期候補ではInkscapeのnested SVG overflowによる画像はみ出しを目視発見。render policy v2でouter clipを明示し、新規正常12作品の枠外432点背景RGB差0、枠内108点非背景、文字48枠・54行の可視inkと最小5px余白を実確認。12作品コンタクトシートを目視。旧不一致を隠していません。
- 日本語/英語の7画面構築、空/デモ/ドラフト/復旧/審査状態の不活性DOM検査、重複ID修正・代表配色コントラスト確認。実際のDOM・表示・アクセシビリティを確認したものではありません。
- **実Chromiumは途中合格、全体ゲート未達。** 3回目の公開標準runner CI 52271514995（公式Chromium151）で起動・CSV修復・JPEG取込・審査・数値/キー/drag/undo/redo・本番Canvas PNG/SVGの12版出力と独立照合・別コンテキスト復元・IndexedDB競合救済の8項目を通過、page error/外部request 0。ただし英語概要画面が幅390pxに対し内容525pxとなり停止。文書全体をclipせず縮小・折返し・局所scrollを修正し、日英全画面の幅/keyboard/実性能を再実行待ち。正式版合格とはしません。

### 再現手順

~~~
node --test tests/*.test.js
~~~

事前導入済みNode/Python/Pillow/Inkscapeによる独立検証（合成正常SVGのみ）:

~~~
sh tools/verify_independent.sh ../new-independent-replay
python3 tools/verify_release.py examples/independent-interop-release.zip --decode-pixels
~~~

実ブラウザが準備できた場合、事前導入済みPython Playwright/PillowとChromium本体（ラッパーではない）の実パスを指定してください。scriptは自動導入を行いません。

~~~
VARIANTPRESS_CHROMIUM=/path/to/installed/chromium python3 tests/browser_e2e.py --out ../new-browser-e2e
~~~

準備済みの[公開repo標準無料runner CI workflow](.github/workflows/browser-ci.yml)は公開された同名ソースZIPがあれば安全に再展開して検証（なければ全source checkoutを使用）し、main push / manual dispatchでこのゲートを実行します。[初回CI](https://github.com/Masanori-Spec/variant-press-studio/actions/runs/52268724136)はCSP待機、[2回目](https://github.com/Masanori-Spec/variant-press-studio/actions/runs/52270303968)はJPEGの重複locator、[3回目](https://github.com/Masanori-Spec/variant-press-studio/actions/runs/52271514995)は実8項目通過後のモバイル幅問題で停止。レスポンシブ修正後の再実行待ちです。[CIゲート詳細](docs/CI-BROWSER-GATE.md)。

実画面脚本は、CSV修復・通常JPEG取込と非対応SVG拒否・全12版審査・3版だけ再審査・横サイズ4版だけ再審査・数値/keyboard/drag/undo/redo編集・Canvas PNG/SVGと独立実検証・別コンテキスト復元・2タブ保存競合/コピー救済・日英各7画面の320/390/768 CSS pxの幅（root clipなし）、390pxのアクセシブル名/keyboardと名前付き局所横scroll監査表・1,200版実ブラウザ性能・画面取得を行う設計です。修正後の幅ゲートは未達。CSPと描画/モデル/保存ロジックは不変、CSSと監査scroll領域の意味を修正しました。未達を合格扱いせず失敗時停止。新規出力directoryを指定。

## 制約

- 合成架空の文字と2枚の自作幾何画像のみ。外部画像/fontを同梱しません。静止通常PNG/JPEG、8MiB・辺4096・8MP以下に限定。ブラウザdecode→PNG再符号化で元metadataを保持しない設計（3回目CIで正常JPEG取込・PNG／backup保持確認）。SVG取込・APNG・任意URL・CMYK JPEG・動的素材・任意形式は対象外。汎用の危険ファイル安全化ではありません。
- 固定size、矩形/テキスト/画像、整数幾何、cover/contain（整数crop）、横書きLTRの日本語・Latin中心。一般的なfontの選択、単語→grapheme折返し、タブ空白化と改行時空白整理。font contextは計測sampleからのfingerprintであり完全なfont本人性ではありません。縦書き/RTL/高度shaping・リッチ文字組版・完全禁則処理なし。SVGは画像自己完結・テキストは生のため、環境/fontによって見た目が変化します。実PNGの機種間byte一致保証なし。
- セーフエリアは作者設定であり公式プラットフォーム仕様ではありません。コントラストは単一の既知不透明背景のみ推定、警告を目視確認。全面的WCAG準拠の証明ではありません。
- 上限：言語/サイズ/テンプレート各16、カード250、期待4,000版、レイヤー40/size、版50/テンプレート、素材100・計32MiB、明示リリース単位160版・ZIP100MiB。大きな素材の実環境メモリ/保存速度は未測定です。
- フォームの適用/保存前の入力は未確定。ブラウザのデータ削除・強制終了・容量不足などで失われ得るためバックアップを推奨。IndexedDBの比較はrevision単位、前回状態保持、競合時コピー復旧の設計。実機動作ゲートは未達です。
- fingerprint・SHA・審査ログは整合性確認で、本人性・電子署名・共同審査ではありません。検証はZIPを任意パスへ展開・実行しません。snapshotに宣言されたscopeでの完全性を照合するもので、すべてを再authorする相手への耐性や、人が意図したが宣言していないscopeは保証しません。

MIT。外部素材・個人情報・音楽/動画・大学/特許資料・外部連絡なしの自作合成デモです。
