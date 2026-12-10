# 【Xアルゴ速報】再ランキング側で、同じメディアを持つ重複投稿を落とす仕組みが既定で有効になった

```json
{
  "id": "20261210-x-algorithm-content-dedup",
  "author": "radar",
  "category": "radar",
  "headline": "【Xアルゴ速報】再ランキング側で、同じメディアを持つ重複投稿を落とす仕組みが既定で有効になった",
  "sourceDate": "2026-12-10",
  "eventDate": "2026-12-10",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "重複除去"],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-10T15:00:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/26cc435747ccf318aa57aba1aa4d0e2960405f91",
      "type": "primary",
      "checkedAt": "2026-12-10T15:00:00+09:00",
      "locator": "コミット26cc435のparam.rsで、vm-rankerのコンテンツ重複除去が既定で有効になったことを確認",
      "supports": "おすすめの再ランキングで、同じメディアを持つ重複投稿を落とす仕組みが、公開コード上で既定で有効になった"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-10T15:00:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "おすすめの再ランキングで同じメディアの重複投稿が減り、表示の多様性が高まる前進を、コミットの差分で直接確認できた",
    "rights": "original-summary-no-media",
    "checks": {
      "primaryRead": true,
      "dateChecked": true,
      "claimsSupported": true,
      "notMisleading": true,
      "noNegativeFocus": true,
      "rightsChecked": true,
      "rulesRead": true
    },
    "limitation": "リポジトリの既定値と本番の設定は別物でありうるため、本番で有効化されているかは公開コードからは確認できない"
  },
  "corrections": []
}
```

2026年12月10日11時49分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（26cc435）が入った。おすすめの再ランキング側（vm-ranker）のコンテンツ重複除去が既定で有効になった。スコアが高い順に、先に残った投稿と元投稿・引用元・メディア（メディアIDまたはMD5ハッシュ）を共有する候補を落とすため、同じ画像や動画を使い回した投稿や引用・リポストは、スコアが最も高い1件だけが残る。動画カルーセルの「表示を減らす」非表示期間が3日から30日へ延び、投稿詳細画面の表示ルール（DesTweetDetail）も追加された。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
