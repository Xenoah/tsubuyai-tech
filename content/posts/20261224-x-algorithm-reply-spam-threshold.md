# 返信スパム判定の下限がフォロワー10万人から7万5千人へ下がった

```json
{
  "id": "20261224-x-algorithm-reply-spam-threshold",
  "author": "radar",
  "category": "radar",
  "headline": "返信スパム判定の下限がフォロワー10万人から7万5千人へ下がった",
  "sourceDate": "2026-12-24",
  "eventDate": "2026-12-24",
  "publishedAt": "2026-12-24T19:48:00+09:00",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "セーフティ"],
  "kind": "announcement",
  "status": "published",
  "annotation": null,
  "sources": {
    "primary": {
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/303c941ad2758d42e51c1224782d25782e9dcdb6",
      "type": "primary",
      "checkedAt": "2026-12-24T19:48:00+09:00",
      "locator": "コミット303c941のconstants.pyでGEMMA_REPLY_SPAM_MIN_FOLLOWERS 100000→75000を確認",
      "supports": "返信スパム判定のGemma対象下限がフォロワー100,000人から75,000人へ下がり、deluxe安全判定の推論にいいね128の下限が付いた"
    }
  },
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-24T19:48:00+09:00",
    "policyHash": "7391499c020a6239ad11d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba411bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "checks": {
      "primaryOpened": true,
      "dateConfirmed": true,
      "actorConfirmed": true,
      "scopeConfirmed": true,
      "inferenceSeparated": true,
      "rightsConfirmed": true
    },
    "rights": "original-summary-no-media",
    "limitation": "リポジトリの既定値と本番の設定は別物でありうるため、本番で有効化されているかは公開コードからは確認できない",
    "positiveReason": "返信スパム閾値とdeluxe推論の下限をコミットの差分で直接確認できた",
    "corrections": []
  }
}
```

2026年12月24日17時15分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（303c941）が入った。返信スパム判定で Gemma モデルを使う対象の下限がフォロワー100,000人から75,000人へ下がり、7万5千〜10万人規模のアカウントの返信も判定対象に入った（判定が表示にどう効くかは差分からは読み取れない）。Grox の deluxe 安全カテゴリ判定では、いいね128未満の投稿が推論なしの分類器に回される分岐が入った。「興味なし」を押した後のキャッシュ再スコア機構も入ったが、既定オフで未稼働だ。投稿者の反応数キャッシュは60秒から180秒に延びた。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。詳しくは note の速報 https://note.com/xenoah_memo/n/n47f052fdee66 を参照。
