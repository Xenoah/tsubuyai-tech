# 【Xアルゴ速報】動画投稿の予測への重みが0から25へ、引用は5から7へ引き上げられた

```json
{
  "id": "20261215-x-algorithm-ranking-weights",
  "author": "radar",
  "category": "radar",
  "headline": "【Xアルゴ速報】動画投稿の予測への重みが0から25へ、引用は5から7へ引き上げられた",
  "sourceDate": "2026-12-15",
  "eventDate": "2026-12-15",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "ランキング"],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-15T13:50:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/613091db2800fe843e3a3957eb3edf44e71215aa",
      "type": "primary",
      "checkedAt": "2026-12-15T13:50:00+09:00",
      "locator": "コミット613091dのparam.rsで、ランキング重み3件の既定値変更を確認",
      "supports": "動画投稿の予測への重みが0から25へ有効化され、引用の重みが5から7へ上がり、興味なしの重みが-61.8へ強まった"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-15T13:50:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "ゼロだった重みが有効化されるなど、ランキングの重み付けの変化をコミットの差分で直接確認できた",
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

2026年12月15日11時14分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（613091d）が入った。パラメータ同期（2026年12月14日16時00分36秒UTC）で、ランキングの重みが3つ変わった。動画投稿の行動の予測（post_video）への重みが0.0から25.0へ有効化され、引用（quote）への重みが5.0から7.0へ上がり、「興味なし」（not_interested）へのマイナスの重みが-55.72から-61.8へ強くなった。スコアリングのシーケンス長上限も1024から2048へ倍増し、動画のオーバーレイ検出の安全フローが投稿の約1%を対象に加わった。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
