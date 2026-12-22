# Architecture

コードの構造で、ISSUE をまたいで役立つことをまとめる。データ構造の正は `db/schema.rb`。

## 管理画面の一覧（絞り込み・並べ替え・ページ送り）

- 一覧は `params` を見てモデルの scope をつなぐ形。並べ替えは `SORT_OPTIONS`、選択式の絞り込みは
  `PLATFORM_FILTERS`（楽曲）/ `CRAWL_FILTERS`（アニメ）のような許可リストのハッシュで受け、任意の値を SQL に渡さない。
  例: `Admin::AnimesController#filtered_animes`
  （出典: https://github.com/keng-oh/anisonar/issues/85 ）
- ページ送りは Pagy 43 の `@pagy.page_url(n)` を使う。これはリクエストのクエリをすべて引き継いで `page` だけ差し替えるので、
  絞り込みの条件はページ送りで自然に保たれる。条件が消えるのは、条件なしの `admin_xxx_path` へリダイレクト・リンクしている箇所
  （編集画面の保存・キャンセルなど）
  （出典: https://github.com/keng-oh/anisonar/issues/85 ）
- 楽曲はアニメ（`anime_songs`）とシリーズ（`series_songs`）の両方に種別付きで紐づく。楽曲を種別やアニメで絞り込む・並べるときは、
  両方の経路を見ないとシリーズにだけ紐づく曲が漏れる
  （出典: https://github.com/keng-oh/anisonar/issues/85 ）
- 1 対多の数え上げで並べるときは、`joins` + `group` ではなく相関サブクエリ（`ORDER BY (SELECT COUNT(*) ...)`）にする。
  `includes` や pagy の件数取得（`count`）と干渉しないため
  （出典: https://github.com/keng-oh/anisonar/issues/85 ）

## アニメのシーズンの値

- `animes.season` は `"2025-spring"` の形の文字列（季節は `winter` / `spring` / `summer` / `autumn`、並びは `Anime::SEASON_NAMES_IN_ORDER`）。
  Annict 同期は季節が無い作品を `nil` にする。`Anime.season_label` は `"2025-"`（年だけ）も「2025年放送」と表示できる。
  年・季節での絞り込みは `Anime.by_year` / `Anime.by_season_name`（`LIKE` で前方・後方一致）
  （出典: https://github.com/keng-oh/anisonar/issues/85 ）
- 文字列のままでは時系列で比較できない（`autumn` < `spring` < `summer` < `winter` の順になる）。前後を比べるときは年と
  `Anime::SEASON_NAMES_IN_ORDER` の添字で比べる。Annict 同期は指定したシーズンの作品を取り込むので、放送前の作品も `animes` に入りうる
  （出典: https://github.com/keng-oh/anisonar/issues/106 ）

## シリーズのクロールと曲の帰属

- シリーズに属する作品は、シリーズ単位でクロール依頼を 1 件にまとめる（`CrawlRequests::EnqueueService`）。
  **一度依頼したシリーズは、依頼の状態を問わず再び依頼されない**。クロールの後に追加された新シーズンには、曲が無いのが普通
  （出典: https://github.com/keng-oh/anisonar/issues/106 、対応は https://github.com/keng-oh/anisonar/issues/109 ）
- シリーズ単位の依頼で n8n が `anime_id` を付けずに返した曲は、シリーズ共通曲（`series_songs`）になる
  （`Songs::ArtistResolver#build_song_data`）。n8n がシーズンを判別できなかった曲がここに溜まる
  （出典: https://github.com/keng-oh/anisonar/issues/106 ）

## 管理画面のインクリメンタルサーチ

- 楽曲の編集画面の「紐付けアニメ」「紐付けシリーズ」が実例（`app/views/admin/songs/_form.html.erb`、Alpine.js の `x-data`）。
  `/api/admin/animes?q=` / `/api/admin/anime_series?q=` を 300ms のデバウンスで叩き、選んだものを hidden の input に書き出す。
  API は最大 30 件を返す
  （出典: https://github.com/keng-oh/anisonar/issues/85 ）

## 通知（ntfy / Discord）

- `Notifications::Channels::Ntfy` / `Discord` の `notify(message)` は、URL が未設定なら何もしない。Ntfy はヘッダが `Title: Anisonar Error` / `Priority: high` に固定されているので、エラー以外（定期点検の要約など）に使うときはタイトルと優先度を渡せるようにする（出典: https://github.com/keng-oh/anisonar/issues/90 ）
- エラーは `Rails.error.report` → `Notifications::ErrorReporter`（`config/initializers/error_reporting.rb` で購読）経由で送られる。`handled: true` のものは送らない（出典: https://github.com/keng-oh/anisonar/issues/90 ）

## 認証（Devise）

- Devise の `registrations` コントローラは**新規登録（new / create）とアカウント編集（edit / update / destroy）を兼ねる**。
  モデルから `:registerable` を外すと、マイページから入るアカウント編集（`/users/edit`）まで消える。
  新規登録だけを閉じるなら、`devise_for :users, skip: :registrations` にして edit / update / destroy のルートを
  `devise_scope :user` で足し直す（出典: https://github.com/keng-oh/anisonar/issues/150 ）
- `app/views/devise/shared/_links.html.erb` は `devise_mapping.registerable?`（モデルの設定）で新規登録リンクを出すかを決める。
  ルートだけ外してモデルに `:registerable` が残っていると、リンクの生成で例外になる。リンク側も合わせて直す
  （出典: https://github.com/keng-oh/anisonar/issues/150 ）

## 一般向けページとレイアウト

- 一般向けの画面は、トップ（`/`、棚の年を `?year=` で持つ）・アニメ一覧（`/animes`、`q` / `season` / `page`）・アニメ詳細・シリーズ詳細。
  `/shelf_songs` はトップの棚の続きを返す HTML 断片（`render layout: false`）で、`<head>` を持つ独立したページではない
  （sitemap や meta の対象にしない）
- `application` レイアウトは一般向けページのほか、Devise の画面（ログイン・新規登録など）とマイページでも使う。管理画面は `admin` レイアウト。
  一般向けページだけに出したい head の要素（description・OGP・canonical など）は、レイアウトで常に出さず、ページ側で指定したときだけ出す
- 本番は `config.assume_ssl = true` で `config.hosts` が `APP_HOST`。絶対 URL は `request.base_url` から作れば足りる
  （出典: https://github.com/keng-oh/anisonar/issues/151 ）
- 一般向けページと管理画面・ログイン画面は同じ JS/CSS を読むので、互いの移動も Turbo の遷移になる。アクセス解析のように一度読み込むと
  `history.pushState` を捕まえ続けるスクリプトを一般向けページだけに入れても、Turbo で移った先（管理画面など）まで数えられてしまう。
  Turbo 8 は遷移先のレスポンスに `<meta name="turbo-visit-control" content="reload">` があると `pushState` をせずにフルリロードする
  （`renderPage` で `shouldRender` が偽なら `changeHistory` しない）ので、計測しないページ側にこの meta を出せば防げる。
  逆向き（計測しないページ → 一般向けページ）は、Turbo が新しい `<head>` の `<script>` を実行するので計測が始まる。
  ブラウザの「戻る」（popstate）は URL の変化が先に起きるので防げない
  （出典: https://github.com/keng-oh/anisonar/issues/153 ）

## 利用者の情報と外部送信

プライバシーポリシーに書く内容の根拠。外部のスクリプト・iframe・画像を一般向けページに足したら、ポリシーの「外部サービスへの情報の送信」も直す。

- このサイト自身の Cookie: レイアウトの `csrf_meta_tags` が CSRF トークンをセッションに書くので、ログインしていない訪問者にも Rails のセッション Cookie が付く。
  ログイン維持（Devise の `rememberable`）の Cookie はログインした人だけ。`localStorage` 等は使っていない
- 外部に送られるもの:
  - Cloudflare Web Analytics（Cookie なし。パスのみ・参照元・端末・国・表示速度）
  - Spotify の埋め込みプレーヤー（トップページの iframe と `spotify_player.js`。曲の行の「Spotify で聴く」はリンクなので押すまで送信なし）
  - 作品の画像（`animes.cover_image_url` を `<img>` で直接読む。主に AniList の配信）
- 電気通信事業法の外部送信規律に当たるかは判断せず、公表事項（送信される情報・送信先・目的）を満たす一覧をポリシーに置く方針
  （出典: https://github.com/keng-oh/anisonar/issues/154 ）

## 問い合わせ

- 問い合わせの手段は「問い合わせ専用のメールアドレスをページに載せる」（フォームは作らない）。公開リポジトリなので、アドレスはコードに書かず環境変数 `CONTACT_EMAIL` で渡す
  （出典: https://github.com/keng-oh/anisonar/issues/155 ）
- CSP は未設定（`config/initializers/content_security_policy.rb` は全部コメント）で、Alpine.js は全ページで `Alpine.start()` 済み。ビューの `x-data` のインライン式がそのまま使える。
  system spec は無いので、JavaScript で組み立てる表示は request spec では確かめられない
  （出典: https://github.com/keng-oh/anisonar/issues/155 ）
- 以下はフォームを検討したときに調べたこと（今は使っていない）:
- メールは本番が Resend（`delivery_method = :resend`）、開発・ステージは mailhog への SMTP。送信元・返信先は `ApplicationMailer` の `MAILER_FROM` / `MAILER_REPLY_TO`。
  `deliver_later` は Sidekiq で動き、再試行を使い切ったジョブは `death_handlers` → `Rails.error.report` → ntfy / Discord に通知される
- Rails 8.1 の `rate_limit` は `config.cache_store`（本番 `solid_cache_store`、テスト `null_store`）に数える。`store:` の既定値はクラス定義時に決まるので、
  テストで上限超えを作るには `ActiveSupport::Cache::NullStore#increment` の戻り値を差し替える
- 本番は Cloudflare Tunnel 経由なので、接続元で絞るときは `CF-Connecting-IP` を優先し、無ければ `request.remote_ip`（本番での `remote_ip` の値は未確認）
  （出典: https://github.com/keng-oh/anisonar/issues/155 ）

## 環境の判定と公開ページ

- ステージは `RAILS_ENV=staging` で動く（`config/environments/staging.rb` が `production.rb` を読み込み、違いだけ上書きする）。
  本番だけの挙動（検索エンジンの巡回を許す、など）は `Rails.env.production?` で分岐でき、ステージでは `false` になる
  （出典: https://github.com/keng-oh/anisonar/issues/152 ）
- `public/` の静的ファイル（`robots.txt` など）はルーティングより先に返される。環境ごとに内容を変えたいものは、
  静的ファイルを消してコントローラで返す
  （出典: https://github.com/keng-oh/anisonar/issues/152 ）
- 本番は `config.assume_ssl = true` と `config.hosts = [APP_HOST]` なので、`_url` ヘルパーはリクエストから `https://<APP_HOST>/...` の
  絶対 URL を作れる（sitemap・OGP などに新しい環境変数は要らない）
  （出典: https://github.com/keng-oh/anisonar/issues/152 ）
- トップの棚の年の切り替えは `/?year=YYYY`（`/shelf_songs` が断片であることは「一般向けページとレイアウト」）
  （出典: https://github.com/keng-oh/anisonar/issues/152 ）
- アニメ詳細は `anime_songs` だけを表示し、シリーズ共通曲は出さない。`Anime.with_songs` はシリーズ共通曲しか無いアニメも含むので、
  「詳細ページに曲が出るアニメ」を選ぶときは `anime_songs` の有無で絞る
  （出典: https://github.com/keng-oh/anisonar/issues/152 ）
