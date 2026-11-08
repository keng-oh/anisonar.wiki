# Concept

> 構想段階（2026-05）に書いた仕様書（旧 `docs/concept.md`）を元に、2026-11 に現状に合わせて直したもの。
> 現在のフェーズとテーマは [[Roadmap]]。
> 最新のデータ構造は `db/schema.rb`、技術スタックと開発手順はリポジトリの `CLAUDE.md` を参照。

## サービス概要

アニメ作品に紐づく楽曲情報（OP・ED・挿入歌・イメージソング）を網羅的に管理・検索できるデータベースサービス。楽曲データそのものを資産として、Spotify などのストリーミングサービスとのプレイリスト連携機能も提供する。

### ターゲットユーザー

- アニメファン（一般ユーザー）
- アニソンデータを活用したい外部サービス・企業（BtoB API）

### 収益モデル（将来）

- BtoB API 課金（月 1〜5 万円 × 複数社）
- プレミアム機能課金
- ストリーミングサービスへのアフィリエイト

## データソース

### Annict API

- GraphQL API でアニメ・シリーズ・エピソード情報を取得
- 取得できる主なフィールド: `title` / `seasonYear` / `seasonName` / `mediaType` / `seriesList`
- 楽曲情報は Annict には含まれないため別途収集が必要

### 楽曲データ収集フロー

```text
n8n のワークフローが Wikipedia の記事を前処理し、LLM で楽曲を抽出
  ↓
クロールキュー（crawl_requests）経由で Rails に取り込む（AI ボット用ユーザーの作成として記録）
  ↓
定期ジョブで Spotify のトラックを照合し、platform_links に紐づける
```

- AI の収集結果を正とし、誤りは後から直す。承認・自動承認の仕組みは作らない（[[Roadmap]] の「やらないこと」、[承認の仕組みの削除](https://github.com/keng-oh/anisonar/pull/71)）
- Spotify の照合は取り込みから分離して定期ジョブで行う（[#69](https://github.com/keng-oh/anisonar/issues/69)）
- サントラ・キャラソンは Spotify のアルバム単位で取り込む予定（[#25](https://github.com/keng-oh/anisonar/issues/25)）

### Spotify API

- 曲名・アーティスト名で検索して Track ID を取得
- 取得できる主なフィールド: `id` / `name` / `artists` / `album` / `popularity` / `preview_url`
- 2026 年 2 月の API 変更で一部エンドポイントが削除・変更されているため最新仕様を要確認

## ドメインの考え方

### アニメとシリーズ

アニメ（`animes`）とシリーズ（`anime_series`）は Annict から同期する。アニメはシリーズに属し、シリーズ内の順序（`series_order`）を持つ。

### 楽曲とアニメ

楽曲（`songs`）はアーティスト1件に属し、アルバム（`albums`、Spotify）に属することもある。
アニメ（`anime_songs`）またはシリーズ（`series_songs`）に、種別付きで紐づく。
種別は OP / ED / 挿入歌 / イメージソング / サントラ / その他。

配信サービスへのリンクは `platform_links`（Spotify / Amazon Music / Apple Music の枠があり、現在紐づけているのは Spotify）。

### アーティストの種別と関係

種別（`artist_type`）は次の4種。

| 種別 | 意味 |
| --- | --- |
| person | 個人（声優・歌手） |
| unit | ユニット・グループ |
| character | キャラクター。出演アニメを `anime_id` で持つ |
| joint | 連名のクレジット（「A feat. B」「A×B」など） |

関係（`artist_relations`）は次の3種。

```text
水瀬いのり（person）
  ├ voice_of → 紡木咲（character）
  └ member_of → i☆Ris（unit）

鈴木このみ（person）
  └ credited_in → 鈴木このみ feat. Ashnikko（joint）
```

## 画面

2026-11 時点で実装されているもの。足す画面は [[Roadmap]] の「公開準備」で決める。

### 一般ユーザー向け

- トップ（Spotify で聴ける OP・ED を1曲ずつ見せるカバーフロー）
- アニメ一覧・検索
- アニメ詳細（関連楽曲一覧）
- シリーズ詳細
- マイページ（ログイン時）

楽曲詳細・アーティスト詳細のページはまだ無い。

### 管理画面

- ダッシュボード
- アニメ・楽曲・アーティストの一覧と編集（Spotify の手動紐づけ、連名のメンバー編集を含む）
- 外部連携: カバー画像の取得、クロール依頼の一覧と投入・再試行、Annict 同期
- Sidekiq の管理画面
