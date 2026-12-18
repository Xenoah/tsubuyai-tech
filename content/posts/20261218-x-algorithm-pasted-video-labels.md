# 他人の動画を貼った投稿が、元投稿の動画品質ラベルを引き継ぐようになった

```json
{
  "id": "20261218-x-algorithm-pasted-video-labels",
  "author": "radar",
  "category": "radar",
  "headline": "他人の動画を貼った投稿が、元投稿の動画品質ラベルを引き継ぐようになった",
  "annotation": null,
  "sourceDate": "2026-12-18",
  "eventDate": "2026-12-18",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "セーフティ"],
  "kind": "announcement",
  "status": "published",
  "publishedAt": "2026-12-18T19:37:00+09:00",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/706805eb64838b32149655d53aad106794f71122",
      "type": "primary",
      "checkedAt": "2026-12-18T19:37:00+09:00",
      "locator": "コミット706805eのvm_ranker.rsで貼り付け動画の品質ラベル伝播を確認",
      "supports": "貼り付け動画の投稿が元投稿の動画品質ラベル3種を引き継ぎ、PostUnexploredWeightが0.015から0.02になった"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-18T19:37:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "ラベル伝播の実装と重み・展開率の数値変更をコミットの差分で直接確認できた",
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

2026年12月18日14時33分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（706805e）が入った。別の投稿の動画を貼り付けて作った投稿について、これまでは候補自身のIDでしか安全ラベルを引いていなかったが、元投稿ID（media_source_status_ids）が付く場合は、第三者ウォーターマーク・静止ほぼ静止・非高解像度の動画品質ラベル3種を元投稿からORで合成して候補に付け、再ランキング側へ送るようになった。引用先のメディアは対象外で、「返信を促す」等の不適格ラベルも移らない。ただし公開ランカーにこの3フラグを読む箇所はなく、順位への効果は読み取れない。数値で動いた重みは PostUnexploredWeight の0.015から0.02で、隠しレイヤー動画検査の展開率は5%から1%へ戻った（外れた投稿は従来検査に戻る）。リプライ順位付けの新モデル cross_set_ple も入ったが既定オフだ。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
