# Ext-Spotify

Spotify Web API で曲・アーティストを照合するときに分かっていること。実装は `app/services/spotify/`。

## 検索

- Search API の `limit` の上限は 10（2026 年 2 月の仕様変更。`Spotify::ArtistMatcher::TRACK_LIMIT`）
- `track:"曲名" artist:"名前"` のようにアーティスト名で絞ると、Spotify 側の表記がこちらと少しでも違うと0件になる。絞らずに `"曲名 名前"` で検索し、結果のアーティストと曲名をこちらで確かめる（[#79](https://github.com/keng-oh/anisonar/pull/79)、[#81](https://github.com/keng-oh/anisonar/issues/81)）
- 曲名は「曲名 - TV size」「曲名 (Anime Ver.)」のように装飾が付くので、`Spotify::ArtistMatcher.same_title?`（正規化して包含）で比べる

## 名義の表記

アニメの曲は、こちらのクレジットと Spotify のアーティスト名義が一致しないことが多い（[#81](https://github.com/keng-oh/anisonar/issues/81)）。

| こちらのクレジット | Spotify の名義 | 例 |
| --- | --- | --- |
| キャラ名（声優名） | キャラ名 (CV: 声優名) | めぐみん (CV: 高橋李依) |
| キャラ名（声優名） | 声優本人 | ユイ（LiSA）の曲が LiSA 名義 |
| キャラ名（声優名） | 作品名 | 物語シリーズのキャラクターソングは「物語シリーズ」名義。キャラクター名義のアーティストは無い |
| 連名 | 参加者が1人ずつ並ぶ（連名のアーティストは存在しない） | アクア (CV: 雨宮 天) と めぐみん (CV: 高橋李依) |

- 空白・全角半角・「CV:」の違いは、正規化して「CV:」を落とせば比べられる（`Artists::JointAutoDecomposer` の `credit_key`）
- 作品名義のトラックには、カバー・カラオケ・着メロ（「歌っちゃ王」「Mobile Melody Series」など）が同じ曲名で混ざる。アーティスト名が作品名と一致するものだけを採る
- 作品名の表記は記号が揺れる（「〈物語〉シリーズ」と「物語シリーズ」）
- 声優名義・作品名義のトラックからアーティストの Spotify ID を補完すると、キャラクターのレコードに声優や作品の ID が入ってしまう。ID を付けるのは名義が一致したときだけにする

## トラックの取得

- 紐づけたトラックのアーティスト（`track["artists"]`）は保存していない。`platform_links` にあるのはトラック ID だけ（`Spotify::TrackResolver`）。後からトラックのアーティストで点検するには、保存する仕組みを足すか取り直す必要がある（出典: https://github.com/keng-oh/anisonar/issues/90 ）
- 複数トラックを一度に取る `GET /tracks?ids=`（Get Several Tracks）は OpenAPI スキーマで `deprecated: true`。取り直すなら1曲ずつ `GET /tracks/{id}`（`Spotify::Client#get_track`）になるので、件数ぶんの呼び出しとレート制限を見込む（出典: https://github.com/keng-oh/anisonar/issues/90 ）

## アーティストの種別（個人・グループ）は取れない

- OpenAPI スキーマの `ArtistObject` の `type` は常に `artist` で、個人・グループ（ユニット）の区別が無い。`genres` / `followers` / `popularity` は deprecated
- そのため、アーティストの種別（person / unit）は Spotify からは判定できない（出典: https://github.com/keng-oh/anisonar/issues/76 ）

## アルバムの取得

- `GET /albums/{id}`（Get Album）と `GET /albums/{id}/tracks`（Get Album Tracks、`limit` 上限 50、`offset` でページ送り）は 2026 年 2 月の変更後も使える。複数アルバムを一度に取る `GET /albums`（Get Several Albums）は削除された。アルバムの `label` / `popularity`、トラックの `popularity` は返らない（出典: https://developer.spotify.com/documentation/web-api/references/changes/february-2026 、https://github.com/keng-oh/anisonar/issues/25 ）
- Get Album の `tracks` は最初の1ページ（最大 50 曲）だけ。`tracks.next` があれば Get Album Tracks で続きを取る。各トラックの `artists` に `id` と `name` があるので、アルバム単位で取るとトラックごとのアーティスト ID まで揃う（出典: https://github.com/keng-oh/anisonar/issues/25 ）
- `album_type` は album / single / compilation だけで、サントラ・キャラソンの区別は Spotify からは分からない（出典: https://github.com/keng-oh/anisonar/issues/25 ）
- 今の `albums` は、照合したトラックの収録アルバムとして作られる（`Spotify::TrackResolver`、管理画面の手動紐づけ）。多くは OP/ED のシングルで、収録曲を全部取り込むとカップリング曲・インスト・TV サイズも入る（出典: https://github.com/keng-oh/anisonar/issues/25 ）
