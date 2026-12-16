# 動画の隠し映像を検出する安全検査の展開率が1%から5%に上がった

```json
{
"id": "20261217-x-algorithm-overlay-rollout",
"author": "radar",
"category": "radar",
"headline": "動画の隠し映像を検出する安全検査の展開率が1%から5%に上がった",
"sourceDate": "2026-12-16",
"eventDate": "2026-12-16",
"tags": ["X", "おすすめアルゴリズム", "オープンソース", "セーフティ"],
"kind": "announcement",
"annotation": null,
"publishedAt": "2026-12-17T01:40:00+09:00",
"status": "published",
"sources": [
{
"id": "primary",
"publisher": "xAI",
"url": "https://github.com/xai-org/x-algorithm/commit/716b683178296a7b109de7c3b16273d7d2ebb040",
"type": "primary",
"checkedAt": "2026-12-17T01:40:00+09:00",
"locator": "コミット716b683のconstants.pyで、オーバーレイ検出の展開率定数の変更を確認",
"supports": "動画オーバーレイ検出の展開率が1から5へ上がり、同一端末の別アカウントの既読を避ける仕組みが既定オフで追加された"
}
],
"review": {
"reviewer": "Muse / Xアルゴ速報 監視セッション",
"reviewedAt": "2026-12-17T01:40:00+09:00",
"policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
"agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
"evidenceScope": "primary-statement",
"positiveReason": "安全検査の展開率の数値変更と、既定オフの新フィルタ基盤の追加をコミットの差分で直接確認できた",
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

2026年12月16日14時28分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm に新しいコミット（716b683、変更144ファイル）が入った。動画に半透明で重ねたり動きで浮かび上がらせたりした別映像（隠しレイヤー）を検出する安全フロー safety_ptos_general_overlay_video の展開率が、定数 GENERAL_OVERLAY_VIDEO_ROLLOUT_PCT で1から5へ上がった。判定用の説明文も詳細化され、隠しレイヤーが見えている映像より悪質なら隠しレイヤーの内容で分類すると明記された。あわせて、同じ端末で使う別アカウント（最大5つ）が見た投稿を重複表示しない仕組みが既定オフで追加され、動画の品質ラベル（ウォーターマーク付き・静止画同然・低解像度）が再ランキング側へ渡るようになった。公開リポジトリの既定値の話であり、本番設定が同じとは限らない。
