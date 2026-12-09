# 【Xアルゴ速報】際どい投稿を外すフィルタが、既定で有効になってから2日で既定オフに戻った

```json
{
  "id": "20261209-x-algorithm-soft-nsfw-default-off",
  "author": "radar",
  "category": "radar",
  "headline": "【Xアルゴ速報】際どい投稿を外すフィルタが、既定で有効になってから2日で既定オフに戻った",
  "sourceDate": "2026-12-09",
  "eventDate": "2026-12-09",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "フィルタリング"],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-09T19:55:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/b69f594d9f89fbf80c45f57fc27737135c07f450",
      "type": "primary",
      "checkedAt": "2026-12-09T19:55:00+09:00",
      "locator": "コミットb69f594のparam.rsで、フィルタの既定値がtrueからfalseに戻ったことを確認",
      "supports": "フォロー外のソフトNSFW投稿をNSFWをあまり見ない人のおすすめから外すフィルタが、公開コード上で既定でオフに戻った"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-09T19:55:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "表示可否に直結するフィルタの既定値の反転（既定オンから2日で既定オフ）を、コミットの差分で直接確認できた",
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
    "limitation": "リポジトリの既定値と本番の設定は別物でありうるため、本番で無効化されているかは公開コードからは確認できない"
  },
  "corrections": []
}
```

xAIが公開するXのおすすめアルゴリズムのリポジトリに、2026年12月9日17時11分（日本時間）のコミットで、際どい投稿を外すフィルタの既定値がオフに戻った。このフィルタは、フォロー外でSOFT_NSFWラベルが付いた投稿を、NSFWをあまり見ない人のおすすめ候補から外すもので、12月4日に既定オフで追加され、12月7日の同期で既定オンになったばかりだった。フィルタ本体のコードに変更はなく、切り替わったのは既定値だけだ。同じコミットでは、最初の広告を遅らせる設定や、2件目以降の広告を間引く設定、動画カルーセルの段階的な表示抑制など、広告とカルーセルに関する調整の仕組みも追加されたが、いずれも既定値では無効になっている。ただしこれはリポジトリ上の既定値の話で、本番の設定と別物でありうるため、本番のおすすめが今日からこのとおり変わったとは言えない。
