# otomo-apps-site
オトモアプリのプライバシーポリシー・サポート情報を公開するサイト。

## 現在の状態

オトモゲームズ Classicは2026年10月28日にリリース済みです。同アプリのプライバシーポリシーの施行日は2026年10月28日、テニスのオトモのプライバシーポリシーの施行日は2026年9月29日です。公開URLの動作確認はまだ完了していません。

- [目次](index.html)
- [テニスのオトモのサポート](tennis-otomo/support.html)
- [テニスのオトモのプライバシーポリシー](tennis-otomo/privacy.html)
- [オトモゲームズ Classicのサポート](otomo-games-classic/support.html)
- [オトモゲームズ Classicのプライバシーポリシー](otomo-games-classic/privacy.html)

HTMLをブラウザで直接開いて確認できます。ビルド・外部ライブラリは不要です。
共通の問い合わせ先は `otomo.apps.support@gmail.com` です。
アプリごとに文書を分け、将来のアプリに同じ内容を自動適用しません。

## 更新と公開

1. featureブランチで変更し、本文と投稿予定のIssue・PR内容をチャットで人が確認する。投稿依頼を受けるまでGitHubへ投稿しない。
2. 本文の未確定事項、施行日、必要な表示、公開対象のファイル・全Git履歴・著者情報・Issue・PRに問題がないか確認する。
3. 相対リンク、HTML構造、スマートフォンとデスクトップでの表示、キーボード操作を確認する。
4. 未stageは `git diff --check`、stage済みは `git diff --cached --check`、commit済みは `git diff --check main...HEAD` で確認する。
5. 人の承認後にPRを投稿する。Mergeは人が行う。
6. 公開の明示承認後、施行日と本文の公開準備用の表記を確認する。公開が予定日から遅れた場合は、施行日の扱いを人に確認する。`noindex` は検索制御であってアクセス制限ではないため、準備中はPages自体を有効化しない。
7. 人の承認に従いリポジトリをPublicにし、GitHub Pagesの公開元を `main` のルートに設定する。公開前に未確定事項がないことを再確認する。
8. ログインしていないブラウザでHTTPSアクセス、文書・CSS・履歴リンク・問い合わせ先を確認する。実際の公開URLと確認日を記録する。

想定パスは、プライバシーポリシーが `/otomo-apps-site/tennis-otomo/privacy.html`、サポートが `/otomo-apps-site/tennis-otomo/support.html` です。公開確認前にApp Storeへ提出しないでください。
アプリ本体のリポジトリの公開設定は、このサイトの公開とは別です。

## 参考資料

- [Firebaseのプライバシーとセキュリティ](https://firebase.google.com/support/privacy)
- [AppleのApp Reviewガイドライン](https://developer.apple.com/app-store/review/guidelines/#privacy)
- [ヘルスケアデータの管理](https://support.apple.com/ja-jp/108779)
- [GitHub Pagesについて](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

## オトモゲームズ Classicの掲載内容

想定パスは、サポートが `/otomo-apps-site/otomo-games-classic/support.html`、プライバシーポリシーが `/otomo-apps-site/otomo-games-classic/privacy.html` です。

2026年10月23日に、Classicのcommit `de794869f6b4f9ceaebf839d1b2cf76dbfcc7c02` のゲーム起動・保存処理、iOS / Androidの依存関係と設定を確認して記載しています。ゲームの一時状態と動画の視聴済み・解放状態を区別し、iOS版固有の保存情報をAndroid版へ自動適用しません。問い合わせ窓口の保存・削除方針は既存サイトの運用に合わせています。

2026年10月24日に、Classicのcommit `91e29d385f8cadd69e2384357c297567a45cb518` と `docs/setup/245_classic_crashlytics.md` を確認し、iOS / Android配布版のFirebase Crashlyticsによる自動収集を反映しました。テニスのオトモと同じ方針で、利用目的、送信内容、収集切替設定の有無、保持・削除の説明を記載しています。

2026年11月2日、2026年10月28日のアプリリリースに合わせて施行日を記載し、Classicのプライバシーポリシーの準備中表記を削除しました。今後の更新では、配布対象のClassicの実装・利用サービス、対応環境との整合を確認してください。公開URLの動作確認は未完了です。ストアURLは掲載していません。

2026年12月26日、Classicのcommit `6b89e7b09284da87013b94dcb09dde1ab517146c` と同commitの `docs/release/010_google_play_preparation.md` を照合し、Android版の動画の視聴済み・解放状態の端末内保存、Firebase Installations・Firebase Sessionsの診断情報とHTTPS通信の説明を追加する案を準備しました。[Firebase Android SDKのデータ開示資料](https://firebase.google.com/docs/android/play-data-disclosure)は最新版向けのため、採用済みSessions 4.0.0の調査結果と合わせて確認しています。施行日、既存の問い合わせ窓口と保持・削除方針は変更していません。改定日は公開時に確定します。

同日、[Classicの公開プライバシーポリシー](https://s-satoshi0522.github.io/otomo-apps-site/otomo-games-classic/privacy.html)はHTTPSでHTTP 200を返しました。ただし、取得した公開HTMLには「公開準備中」の表記が残り、`main` の施行日・公開に関する表記と一致していませんでした。公開元設定とデプロイ結果の確認、改定日の確定、公開後の本文・CSS・履歴・問い合わせリンクの再確認が必要です。この取得結果だけで公開確認の完了とは扱いません。

## Classic PR #11の表示・キーボード検証（2026年12月26日）

[P2の指摘](https://github.com/s-satoshi0522/otomo-apps-site/pull/11#issuecomment-8087043075)に対応し、commit `609b24b931eb469272f7be6f1cf42618bd34c3ba` の公開用HTML・CSSをローカルHTTPプレビューで確認しました。検証用コピーのGit blob SHAをGitHubの固定headと照合しています。環境はChatGPT内蔵ブラウザのライト表示で、実機ではなくviewportを変更した検証です。

| viewport（CSS px） | 文書の表示可能幅 / scrollWidth | 結果 |
|---|---|---|
| 320 × 740 | 305 / 305 | 本文・見出しの折り返しを確認。横方向のはみ出しなし |
| 375 × 812 | 360 / 360 | 追加したAndroid保存・Firebase診断説明の折り返しを確認。横方向のはみ出しなし |
| 1280 × 900 | 1265 / 1265 | 全6節の配置・折り返しを確認。横方向のはみ出しなし |

320px幅と1280px幅で、9リンクをTabで順方向、Shift+Tabで逆方向へ移動できること、3pxのフォーカス枠が表示されること、フォーカス先に応じて縦スクロールすることを確認しました。順序は、ヘッダーの目次、Firebase privacy、Google privacy（診断節）、問い合わせメール、Google privacy（問い合わせ節）、GitHub privacy、変更履歴、サポート、フッターの目次です。

320px幅でEnterによるポリシーとサポートの往復、ポリシーから目次への移動、目次からClassicポリシーへの移動も確認しました。問い合わせメールはmailto先とフォーカス表示を確認し、送信は行っていません。

HTMLタグ対応・ID・aria参照、相対リンク4件、変更文書の空白チェックも確認しました。DOM計測と画面キャプチャをローカル証跡へ保存しています。今回の追記は検証記録だけで、検証対象のHTML・CSSは変更していません。これは指摘対応の自己確認であり、独立した再レビュー・最終レビューの完了ではありません。公開時の改定日、Pagesの公開元・デプロイ、公開後のHTTPS本文・リンク確認は引き続き残件です。
