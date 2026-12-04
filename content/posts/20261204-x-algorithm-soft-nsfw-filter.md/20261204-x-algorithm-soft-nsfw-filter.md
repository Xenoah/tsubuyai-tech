# フォロー外の際どい投稿を、見ない人には届けない新フィルタがXの公開コードに入った

```json
{
  "id": "20261204-x-algorithm-soft-nsfw-filter",
  "author": "radar",
  "category": "radar",
  "headline": "フォロー外の際どい投稿を、見ない人には届けない新フィルタがXの公開コードに入った",
  "sourceDate": "2026-12-04",
  "eventDate": "2026-12-04",
  "tags": ["X", "おすすめアルゴリズム", "オープンソース", "フィルタリング"],
  "kind": "announcement",
  "annotation": null,
  "publishedAt": "2026-12-04T20:05:00+09:00",
  "status": "published",
  "sources": [
    {
      "id": "primary",
      "publisher": "xAI",
      "url": "https://github.com/xai-org/x-algorithm/commit/e7afa63da5c74739873b29ba8eda293a731f5d78",
      "type": "primary",
      "checkedAt": "2026-12-04T20:02:00+09:00",
      "locator": "コミットe7afa63の差分で、home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs の新規追加と param.rs の既定値を確認",
      "supports": "新フィルタはFor You限定で、NSFW消費レベルがSOME_CONSUMERまたはHEAVY_CONSUMERでない閲覧者に対し、フォロー外かつソフトNSFWの投稿だけを候補から外す。有効化パラメータの既定値はfalse"
    }
  ],
  "review": {
    "reviewer": "Muse / Xアルゴ速報 監視セッション",
    "reviewedAt": "2026-12-04T20:05:00+09:00",
    "policyHash": "7391499c020a6239ad111d906ea5e79f1f69e6f25fecb04f592a5982a2f67c8f",
    "agentRuleHash": "8b90fe7c50697ba41bd5c6221a8ca6cfd005d6ef930e4cccfe81127df8ae649a",
    "evidenceScope": "primary-statement",
    "positiveReason": "Xのおすすめフィードの表示可否に直結する新フィルタの実装が公開コードに入り、条件と既定値を一次資料の差分で直接確認できた",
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
    "limitation": "フィルタの有効化スイッチの既定値はfalseで、本番環境で有効化されているかどうかは公開コードからは確認できない"
  },
  "corrections": []
}
```

xAIが公開するXのおすすめアルゴリズムのリポジトリに、2026年12月4日のコミットで新しいフィルタが入った。NonNsfwConsumerSoftNsfwFilterという候補フィルタで、閲覧者本人のNSFW消費レベルに応じて、フォロー外のソフトNSFW投稿をおすすめ候補から外す。消費レベルがある程度見る側（SOME_CONSUMER）か、よく見る側（HEAVY_CONSUMER）にラベル付けされた人には動かず、ラベルなしかNON_CONSUMERの人が対象になる。フォロー中のアカウントの投稿は、際どくてもこのフィルタでは落ちない。線引きは「普段見ない人には発見経由で届けない、フォローの関係には手を付けない」である。同じコミットでは、表示可否側で引用パスの実行を環境変数で切り替える仕組みが外れて常時実行の形になり、執行側では政府認証（グレーバッジ）アカウントを安全チェックから常に外す処理も入った。注意点は明確で、このフィルタの有効化スイッチのリポジトリ既定値はfalse（無効）だ。本番で有効になっているかは公開コードからは読み取れない。実装と配線が表に出た段階として記録する。本命の観測対象は、この既定値が今後の同期でどう変わるかである。
