# 【Xアルゴ速報】際どい投稿を、NSFWをあまり見ない人のおすすめから外すフィルタが既定で有効になった

```json
{
  "id": "20261208-x-algorithm-soft-nsfw-default-on",
  "author": "radar",
  "category": "radar",
  "headline": "【Xアルゴ速報】際どい投稿を、NSFWをあまり見ない人のおすすめから外すフィルタが既定で有効になった",
  "sourceDate": "2026-12-08",
  "eventDate": "2026-12-08",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "フィルタリング"],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-08T14:07:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/c0101e4d732a6dd950a7eddcb428405a01565365",
      "type": "primary",
      "checkedAt": "2026-12-08T14:05:00+09:00",
      "locator": "コミットc0101e4の home-mixer/params/param.rs で、EnableNonNsfwConsumerSoftNsfwFilterとEnableOrganicSameAuthorAdFilterの既定値がfalseからtrueに変わったことを確認",
      "supports": "フォロー外のソフトNSFW投稿をNSFWをあまり見ない人のおすすめから外すフィルタと、同じ著者の通常投稿がある場合にその著者の広告を外すフィルタが、公開コード上で既定で有効になった"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-08T14:07:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "表示可否と広告の混在に直結する2つのフィルタの既定有効化を、コミットの差分で直接確認できた",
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

xAIが公開するXのおすすめアルゴリズムのリポジトリに、2026年12月8日13時9分（日本時間）のコミットで、2つのフィルタの既定値が有効に切り替わった。1つは、フォロー外でSOFT_NSFWラベルが付いた投稿を、NSFWをあまり見ない人のおすすめ候補から外すフィルタで、12月4日に追加された時点では既定で無効だった。フォロー中の投稿や、NSFWをある程度見る人・よく見る人にはかからない。もう1つは、同じフィードに通常投稿として現れている著者の広告を外すフィルタで、12月6日に追加された時点では既定で無効だった。あわせて、透明性ツールUnder the Hoodのラベル一覧にSOFT_NSFWの説明が追加された。ただしこれはリポジトリ上の既定値の話で、本番の設定と別物でありうるため、本番のおすすめが今日からこのとおり変わったとは言えない。
