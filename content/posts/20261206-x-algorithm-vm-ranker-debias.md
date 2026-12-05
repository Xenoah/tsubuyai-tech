# 【Xアルゴ速報】おすすめの再ランキング側で、価値スコア計算と利用者ごとの偏り補正が既定で有効になった

```json
{
  "id": "20261206-x-algorithm-vm-ranker-debias",
  "author": "radar",
  "category": "radar",
  "headline": "【Xアルゴ速報】おすすめの再ランキング側で、価値スコア計算と利用者ごとの偏り補正が既定で有効になった",
  "sourceDate": "2026-12-06",
  "eventDate": "2026-12-06",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "ランキング"],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-06T08:08:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/e19d150d054046b0df526ebd21ac50d818167626",
      "type": "primary",
      "checkedAt": "2026-12-06T08:07:00+09:00",
      "locator": "コミットe19d150の vm-ranker/params.rs で、ComputeValueModelとUserDebiasEnabledの既定値と各重みを確認",
      "supports": "vm-rankerで価値モデルによるスコア計算と利用者ごとの偏り補正が既定で有効になり、いいねやシェアなどの重みの既定値が更新された"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-06T08:08:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "おすすめの再ランキングの既定値が公開コードで有効化され、重みも更新された前進を、コミットの差分で直接確認できた",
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

XAIが公開するXのおすすめアルゴリズムのリポジトリに、2026年12月6日3時50分（日本時間）のコミットで、再ランキング側の既定値の変更が入った。ただしこれはリポジトリ上の既定値の話で、本番の設定と別物でありうるため、本番のおすすめがこの重みで変わったとは言えない。おすすめの再ランキングを担うvm-rankerで、価値モデルによるスコア計算と、利用者ごとの偏り補正が既定で有効になった。これまで既定では無効だった2つが、公開コード上では有効な形に揃えられた。重みの既定値も更新され、いいねが0.5から0.708、シェアが2.0から2.118、滞在時間の連続値が0.004から0.0075へ上がり、興味なしのマイナスは47.52から55.72へ重くなった。動画は開かれただけでは加点されず、続き視聴と完走が結び付いて評価される形になった。未探索の投稿への加点はフォロー外にも広がる設定になった。同じコミットでは、同じフィードに通常投稿として現れる著者の広告を外すフィルタや、動画カルーセルの表示を抑える仕組み、招待された返信の判定を広げる執行側の変更も入った。
