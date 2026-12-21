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

## ボウリングのオトモ Android版の掲載内容

- サポート：[公開予定URL](https://s-satoshi0522.github.io/otomo-apps-site/bowling-otomo/support.html)
- プライバシーポリシー：[公開予定URL](https://s-satoshi0522.github.io/otomo-apps-site/bowling-otomo/privacy.html)（アプリ内に設定済みのURL）

対象はAndroid版です。iOS版や他のアプリへ自動適用しません。施行日は、ユーザー確認に基づき、この共通サイトでのポリシーページの初回公開日とします。アプリのGoogle Play公開日とは区別します。

2026年12月21日に、マージ済みのアプリ側PR #56（merge commit `4da9e96d802395668bf943dffdd6841f1376ae0a`）のアプリ内説明、`docs/release/440_android_store_privacy_draft.md`、`docs/android-storage.md` を確認して記載しました。これらは閲覧権限が必要なアプリ側の資料です。指定された別環境の `.build/google-play/0.1.0-build10/site-preview/bowling-otomo/` のHTML文案は、この環境では参照できていません。

投球結果、任意のピン配置、ゲームID、最終保存日時を端末内に保存し、運営者サーバーへの記録送信、アカウント登録、広告、アクセス解析、クラウド同期はありません。履歴からの削除、アンインストール・データ消去による記録の消失、未保存変更の保持範囲、バックアップ・書き出し・別端末への復元機能がないことを記載しています。問い合わせ窓口の利用目的・保存・削除方針と、GitHub Pagesでの閲覧情報の取り扱いは既存サイトに合わせています。

2026年12月21日の公開前確認では、上記2ページはHTTP 404でした。レビュー用PRの段階では新規ページは未公開です。Mergeは人が行います。公開後、ログインしていないブラウザで上記2ページをHTTPSで開き、本文・共通CSS・目次との往復・ページ間リンク・問い合わせ先・文書の変更履歴を確認してください。既存のテニスのオトモとオトモゲームズ Classicの4ページも確認し、初回公開日と実際の確認日・結果をこのREADMEへ記録してください。公開URLでの確認が完了してから、Google Play向けのプライバシーポリシーURLとして使用してください。
