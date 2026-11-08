# Ext-n8n

楽曲の収集で使っている n8n のワークフローについて調べて分かったこと。Rails 側は `app/controllers/api/n8n/` と
`CrawlSongsImportJob`。ワークフローの中身はリポジトリには無く、n8n の上にある。

## 楽曲収集のワークフロー（「アニソンDB 楽曲収集 v2（Wikipedia前処理）」）

- 毎時起動し、`GET /api/n8n/crawl_requests?status=pending&limit=1` で依頼を 1 件取り、`PATCH` で `crawling` にする。
  認証は `N8N_API_TOKEN` の Bearer。開発用には手動のトリガーがあり、開発環境の API に向けて動かせる
- 資料は Wikipedia だけ（MediaWiki API の `action=parse&prop=wikitext`）。依頼の URL の記事と、その「(アニメ)」版を取る。
  どちらにも主題歌の節が無いときだけ、検索で見つけた記事を 1 件使う（別シリーズの記事が混ざるのを防ぐため）
- 前処理（Code ノード）: 主題歌・挿入歌などの節だけを取り出し、表は rowspan / colspan を展開して 1 行 1 曲にし、
  作詞・作曲などの列を落とす。基本情報欄（Infobox）の主題歌の項目も資料に加える。資料は 6 万字で切る
- LLM は DeepSeek（`deepseek-v4-flash`、n8n の資格情報）。プロンプトには対象の作品一覧（id・タイトル・シーズン）を JSON で渡し、
  曲ごとに `anime_id` を選ばせる。判断できなければ null で、Rails ではシリーズ共通曲（`series_songs`）になる
- 後処理: 正規化した曲名で重複を除き、**資料に曲名が含まれない曲は作話とみなして捨てる**。
  1 曲も残らなければ依頼を `failed` にする（空のまま POST すると `done` になり、二度と依頼されないため）
- 歌唱者の補正: 曲名にリンクがあれば曲の個別記事の Infobox の Artist で、CD のクレジットにそろえる。
  歌唱者が分からない曲は検索（Firecrawl）の結果から LLM に答えさせ、それでも分からなければ登録しない
- 失敗時は依頼を `failed`（`error_message` に理由）にして ntfy に通知する
- LLM を使う別の処理（帰属の付け替えなど）を足すときは、このワークフローの Wikipedia の取得と前処理のノードを
  そのまま流用でき、資料に根拠が含まれるかを後処理で確かめる作り方もまねられる
- 出典: https://github.com/keng-oh/anisonar/issues/107
