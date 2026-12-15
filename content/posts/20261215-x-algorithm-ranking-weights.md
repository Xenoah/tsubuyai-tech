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

2026年12月15日11時14分（日本時間）、xAIの公開リポジトリ xai-org/x-algorithm にコミット 613091d が入った。パラメータ既定値の同期（2026年12月14日16時00分36秒UTC）で、重み3つと上限1つが変わった。重みとは、モデルが予測した「その行動が起きる確率」に掛ける係数のこと。

前回の速報（第6報）: https://note.com/xenoah_memo/n/n39993354808f

## 何が変わったか

凡例: 🟩 プラス方向の強化 / 🟥 マイナス方向の強化 / 🟦 新規に有効化 / 🟨 新規追加 / ⬜ 既定オフ（未稼働）

- 🟩 QuoteWeight: 5.0 → 7.0（↑ 引用の予測への重みが+40%）
- 🟦 PostVideoWeight: 0.0 → 25.0（↑ 「その投稿を見た人が動画を投稿する確率」への重みがゼロから有効化。公開リポジトリの既定値では、これまで最終スコアに寄与していなかった）
  - 🟥 NotInterestedWeight: -55.72 → -61.8（↓ 「興味なし」の減点が、マイナス幅で約10.9%増）
  - 🟩 MaxSeqLengthScoring: 1024 → 2048（↑ スコアリングで扱う系列長の上限が2倍）
  - 🟨 動画オーバーレイ検出 safety_ptos_general_overlay_video が追加。対象は「いいね64以上」かつ「投稿IDを100で割った余りが1未満」の動画、つまり、いいね64以上を満たす動画のうち約1%。いいね64未満の動画は対象外で、全動画の審査ではない
  - ⬜ 既定オフの追加が4件（EnablePostHeadsCard、EnableExactPostHeads、EnableAdsBrandSafetySfaScore、UserDebiasUseAltArtifact）。コードは入ったが既定値どおりなら未稼働で、数値化できる変更はない
 
  注意: ここで言えるのは公開リポジトリの既定値が変わったことまでで、本番設定が同じとは限らない。


    ## 誰にメリット

    - 引用で伸ばす運用をしている解説・ニュース系アカウント: 引用予測の重みが+40%になり、他条件が同じなら、引用の予測値が高い投稿ほどスコアへの寄与が増える
    - 見た人が動画を投稿したくなる投稿（反応動画や参加型の呼びかけなど）: 重み0→25で、これまで無かった加点が新たに付く
    - 「興味なし」を押す読者: 意思表示1回あたりの減点が重くなり、効きが強まる


      ## 誰にデメリット

      - 「興味なし」を付けられやすい投稿を書く人: 減点が約10.9%重くなった
      - 引用・動画と無縁のテキスト中心の投稿（日記や一次創作など）: 引用・動画がらみの投稿が相対的に有利になる可能性があり、追い風が付かない分、不利になり得る
      - テロップや重ね表示の多い動画を上げる人: いいね64以上の動画のうち約1%が、オーバーレイ検出の審査対象に入る


        ## 推移グラフ

        グラフは、本シリーズが公開リポジトリで記録してきた既定値の推移（2026年12月6日〜15日）。重みの変更を観測したのは今回が2回目。

        出典
        - リポジトリ: https://github.com/xai-org/x-algorithm

- 該当コミット: https://github.com/xai-org/x-algorithm/commit/613091db2800fe843e3a3957eb3edf44e71215aa
- 重みの変更: home-mixer/params/param.rs、vm-ranker/params.rs（同期 2026-12-14T16:00:36Z）
- 動画オーバーレイ検出: grox/flows/ptos/plan_safety_ptos_general_overlay_video.py、grox/flows/ptos/constants.py
