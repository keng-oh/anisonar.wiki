# Ext-Annict

Annict GraphQL API について調べて分かったこと。同期は `app/services/annict/`。

## 作品のキャスト（キャラクターと声優）

- スキーマ（beta。`annict/annict` リポジトリの `rails/app/graphql/beta/schema.graphql`）では、`Work.casts`（Connection）から
  `Cast { name, nameEn, sortNumber, character { name, nameKana, series }, person { name, nameKana } }` が取れる
- 名前に声優名が付いていないキャラクターの声優を探す情報源になる。キャラクターのアーティストは所属アニメを持つので、
  そのアニメのキャストでキャラクター名が一致する人を探せば、同名の別キャラと取り違えにくい
- スキーマで確認しただけで、実 API での取得はまだ試していない（トークンが要る）
- 今の同期（`Annict::SyncAnimesService` の `searchWorks`）はキャストを取っていない
- 出典: https://github.com/keng-oh/anisonar/issues/76 、https://github.com/keng-oh/anisonar/issues/108
