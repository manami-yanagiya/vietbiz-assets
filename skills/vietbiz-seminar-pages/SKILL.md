---
name: vietbiz-seminar-pages
description: VietBiz（vietbiz.jp）のセミナーページとZoomウェビナーを作る・直す・バナー（サムネイル）を作って設定し、プレビューを送るとき。
---

# VietBiz セミナーページ・Zoomウェビナーの作成と更新

セミナーは「WordPressのセミナーページ（投稿タイプ seminar）」と「Zoomウェビナー」の2つで1セット。日時・時間・タイトル・講演者・質疑応答の有無は、ページ・Zoom・サムネイルの3か所で必ずそろえる。公開は必ず人の承認後。作業は下書きで行い、プレビューURLを送る。

## 基本ルール
- 申込ボタン（視聴登録はこちらから）はZoomのウェビナー登録ページへ移動させる。サイト内の申込フォーム（seminar-apply、[mwform_formkey key="4900"]）は使わない
- ページ本文はいつものフォーマットを崩さない：セミナー説明／本ウェビナーは以下のような方におすすめです／ウェビナー概要／目次／スピーカーのご紹介／お問い合わせ先
- ホアさんの回は45分・質疑応答あり。齊藤さんの回は回ごとに確認する
- 質疑応答ありの書き方：「実施時間：45分（質疑応答を含む）」「※講演の最後に質疑応答の時間を設けます。」、目次の最後に「N．質疑応答」
- 日時の書き方：「日時：2027年2月17日（水）15:00〜15:45（日本時間）／13:00〜13:45（ベトナム時間）」
- 内容を作り直すときは、元の下書きの構成に引きずられない。事業の全体像など、ユーザーが求める切り口で一から組み立て、案を見せて承認をもらってから反映する
- タイトル案に「エコシステム経営」のような硬い横文字の言い回しは使わない
- タイトルを変えるとバナーも作り直しになるので、タイトルを先に確定させる

## 使う道具
- WordPressの編集：管理者でログインしたChrome（Claude in Chrome）の編集画面。セミナーはREST APIに出てこず、WPVibeの接続アカウントは管理者ではないため、WP-CLIも使えない
- 画像の取り込み：WPVibe upload_media（GitHubのraw URLを渡す）。post_id指定のアイキャッチ設定はセミナーでは効かないので、設定は編集画面で行う
- Zoomの作成・更新：GitHubリポジトリ vietbiz-assets の zoom/specs/<slug>.json を push → Actions（zoom-webinars）
- Zoom登録ページのバナー・ロゴ：Zoom管理画面（us06web.zoom.us、主催アカウントは社内で管理）の「ブランディング」タブで手作業。APIでは変えられない
- バナー生成：tools/seminar_design.py

## 手順
1. 内容（タイトル・説明・おすすめ・目次）を決め、ユーザーの承認をもらう
2. Zoom：新規は copy_from_id（1/13回 88492038090）で設定をコピーして作成。既存の更新は update_webinar_id と force:true（名前・時間・説明文）、日時も変えるときは update_start_time:true。説明文（agenda）の日時・実施時間・質疑応答の一文も直す。登録URLは zoom/out/<slug>.json の registration_url
3. WordPress下書き：編集画面で本文と次の欄を入れて「下書き保存」
   - Taking classes（field_6200eace06b29）：オン（オフだと「受講受付終了」と表示される）
   - Taking classes text：受講受付中
   - Button label：視聴登録はこちらから
   - Shortcode（field_627dd592778c4）：Zoomの登録URL
   - Title（field_627b8ed427768）：ページタイトル。Content（field_627b8efd27769）：日時の1行
   - カテゴリー「ベトナムビジネス」（ID 306）、Yoast SEOのタイトル・説明文・キーワード、スラッグ
4. バナーを作る（下の方針）→ GitHubの seminar/out に置く → upload_media → 編集画面で Top content（field_627b5f24c7409）に <img class="alignnone size-full wp-image-ID" src="…" width="1080" height="720" /> を入れ、アイキャッチ（_thumbnail_id）も同じ画像にして保存
5. 編集画面の「プレビュー」ボタンから開いて確認：受講受付中・バナー・Zoomへのボタン・日時・講演者の肩書き
6. Zoom管理画面 → ウェビナー →「ブランディング」：バナーを変更し、ロゴ（VietBiz by OneValue、300×110px）を入れる。登録ページを開いて表示を確認
7. プレビューURL（https://vietbiz.jp/?post_type=seminar&p=<ID>&preview=true）を一覧にして送り、承認をもらってから公開する

## バナー（サムネイル）の方針（崩さない）
- 1080×720。色は青・紺系で統一。赤はお正月の初回だけの特別仕様
- 講演者は背景を切り抜いた人物写真を大きく、画面下に接地させる。丸く切り抜かない、太い枠で囲まない（丸い写真が入る bigdate とアーチ型 arch は使わない）
- 国旗アイコン・角丸ラベル・円の線などの飾りは使わない
- 背景はテーマが一目で分かる実写写真。文字側を紺で暗くし、人物側は写真を見せる
- 人の顔や手のアップの写真は避ける（タイトルの後ろに顔が来ないよう、必要なら mirror で左右反転）
- 白地の型（editorial・block）は魅力が弱いので避け、photo / gradient / navy / stripe / split / band をローテーションする（日付の近い回で同じ型を続けない）
- 講演者の肩書きはページと同じ表記にする。長い場合はツールが会社名と肩書きを2行に分ける
  - 齊藤 大将：ONE-VALUE株式会社／M&A・市場参入コンサルティング事業部 プロジェクトマネジャー
  - フィ ホア：ONE-VALUE株式会社 代表取締役
- 長い副題は lines を分けて2行にし、背景の線や写真にかからないようにする
- 作ったら一覧画像で全体を目視確認してから送る

```python
import sys; sys.path.insert(0, "tools")
import seminar_design as D
D.build({"layout": "photo", "bg": "photos/unsplash/xxx.jpg", "mirror": False,
         "lines": ["大見出し1", "大見出し2", "副題"], "main_lines": 2,
         "ymd": "2027-02-17", "jp": "15:00~15:45", "vn": "13:00~13:45",
         "speaker": {"id": "hoa", "name": "フィ ホア", "org": "ONE-VALUE株式会社", "role": "代表取締役"}}, "out.jpg")
```

## 写真の探し方
- まず photos/cand/<slug>/（Openverse CC0）を見る。合うものがなければ WPVibe search_images（Unsplash）で探す
- 作業環境から写真サイトへは直接ダウンロードできない。fetch/*.txt にURLを書いて push すると Actions（fetch-files）が ref/ に保存する。外部からの取得はユーザーの了承を得てから行う
- Unsplashの写真は撮影者のクレジットを photos/unsplash/CREDITS.md に残す

## よくあるトラブル
- プレビューで「受講受付終了」・バナーが出ない：Taking classes がオフ、またはプレビューが古い保存データを読んでいる。オンにして保存し、編集画面の「プレビュー」ボタンから一度開く
- ボタンがサイト内フォームに飛ぶ：Shortcode欄をZoomの登録URLに差し替える
- ページとZoomで日時が違う：ユーザーに正しい方を確認し、もう片方を合わせる
- ブラウザでスクリプトが止まる（ログイン入力欄に値が残ったタブ）：新しいタブで開き直す
- Zoomにログインしていない：ユーザーに、Claudeが操作しているChromeのタブでサインインしてもらう（パスワードは入力しない）

## 参考
- 2027年1〜2月13件のバナー設定：seminar/plans/2027_01-02_banner_plan.json
- 詳しい経緯・ID一覧：引継ぎ書「VietBizセミナーページ_引継ぎ書_202612.md」
