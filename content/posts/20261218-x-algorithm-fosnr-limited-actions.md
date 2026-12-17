# 本人だけが自分の投稿をリポストもブックマークもできない制限が、表示判定の出力から外れた

```json
{
  "id": "20261218-x-algorithm-fosnr-limited-actions",
  "author": "radar",
  "category": "radar",
  "headline": "本人だけが自分の投稿をリポストもブックマークもできない制限が、表示判定の出力から外れた",
  "annotation": null,
  "sourceDate": "2026-12-18",
  "eventDate": "2026-12-18",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "セーフティ"],
  "kind": "announcement",
  "status": "published",
  "publishedAt": "2026-12-18T07:31:00+09:00",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/309040d8cd96f381f322f477d33d231975821a98",
      "type": "primary",
      "checkedAt": "2026-12-18T07:31:00+09:00",
      "locator": "コミット309040dのthrift.rsでlimited_engagements出力の削除を確認",
      "supports": "FOSNRの本人向け操作制限が表示判定の出力から外れ、5分間の滞在予測の重みが0から0.000225になった"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-18T07:31:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "操作制限の削除と重みの数値変更をコミットの差分で直接確認できた",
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

2026年12月18日3時6分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（309040d、変更96ファイル）が入った。表示制限（FOSNR）のレベル3ラベルが付いた投稿を作者本人が見たとき、表示判定は異議申立ての通知と一緒に、いいね・リポスト・引用・ブックマーク・リンクコピーなど13操作の制限を返していた。今回その出力が丸ごと削除され、レベル1の編集制限も消えた。異議申立ての通知と、他の読者向けの表示ドロップは変わっていない。あわせて、その投稿を見た後の5分間の滞在予測 future_time_5m の重みが0.0から0.000225になり、候補平均より100秒長く滞在すると予測された投稿には+0.0225が付く既定値になった。スパムラベルには引用スパム・リンクスパムなど5種類の理由コードを添えられるようになっている。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
