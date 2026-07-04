# FIRE 経済的独立 早期退職 計算ツール

4%ルール（Trinity Study）に基づいてFIRE達成時期・必要資産を計算し、複利成長グラフで可視化するシミュレーター。

## 主な機能
- 年間支出・現在資産・月積立額・想定利回り・現在年齢を入力してFIRE達成年齢・必要資産を算出
- LeanFIRE（倹約型）/ FIRE（標準）/ FatFIRE（豊かな退職）の3分岐点を現在達成率プログレスバー付きで表示
- 4%ルール・Trinity Study の解説テキスト内蔵
- インフレ調整トグルで実質利回りベースの計算に切替可能
- Canvasアニメーション複利グラフ（積立期=緑・退職後=赤・FIRE目標ライン付き）＋年次推移テーブル

## 技術スタック
- Vanilla JS / Canvas 2D API / Tailwind CSS CDN / localStorage
