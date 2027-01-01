# Browser Kitty Apps

[English](README.md)

[![Browser Kitty](https://img.shields.io/badge/Browser%20Kitty-open-16624F?style=flat-square)](https://browser-kitty.com/)
[![Repository health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml/badge.svg)](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml)
[![Registry version](https://img.shields.io/badge/registry-v1.2.41-16624F?style=flat-square)](VERSION)
[![GitHub stars](https://img.shields.io/github/stars/ttomohisa/browser-kitty-apps?style=flat-square)](https://github.com/ttomohisa/browser-kitty-apps/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-16624F?style=flat-square)](LICENSE)

**Browser Kitty** は、ブラウザだけで使える小さなツールを公開するWebサイトです。登録やインストールは不要で、各ツールはドキュメントに記載した範囲で、ユーザーのファイルやデータをできるだけ端末内で処理する構成にしています。

### [Browser Kittyを開く →](https://browser-kitty.com/)

[アプリ一覧](CATALOG.md) · [Healthスナップショット](STATUS.md) · [最新Health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml) · [改善要望](https://github.com/ttomohisa/browser-kitty-apps/issues)

このRepositoryは、Browser Kittyの公開 **アプリ台帳・Health Check・フィードバック窓口** です。各アプリのソースコードは従来どおり個別のPublic Repositoryで管理します。このRepositoryはmonorepoではなく、Browser Kittyのブラウザ実行時の依存先でもありません。

## 改善要望・アイデア

個別アプリのRepositoryを探してから要望を書く必要はありません。まずこのRepositoryにIssueを作成してもらえれば、必要に応じて適切な場所へ振り分けます。

| やりたいこと | リンク |
|---|---|
| 既存ツールを改善してほしい | [機能改善要望](https://github.com/ttomohisa/browser-kitty-apps/issues/new?template=feature_request.yml) |
| 新しいブラウザツールを提案したい | [新ツール案](https://github.com/ttomohisa/browser-kitty-apps/issues/new?template=new_tool.yml) |
| 不具合を報告したい | [不具合報告](https://github.com/ttomohisa/browser-kitty-apps/issues/new?template=problem_report.yml) |
| 既存の要望を見たい | [Issues](https://github.com/ttomohisa/browser-kitty-apps/issues) |
| ツールを使いたい | [browser-kitty.com](https://browser-kitty.com/) |

### Starについて

Browser Kittyが役に立った場合、このRepositoryにStarを付けてもらえると、プロジェクトへの関心を知る手掛かりになります。StarやIssueへのリアクションも、今後どのツールや改善を進めるか検討する際の参考にします。

## このRepositoryで管理するもの

アプリ本体のソースコードの正本は、それぞれの個別Repositoryです。この親Repositoryでは、Browser Kitty全体を横断して必要になる情報を管理します。

- `apps.json` — Browser Kittyアプリ台帳
- `categories.json` — 共通カテゴリ定義
- `generated/apps.public.json` — Browser Kitty本体がビルド時に使う公開用export
- Repository / assets / GitHub Pages / release / runtimeの横断チェック
- Repository Health Report
- Release Readiness Check

現在の登録数は **109アプリ** です。Browser Kittyに掲載している **7カテゴリ・104アプリ** のうち、103件が安定版、1件が保守中です。未掲載の5件は従来どおり台帳で管理しています。各アプリの説明には動作確認の範囲と制限を記載しています。

```text
browser-kitty.com
       ↑
       | ビルド時に取り込み
generated/apps.public.json
       ↑
apps.json + categories.json
       |
       +---- Repository Health ----> htmlapps-* repositories
```

Browser Kitty本体は、公開exportをビルド時に取り込みます。ブラウザからこのRegistryへ実行時fetchする構成にはしません。

## Repositoryの役割

| Repository | 役割 |
|---|---|
| `browser-kit` | Private / Browser Kitty本体 |
| `browser-kitty-apps` | Public / Registry・Health Check・自動化・フィードバック窓口 |
| `htmlapps-template` | Public / アプリ共通テンプレート |
| `htmlapps-*` | Public / 各アプリのソースコード |

## Contributing

フィードバック、ドキュメント修正、Registryの修正、自動化の改善を歓迎します。詳しくは [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

個別アプリそのものの実装変更は、通常は対象の`htmlapps-*` Repositoryで行います。どのRepositoryか分からない場合は、このRepositoryにIssueを作成して問題ありません。

セキュリティに関する報告は [SECURITY.md](SECURITY.md) に従ってください。公開Issueへ個人情報、機密ファイル、パスワード、APIキーなどを添付しないでください。

## Registryの例

```json
{
  "id": "ffmpeg-filter-builder",
  "name": "FFmpeg Filter Builder",
  "nameJa": "FFmpeg Filter Builder",
  "repository": "ttomohisa/htmlapps-ffmpeg-filter-builder",
  "category": "video",
  "status": "stable",
  "browserKitty": {
    "published": true,
    "slug": "ffmpeg-filter-builder"
  },
  "release": {
    "version": "1.2.3"
  },
  "pages": {
    "url": "https://ttomohisa.github.io/htmlapps-ffmpeg-filter-builder/"
  }
}
```

完全なSchemaと運用ポリシーは [REGISTRY_SPEC.md](REGISTRY_SPEC.md) を参照してください。

## ローカル検証

PowerShell 7で実行します。

```powershell
./scripts/check-powershell.ps1
./scripts/check-registry.ps1
./scripts/generate-public-export.ps1 -Check
./scripts/check-release-candidate.ps1
```

Repository横断Health Checkは個別にも実行できます。

```powershell
./scripts/check-repositories.ps1
./scripts/check-assets.ps1
./scripts/check-pages.ps1
./scripts/check-releases.ps1
./scripts/check-runtime.ps1
./scripts/generate-report.ps1
```

GitHub Actionsでも同じ系統の検証を実行します。`WARN`は既存資産の整備TODOなどを可視化しつつWorkflowを止めません。blockingな`FAIL`がある場合はRepository Healthを失敗させます。

## Browser Kitty公開用export

`generated/apps.public.json`には、公開済みアプリのうちBrowser Kitty本体で利用できる公開項目だけを含めます。`apps.json`と`categories.json`から生成する派生ファイルなので、直接編集しません。

Registryを変更した場合は次を実行します。

```powershell
./scripts/generate-public-export.ps1
./scripts/generate-public-export.ps1 -Check
```

## ドキュメント

| ドキュメント | 内容 |
|---|---|
| [OPERATIONS.md](OPERATIONS.md) | Production運用・保守 |
| [REGISTRY_SPEC.md](REGISTRY_SPEC.md) | Registry Schema・運用ポリシー |
| [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) | Release Readiness Checklist |
| [reports/README.md](reports/README.md) | Health Reportの仕様 |
| [standards/BROWSER_KITTY_GUIDE.md](standards/BROWSER_KITTY_GUIDE.md) | Browser Kitty共通ガイド |
| [CATALOG.md](CATALOG.md) | 人間向けアプリ一覧 |
| [STATUS.md](STATUS.md) | 人間向けRepository Healthスナップショット |
| [CHANGELOG.md](CHANGELOG.md) | Version履歴 |

## v1.2.41

[動画コンタクトシート v1.1.4](CHANGELOG.md#v1241) を反映しました。配布HTMLにソースのリビジョンを記録し、GitHub Pagesの公開処理も修正しました。GitHub ReleaseのHTMLと公開版が一致するようになりました。

## v1.2.40

[動画コンタクトシート v1.1.2](CHANGELOG.md#v1240) を反映しました。一部のMPEG-TSやWebMでコマを取得できない問題と、反転した映像の向きを修正。保存したHTMLで小さな動画を読み込めない場合は、読み直せるようにしました。

## v1.2.39

[23アプリのリリース](CHANGELOG.md#v1239)を台帳に反映しました。PDF Organizerは除外したページの内容を書き出し先に残さないよう修正。動画顔ぼかしでは全コマを検出対象にできるようになり、Voice Cleanerでは波形の両端が欠ける表示を直しました。

## v1.2.38

[動画を並べて再生 v1.0.2](CHANGELOG.md#v1238) を反映しました。選び直した動画が開けなくても、元の動画、再生位置、設定が残ります。読み込み中もキャンセルできます。

## v1.2.37

[Spotlight Video](https://browser-kitty.com/tools/spotlight-video/)を追加しました。ステージ全体を撮った動画で一人をタップすると、その人を追うアップと全景を並べたMP4を作れます。内蔵のダンス映像で追尾を試せます。[変更内容](CHANGELOG.md#v1237)

## v1.2.36

[早押しボタン](https://browser-kitty.com/tools/quiz-buzzer/)を追加しました。1台で2〜4人が対戦でき、同じWi-Fiを使えば司会者の端末に最大8人が参加できます。最初に押した人を表示し、司会者が正解・不正解を判定すると得点を記録します。[変更内容](CHANGELOG.md#v1236)

## v1.2.35

[データ変換パイプライン v1.1.4、画像処理パイプライン v1.0.8、PDF Pipeline Builder v1.1.10](CHANGELOG.md#v1235) を反映しました。接続端子をタップした直後に、Escキーか同じ端子の再タップで接続を取り消せます。

## v1.2.34

動画カテゴリに[動画を並べて再生](https://browser-kitty.com/tools/dual-video-player/)を追加しました。2本の動画をジャンプの踏み切りなどでそろえ、並べたり重ねたりして動きを見比べられます。[変更内容](CHANGELOG.md#v1234)

## v1.2.33

[そこだけ巻き戻し v1.1.0](CHANGELOG.md#v1233) で「前後1秒」を押すと、選んだ範囲を拡大して最大25枚の候補を見比べられます。湖畔の猫がバスを目で追う5秒間のサンプルも再生できます。

## v1.2.32

[動画顔ぼかし v1.1.3 と動画速度変更 v1.1.8](CHANGELOG.md#v1232) を反映しました。支援技術で確認済みの件数や標準版への案内を把握しやすくしました。

## v1.2.31

[Markdown Preview Lab v1.1.5](CHANGELOG.md#v1231) で、スクロールを同期した比較表示でプレビューが先頭に戻ることがある問題を修正しました。

## v1.2.30

[Markdown Preview Lab v1.1.4](CHANGELOG.md#v1230) で、編集欄から Shift+Tab と Enter で本文を変えずにプレビューへ移動できます。比較表示でもキーボードでスクロールできます。

## v1.2.29

[Video Speed Changer v1.1.7](CHANGELOG.md#v1229) で、標準版HTMLを直接開いたときに動画を読み取れない問題に対処しました。読み取りに失敗した際の再試行は64 MiB以下の動画が対象です。

## v1.2.28

[Markdown Preview Lab v1.1.3](CHANGELOG.md#v1228) で、複数行をまとめて入力したときに同じプレビューを何度も作り直す処理を省きました。自動保存の仕組みは従来どおりです。

## v1.2.27

[更新した13アプリの一覧](CHANGELOG.md#v1227)を掲載しました。複数のタブで項目を追加しても、先に保存した項目を残します。手書きフォントや貸出台帳などでは、上書きを止めて編集中の内容を書き出せるようにしました。

## v1.2.26

[更新した7アプリの一覧](CHANGELOG.md#v1226)を掲載しました。画像や動画の差し替えに失敗したときにマスクを残します。手書きフォントは作業を再開したときに各点の経過時間が残ります。ほか4アプリでは、キーボードで移動したときの見やすさ、小さい画面のボタン名、接続ボタンの大きさと間隔を改善しました。

## v1.2.25

[更新した65アプリの一覧](CHANGELOG.md#v1225)を掲載しました。編集中のデータの復元、キーボード操作、支援技術に伝えるボタン名などを改善しました。

## v1.2.24

[動画逆再生 v1.2.5](CHANGELOG.md#v1224)を台帳、公開用JSON、カタログに反映しました。

## v1.2.23

[印刷と動画逆再生のアクセシビリティ改善、動画圧縮の再試行と保存の更新](CHANGELOG.md#v1223)を台帳、公開用JSON、カタログに反映しました。

## v1.2.22

[そこだけ巻き戻し](https://browser-kitty.com/tools/time-brush/)を台帳、公開用JSON、[カタログ](CATALOG.md)に追加しました。動画の中から場所ごとに別の瞬間を選び、1枚の写真にできます。[変更内容](CHANGELOG.md#v1222)

## v1.2.21

[動画逆再生の保存版での音声書き出しの改善](CHANGELOG.md#v1221)を台帳、公開用JSON、カタログに反映しました。

## v1.2.20

[動画圧縮のWebM読み取りと再試行の改善](CHANGELOG.md#v1220)を台帳、公開用JSON、カタログに反映しました。

## v1.2.19

[動画逆再生と動画圧縮のWebKit対応](CHANGELOG.md#v1219)を台帳、公開用JSON、カタログに反映しました。

## v1.2.18

[キーボード操作を修正した2本と動画圧縮の修正版](CHANGELOG.md#v1218)を台帳、公開用JSON、カタログに反映しました。

## v1.2.17

[フッターと通知の重なりを直した2本](CHANGELOG.md#v1217)を台帳、公開用JSON、カタログに反映しました。

## v1.2.16

[キーボード操作の修正版](CHANGELOG.md#v1216)を台帳、公開用JSON、カタログに反映しました。

## v1.2.15

狭い画面や画面の回転直後も通知が操作を遮らないようにした[6アプリの修正版](CHANGELOG.md#v1215)を、台帳と公開用JSON、カタログに反映しました。

## v1.2.14

小さな画面での通知、文字拡大時の配置、写真の選択操作、動画解析の互換性を改善した[8アプリの修正版](CHANGELOG.md#v1214)を、台帳と公開用JSON、カタログに反映しました。

## v1.2.13

「アプリ情報」とコピー内容の生成日時を揃えた [Parquet Viewer 1.1.2](CHANGELOG.md#v1213) を台帳、公開用JSON、カタログに反映しました。

## v1.2.12

公開中の100アプリのUX監査で見つかった122件に対応し、[63アプリの修正版](CHANGELOG.md#v1212)を台帳、公開用JSON、カタログに反映しました。

## v1.2.11

WebKitでの履歴保存を改善した [PPTX Version Control 1.3.1](CHANGELOG.md#v1211) を台帳、公開用JSON、カタログに反映しました。配布サイトのビルドに取り込まれた PDF Organizer 1.15.1 の版番号も同期しました。

## v1.2.10

[写真コラージュ 1.1.4 と PPTX Version Control 1.3.0](CHANGELOG.md#v1210) を台帳、公開用JSON、カタログに反映しました。どちらも引き続き安定版です。

## v1.2.9

動画作業分析 1.0.2、通過カウンター 1.3.2、Voice Cleaner 1.0.3 を個別に検証し、安定版に変更しました。動画作業分析とVoice Cleanerのバージョンを同期しました。[検証内容と未確認の範囲](CHANGELOG.md#v129)を引き続き公開しています。

## v1.2.8

登録105アプリの最新の正式リリースと、リリース時点・現在の既定ブランチの `app.config.json` を照合し、**37件**の版を更新しました。掲載100件のうち36件を公開用JSONにも反映しました。台帳のみの5件を含め、掲載範囲は変わりません。[アプリ別の変更一覧](CHANGELOG.md#v128)

## v1.2.7

2026年12月20日に登録105アプリのGitHub Releaseを確認し、新版が公開された**39件**を台帳と[カタログ](CATALOG.md)に反映しました。当時、QRコードリーダーのv1.0.6は未公開だったため、v1.0.5のままにしました。Browser Kittyへの掲載は100件、台帳のみの登録は5件で変わりません。[アプリ別の変更一覧](CHANGELOG.md#v127)

## v1.2.6

v1.2.6では、前回の同期（2026年11月29日）以降に更新された登録済みリポジトリを確認し、2026年12月8日時点のGitHub Releaseと `app.config.json` が一致する**11アプリ**の登録バージョンを更新しました。登録数は**105件（Browser Kitty掲載100件・未掲載5件）**のままです。公開用JSONとカタログにも同じバージョンを反映しました。アプリ本体、実行環境の設定、Browser Kitty本体のコードは変更していません。詳しくは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.2.5

v1.2.5では、2026年11月29日に登録済み105アプリのGitHub Releaseを確認し、**9アプリ**の登録バージョンを更新しました。登録数は**105件（Browser Kitty掲載100件・未掲載5件）**のままです。公開用JSONとカタログにも同じバージョンを反映しました。アプリ本体、実行環境の設定、Browser Kitty本体のコードは変更していません。詳しくは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.2.4

v1.2.4では、2026年11月25日に登録済み105アプリのGitHub Releaseを確認し、**9アプリ**の登録バージョンを更新しました。登録数は**105件（Browser Kitty掲載100件・未掲載5件）**のままです。公開用JSONとカタログにも同じバージョンを反映しました。アプリ本体、実行環境の設定、Browser Kitty本体のコードは変更していません。詳しくは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.2.3

v1.2.3では、登録されている105アプリのGitHub Releaseを2026年11月23日に再確認し、**10アプリ**の登録バージョンを更新しました。対象はTap Counter、Markdown Preview Lab、Video Audio Extractor、Pass-the-Phone Vote、Photo Collage、PDF Organizer、Pomodoro Timer、Signal Screen、Tuning Compare、Reverse Clipです。登録数は**105件（Browser Kitty掲載100件・未掲載5件）**のままです。公開用JSONとカタログにも同じバージョンを反映しました。アプリ本体、実行環境の設定、Browser Kitty本体のコードは変更していません。詳しくは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.2.2

v1.2.2では、2026年11月20日に各リポジトリのGitHub Releaseを確認し、**19アプリ**の登録バージョンを更新しました。登録数は**105件（Browser Kitty掲載100件・未掲載5件）**のままです。公開用JSONとカタログにも同じバージョンを反映しています。アプリ本体、実行環境の設定、Browser Kitty本体のコードは変更していません。詳しくは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.2.1

v1.2.1では、**掲載済み24アプリ**のバージョンを2026年11月14日時点で確認できたGitHub Releaseに合わせて更新しました。登録数は**105件（掲載100件・未掲載5件）**のままです。FFmpeg Filter Builderは`app.config.json`の1.2.4が最新GitHub Releaseのv1.2.3より先行しているため、未リリース版として台帳へ反映していません。公開用exportとカタログを更新し、個別アプリのコードやBrowser Kitty本体のデプロイには触れていません。詳しくは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.2.0

v1.2.0では、Browser Kitty本体の100ツールを実際のGitHubリポジトリと照合しました。未登録だったAudio to MIDI、Best Shot Picker、Pause & Tell、Reverse Clipを追加し、既存6ツールの掲載状態を修正、4ツールの現行バージョンを同期しています。台帳は**105件（掲載100件・未掲載5件）**になりました。開発中／RCの3ツールは安定版と偽らず表示し、Registryのリリース判定では明示的な警告を出します。公開用JSONとアプリカタログは再生成済みです。`STATUS.md`は作成日時のあるHealthスナップショットで、最新の判定は[Repository Health](https://github.com/ttomohisa/browser-kitty-apps/actions/workflows/repository-health.yml)をご確認ください。

## v1.1.5

v1.1.5は、87アプリのバージョンを子Repositoryの現行メタデータへ同期し、Browser Kittyの実際の一覧に合わせて4アプリの掲載状態を更新します。個別サイトで公開されている5アプリを未掲載の台帳エントリとして追加し、登録数は101アプリ（掲載済み90・未掲載11）になります。開発中のエントリにはリリース上の制約を残し、子RepositoryのバージョンとBrowser Kitty本体への取り込みは引き続き別々に管理します。

## v1.1.4

v1.1.4 は、Pop-up Face Check-in v1.0.3 を台帳へ反映し、メタデータ整備を確認した PDF Organizer と Temporary Links の状態を stable に変更します。公開用exportとカタログを再生成し、登録アプリ、掲載状態、実行環境の宣言は維持します。

## v1.1.3

v1.1.3 は、各Repositoryの警告対応後のバージョンとメタデータを台帳へ反映し、公開用exportとカタログを更新します。登録96アプリ、Browser Kitty掲載86アプリ、未掲載10アプリの構成は変えません。各アプリの更新とBrowser Kitty本体への反映は別々に管理します。

## v1.1.2

v1.1.2では、依存アセットの実行場所を明示し、メインスレッドで使うモジュールとWorkerを区別します。意図的にバージョンを持たないアプリでは比較を対象外として記録し、配布HTMLの別名も検査します。実際のWorker・WASM・バージョン不一致の警告は回帰テストで維持します。詳細は [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.1.1

v1.1.1では、各アプリの最新バージョンとBrowser Kittyの公開カタログを照合し、登録96アプリ・掲載86アプリ・未掲載10アプリへ更新しました。既存のRegistry IDを維持したまま2つの掲載スラッグを修正し、公開JSONとカタログを再生成しています。記録するバージョンは各アプリのリポジトリのもので、別管理のBrowser Kittyサイトに取り込まれたバージョンを示すものではありません。詳細は [CHANGELOG.md](CHANGELOG.md) を参照してください。

## v1.1.0

v1.1.0では、RegistryとRepository Healthを人がそのまま読める表示を追加しました。`CATALOG.md`はRegistryから決定的に生成するアプリ一覧、`STATUS.md`はHealthスナップショットです。Repository Health実行時には同じ人間向けStatusを再生成し、GitHub ActionsのJob Summaryにも直接表示します。詳細は [CHANGELOG.md](CHANGELOG.md) を参照してください。

## License

MIT Licenseです。詳細は [LICENSE](LICENSE) を参照してください。
