# 許可ギャンブルのフォロー外投稿を、避けたい人のおすすめから外すフィルタが入った

```json
{
  "id": "20261223-x-algorithm-gambling-filter",
  "author": "radar",
  "category": "radar",
  "headline": "許可ギャンブルのフォロー外投稿を、避けたい人のおすすめから外すフィルタが入った",
  "sourceDate": "2026-12-23",
  "eventDate": "2026-12-23",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "セーフティ"],
  "kind": "announcement",
  "status": "published",
  "publishedAt": "2026-12-23T13:37:00+09:00",
  "sources": [
    {
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/7e15606a396122627075f34345461fa9090c8ac2",
      "type": "primary",
      "checkedAt": "2026-12-23T13:37:00+09:00",
      "locator": "コミット7e15606のlicensed_gambling_content_filter.rsで新フィルタを確認",
      "supports": "許可ギャンブル事業者55アカウントのフォロー外投稿を、ギャンブルを避ける設定の閲覧者のおすすめから外すフィルタが追加され、直近検索クエリ上限が16件から32件になった"
    }
  ],
  "review": {
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "ギャンブルフィルタの実装と対象55アカウント、検索クエリ上限の数値変更をコミット差分で直接確認できた",
    "rights": "original-summary-no-media",
    "checks": {
      "primarySourceOpened": true,
      "sourceDateVerified": true,
      "headlineMatchesEvidence": true,
      "noUnsupportedClaims": true,
      "noMediaReuse": true,
      "attributionComplete": true,
      "rightsStatementPresent": true,
      "duplicateChecked": true,
      "authorCategoryPresent": true,
      "linkChecked": true
    },
    "limitation": "リポジトリの既定値と本番の設定は別物でありうるため、本番で有効化されているかは公開コードからは確認できない"
  },
  "corrections": []
}
```

2026年12月23日10時34分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（7e15606）が入った。新規の LicensedGamblingContentFilter は、許可ギャンブル事業者55アカウント（主にオーストラリア、英国向け含む）をリスト化し、ギャンブルを避ける設定の閲覧者には、フォローしていない事業者の投稿・リポスト・引用を「おすすめ」から外す（フォロー済みは残る）。リポジトリ内の既定値は false だが、パラメータのコメントには AU・GBの閲覧者では feature-switch でオンとある。日本が対象かは読み取れない。あわせて利用者状態別の広告パラメータ3種に初めて数値列が入り（保持率は最後の2状態だけ86%）、直近検索クエリの利用上限は16件から32件へ倍増し10日の鮮度上限も入った。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
