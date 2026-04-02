---
name: lighthouse
description: |
  Webパフォーマンス計測スキル。Lighthouse CLI + jq でCore Web Vitalsやパフォーマンススコアを
  コンテキストを圧迫せずに取得する。
  以下の場面で必ず使うこと：
  - サイトのパフォーマンス・スコアを計測したい
  - LCP / FCP / TBT / CLS などのCore Web Vitalsを取得したい
  - 改善前後のbefore/after比較をしたい
  - アクセシビリティ・SEOスコアも一緒に見たい
  Lighthouseの生JSONをそのまま読んではいけない（巨大すぎてコンテキストを破壊する）。
  必ずこのスキルのjqパターンを使うこと。
---

# Lighthouse パフォーマンス計測スキル

## 鉄則
Lighthouse の JSON 出力は **必ずファイルに保存 → `jq` で必要な値だけ抽出**。
生JSONをそのままコンテキストに読み込むことは絶対にしない（約160auditが含まれ巨大）。

---

## セットアップ（環境ごとに1回）

```bash
npm install -g lighthouse
which jq || apt-get install -y jq
lighthouse --version && jq --version
```

Chromeが必要。見つからない場合は後述のトラブルシュートを参照。

---

## 基本：Core Web Vitals を取得する

```bash
lighthouse https://example.com \
  --output=json \
  --output-path=/tmp/lh.json \
  --only-categories=performance \
  --chrome-flags="--headless --no-sandbox" \
  --quiet && \
jq '{
  score:       (.categories.performance.score * 100 | round),
  fcp:         .audits["first-contentful-paint"].displayValue,
  lcp:         .audits["largest-contentful-paint"].displayValue,
  tbt:         .audits["total-blocking-time"].displayValue,
  cls:         .audits["cumulative-layout-shift"].displayValue,
  speed_index: .audits["speed-index"].displayValue,
  tti:         .audits.interactive.displayValue
}' /tmp/lh.json
```

返ってくるのはこれだけ（コンテキスト安全）:
```json
{
  "score": 92,
  "fcp": "0.5 s",
  "lcp": "0.8 s",
  "tbt": "0 ms",
  "cls": "0",
  "speed_index": "0.5 s",
  "tti": "0.8 s"
}
```

---

## デスクトップで計測

```bash
lighthouse https://example.com \
  --output=json \
  --output-path=/tmp/lh.json \
  --preset=desktop \
  --only-categories=performance \
  --chrome-flags="--headless --no-sandbox" \
  --quiet && \
jq '{score: (.categories.performance.score * 100 | round), fcp: .audits["first-contentful-paint"].displayValue, lcp: .audits["largest-contentful-paint"].displayValue, tbt: .audits["total-blocking-time"].displayValue, cls: .audits["cumulative-layout-shift"].displayValue}' /tmp/lh.json
```

---

## 複数カテゴリをまとめて取得

```bash
lighthouse https://example.com \
  --output=json \
  --output-path=/tmp/lh.json \
  --only-categories=performance,accessibility,seo \
  --chrome-flags="--headless --no-sandbox" \
  --quiet && \
jq '{
  performance:   (.categories.performance.score   * 100 | round),
  accessibility: (.categories.accessibility.score * 100 | round),
  seo:           (.categories.seo.score           * 100 | round)
}' /tmp/lh.json
```

---

## Before/After 比較

```bash
# Before を計測
lighthouse https://example.com \
  --output=json --output-path=/tmp/lh_before.json \
  --only-categories=performance \
  --chrome-flags="--headless --no-sandbox" --quiet

# （変更を加える）

# After を計測
lighthouse https://example.com \
  --output=json --output-path=/tmp/lh_after.json \
  --only-categories=performance \
  --chrome-flags="--headless --no-sandbox" --quiet

# 比較
jq -n \
  --slurpfile before /tmp/lh_before.json \
  --slurpfile after  /tmp/lh_after.json \
  '{
    score: {
      before: ($before[0].categories.performance.score * 100 | round),
      after:  ($after[0].categories.performance.score  * 100 | round),
      delta:  (($after[0].categories.performance.score - $before[0].categories.performance.score) * 100 | round)
    },
    lcp: {
      before: $before[0].audits["largest-contentful-paint"].displayValue,
      after:  $after[0].audits["largest-contentful-paint"].displayValue
    },
    tbt: {
      before: $before[0].audits["total-blocking-time"].displayValue,
      after:  $after[0].audits["total-blocking-time"].displayValue
    },
    cls: {
      before: $before[0].audits["cumulative-layout-shift"].displayValue,
      after:  $after[0].audits["cumulative-layout-shift"].displayValue
    }
  }'
```

---

## 失敗しているauditを調べる（必要なときだけ）

スコアが低い原因を調べたいときのみ実行。それ以外では使わない。

```bash
jq '[.audits | to_entries[]
  | select(.value.score != null and .value.score < 0.9)
  | {id: .key, score: (.value.score * 100 | round), title: .value.title, value: .value.displayValue}]
  | sort_by(.score)' /tmp/lh.json
```

---

## トラブルシュート

**Chrome が見つからない**
```bash
# Chromium のパスを確認して明示指定
CHROME_PATH=$(which chromium-browser || which chromium || which google-chrome) \
  lighthouse https://example.com ...
```

**SPA でタイムアウトする**
```bash
--max-wait-for-load=45000
```

**認証が必要なページ**
Lighthouseは認証状態を引き継げない。
Playwrightでログイン後、`--port` オプションで既存のChromeセッションに接続する:
```bash
# Chrome を remote debugging 付きで起動（Playwright skill 側で行う）
# その後
lighthouse https://example.com/dashboard \
  --port=9222 \
  --output=json --output-path=/tmp/lh.json \
  --only-categories=performance --quiet && \
jq '{score: (.categories.performance.score * 100 | round), lcp: .audits["largest-contentful-paint"].displayValue}' /tmp/lh.json
```
