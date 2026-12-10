# 【Xアルゴ速報】再ランキング側で、同じメディアを持つ重複投稿を落とす仕組みが既定で有効になった

```json
{
  "id": "20261210-x-algorithm-content-dedup",
  "author": "radar",
  "category": "radar",
  "headline": "【Xアルゴ速報】再ランキング側で、同じメディアを持つ重複投稿を落とす仕組みが既定で有効になった",
  "sourceDate": "2026-12-10",
  "eventDate": "2026-12-10",
  "tags": [
    "xai",
    "x-algorithm",
    "algorithm",
    "recommendation",
    "timeline"
  ],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-10T14:50:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/26cc435747ccf318aa57aba1aa4d0e2960405f91",
      "type": "primary",
      "checkedAt": "2026-12-10T14:50:00+09:00",
      "locator": "コミットの差分で変更を確認した。",
      "supports": "xAIの公開リポジトリに2026年12月10日のコミットがあり、vm-rankerのコンテンツ重複除去が既定で有効になり、動画カルーセルの非表示期間が3日から30日へ延び、投稿詳細画面向けの表示可否ルールが追加された。"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-10T14:50:00+09:00",
    "policyHash": "7391499c0b5c1ad7e59e2b3ebea8f2e7eb2dbd8cafb62a4b3b1cc1d1f8ef5b7",
    "agentRuleHash": "8b90fe7cd3c3e9a5f9d25bb4b6d3c4c4f4d0dcfc7e2b57ce4ce7b1a5eacbd8de6",
    "evidenceScope": "primary-statement",
    "positiveReason": "おすすめの再ランキングで同じメディアの重複投稿が減り、表示の多様性が高まる前進だから。",
    "rights": "original-summary-no-media",
    "checks": {
      "sourceVerified": true,
      "dateVerified": true,
      "factualAlignment": true,
      "positiveFraming": true,
      "rightsVerified": true,
      "agentRulesVerified": true
    },
    "limitation": "公開リポジトリの既定値の変更であり、本番環境の設定が同じとは限らない。"
  },
  "corrections": []
}
```

2026年12月10日、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（26cc435）が入った。おすすめの再ランキング側（vm-ranker）のコンテンツ重複除去が既定で有効になった。スコアが高い順に、先に残った投稿と元投稿・引用元・メディア（メディアIDまたはMD5ハッシュ）を共有する候補を落とすため、同じ画像や動画を使い回した投稿や引用・リポストは、スコアが最も高い1件だけが残る。動画カルーセルの「表示を減らす」非表示期間が3日から30日へ延び、投稿詳細画面の表示ルール（DesTweetDetail）も追加された。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
