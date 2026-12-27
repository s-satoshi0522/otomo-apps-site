# otomo-apps-site
オトモアプリのプライバシーポリシー・サポート情報を公開するサイト。

## 現在の状態

オトモゲームズ Classicは2026年10月28日にリリース済みです。同アプリのプライバシーポリシーの施行日は2026年10月28日、テニスのオトモのプライバシーポリシーの施行日は2026年9月29日です。両アプリの公開済み4ページと目次・共通CSSは、2026年12月21日にログインせずHTTPSで閲覧できることを確認しました。ボウリングのオトモ Android版の新規2ページは公開前です。

- [目次](index.html)
- [テニスのオトモのサポート](tennis-otomo/support.html)
- [テニスのオトモのプライバシーポリシー](tennis-otomo/privacy.html)
- [オトモゲームズ Classicのサポート](otomo-games-classic/support.html)
- [オトモゲームズ Classicのプライバシーポリシー](otomo-games-classic/privacy.html)
- [ボウリングのオトモ Android版のサポート](bowling-otomo/support.html)
- [ボウリングのオトモ Android版のプライバシーポリシー](bowling-otomo/privacy.html)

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

## ボウリングのオトモ Android版の掲載内容

- サポート：[公開予定URL](https://s-satoshi0522.github.io/otomo-apps-site/bowling-otomo/support.html)
- プライバシーポリシー：[公開予定URL](https://s-satoshi0522.github.io/otomo-apps-site/bowling-otomo/privacy.html)（アプリ内に設定済みのURL）

対象はAndroid版です。iOS版や他のアプリへ自動適用しません。施行日は、ユーザー確認に基づき、この共通サイトでのポリシーページの初回公開日とします。アプリのGoogle Play公開日とは区別します。

2026年12月21日に、マージ済みのアプリ側PR #56（merge commit `4da9e96d802395668bf943dffdd6841f1376ae0a`）のアプリ内説明、`docs/release/440_android_store_privacy_draft.md`、`docs/android-storage.md` を確認して記載しました。これらは閲覧権限が必要なアプリ側の資料です。指定された別環境の `.build/google-play/0.1.0-build10/site-preview/bowling-otomo/` のHTML文案は、この環境では参照できていません。

投球結果、任意のピン配置、ゲームID、最終保存日時を端末内に保存し、運営者サーバーへの記録送信、アカウント登録、広告、アクセス解析、クラウド同期はありません。履歴からの削除、アンインストール・データ消去による記録の消失、未保存変更の保持範囲、バックアップ・書き出し・別端末への復元機能がないことを記載しています。問い合わせ窓口の利用目的・保存・削除方針と、GitHub Pagesでの閲覧情報の取り扱いは既存サイトに合わせています。

2026年12月21日の公開前確認では、上記2ページはHTTP 404でした。レビュー用PRの段階では新規ページは未公開です。Mergeは人が行います。公開後、ログインしていないブラウザで上記2ページをHTTPSで開き、本文・共通CSS・目次との往復・ページ間リンク・問い合わせ先・文書の変更履歴を確認してください。既存のテニスのオトモとオトモゲームズ Classicの4ページも確認し、初回公開日と実際の確認日・結果をこのREADMEへ記録してください。公開URLでの確認が完了してから、Google Play向けのプライバシーポリシーURLとして使用してください。

## Classic掲載ページの再公開準備（2026年12月26日）

[PR #11](https://github.com/s-satoshi0522/otomo-apps-site/pull/11)は人がMergeし、基点は `55fa4f6a387bf02eb362bfc4e8059379d14572b3` です。2026年12月26日13:16 UTCのHTTPS取得では、Classicの公開privacyはHTTP 200でしたが、本文のGit blob SHAは `07e9c9dd2c586d83cd6c41cfca27d1aa42e99c92` で、2026年10月23日の配布元 `d455570605ad75c82842708c4297662ce602d986` と同一でした。「公開準備中」の表記が残り、現在のmainにあるAndroid保存・Firebase Sessionsの補足は未反映です。

確認できた[最新のPages実行](https://github.com/s-satoshi0522/otomo-apps-site/actions/runs/40035594878)は2026年10月23日の成功です。PR #11のMerge後に対応する実行は確認できていません。Pagesの公開元設定は未確認のため、未反映の原因を断定せず、設定と反映対象commitを確認してから再公開します。

再公開前の補足として、Classic supportの保存FAQにもAndroid版を明記し、privacyに改定日欄を追加します。2026年12月27日のユーザー回答に基づき、改定日は実際の再公開日に合わせます。現在の2026年12月27日は公開準備用の仮置きで、Merge後の公開前に実際の再公開日と照合して確定します。公開日がずれた場合は公開前に日付を修正します。元の施行日2026年10月28日と問い合わせ・保持削除方針は維持します。

既存mainルートを公開元にする場合、対象はClassicだけでなく、目次・共通CSS・テニスのオトモ・ボウリングのオトモ Android版を含む全7 HTMLとREADME等のルート掲載内容です。2026年12月27日のユーザー回答で、Draft PR作成と、人Merge後にボウリングの2ページを含むサイト全体を再公開することが明示承認されました。この承認はPRのMergeやIssueの最終CloseをAIが行う許可ではありません。

公開後は、対象commitとの本文・CSS同一性、準備中表記の解消、施行日・改定日、全ページと目次の相互リンク・問い合わせ先・文書履歴をログインせずHTTPSで確認し、実際の反映日と結果を記録します。本節は再公開の準備記録で、再公開完了やIssue #10の完了判定ではありません。

## Classic再公開の繰り越し確認（2026年12月28日）

PR #12は人がMergeし、基点は `9fb9e645613295bac7d01c0a1b81ba972fdf684f` です。日本時間で2026年12月28日になりましたが、再公開操作は未実行で、再公開は完了していません。Classic privacyの改定日2026年12月28日は再公開準備用の表記です。公開直前に実際の再公開日と照合し、日付がずれる場合は公開前に修正します。元の施行日2026年10月28日と問い合わせ・保持削除方針は維持します。

公開後に、ボウリングの2ページを含む全7 HTML・共通CSS・目次とページ間リンク・問い合わせ先・文書履歴を匿名HTTPSで確認し、実際の再公開日、ボウリングの初回公開日と確認結果を記録します。本節は未完了の準備記録で、公開完了やIssue #10の完了判定ではありません。
