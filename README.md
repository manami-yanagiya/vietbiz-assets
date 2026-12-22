# vietbiz-assets

> **引継ぎ（2026年12月）**：セミナーページ・Zoomウェビナー・サムネイル作業の手順は [`docs/HANDOVER_seminar.md`](docs/HANDOVER_seminar.md)、AI向けの作業手順は [`skills/vietbiz-seminar-pages/SKILL.md`](skills/vietbiz-seminar-pages/SKILL.md) を参照。
> このリポジトリは公開です。顧客名・社外秘情報・パスワード・APIキーは置かないこと（Zoomの認証情報は GitHub Secrets のみ）。


- リポジトリ：`mhhatakoshi-sys/vietbiz-assets`（移管したら、ここを新しい OWNER/vietbiz-assets に書き換える）
- 記事作成の手順は Claude のスキル `vietbiz-daily-articles` にある（このリポジトリには置かない）

VietBiz（vietbiz.jp）記事用の画像置き場（公開）。WordPressは raw.githubusercontent.com のURLから画像を取り込む。

- `specs/` サムネイルの指定（JSON）。pushするとGitHub Actionsが `thumbs/` に描画
- `thumbs/` アイキャッチ画像（1200×800）
- `charts/` 本文用の図表
- `photos/` 自社で権利を持つ背景写真（任意。spec の `photo_path` で指定）
- `brand/` ロゴ（`logo_vietbiz.png` を置くと優先して使用）
- `tools/make_thumbnail.py` サムネイルの型（既存サムネイル踏襲）
