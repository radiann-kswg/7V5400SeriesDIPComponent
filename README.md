<a href="https://github.com/radiann-kswg/LustrousTechnica_Instrument"><picture><source media="(prefers-color-scheme: dark)" srcset="branding/nameplate/LustrousTechnica-Instrument-nameplate-light.svg"><img src="branding/nameplate/LustrousTechnica-Instrument-nameplate.svg" alt="LustrousTechnica Instrument" width="300"></picture></a>

# 7V5400SeriesDIPComponent

[登録8型番の検証計画](docs/VALIDATION.md) · 試作範囲と端子は未決

ラストラステクニカ・インストゥルメント（LustrousTechnica Instrument）の5値論理IC基板シリーズ `7V54` の設計リポジトリです。7400/4000シリーズのようなロジックICとして使える5値ICを、DIP相当のPCB基板として制作し、設計データをKiCad形式で配布することを目指します。

## ひと目でわかる 7V54

| 問い | 答え |
|---|---|
| どんな部品か | 0・3・6・9・12 V の5段の電圧で、1桁の5値（−2〜+2）を表す論理ICです。6 V が「ゼロ」で、無信号ではなく有効な値です |
| 何ができるか | 04・00・02・900 をAL／ISの2方式で検討しています（登録8型番）。ロジック番号は正式割当の前です |
| 2つの方式 | AL は最後まで多値電圧のまま処理し、IS は内部で二値に符号化してから出力で5値に戻します |
| 今どこまで | 構想段階です。数値は目標値・見積もりで、[検証計画](docs/VALIDATION.md)（図4）は計画案です |
| 読む順番 | この README → [仕様概要](docs/SPEC.md) → [検証計画](docs/VALIDATION.md) |

## 仕様の要点

- 電源: 12V単電源
- 論理レベル: 0V / 3V / 6V / 9V / 12V
- 平衡表記: 基底電圧6Vを中心に -2 / -1 / 0 / +1 / +2 の平衡5進
- 判定しきい値: 1.5V / 4.5V / 7.5V / 10.5V
- 出力誤差目標: ±0.25V
- 最小ノイズマージン目標: 約1.25V
- 型番: `7V54AL04P` / `7V54IS04P` 形式。ロジック番号は数字のみとし、[番号台帳](docs/LOGIC_NUMBERS.md)で予約と保留を管理します。
  - `AL`: 純多値方式（ALpha）
  - `IS`: 実用方式（内部二値符号化）
  - `P`: DIP相当基板。DIP本数は型番から省略し、ピン数はデータシートで明示します。
- 基板: 列間隔7.62mm、幅上限20mm、長さはDIP28相当まで

![図1 論理レベルと判定しきい値（6 V＝論理ゼロ）](docs/images/levels.png)

![図2 型番の読み方とロジック番号（番号の状態と番号帯は番号台帳による）](docs/images/part_number.png)

詳細は [docs/SPEC.md](docs/SPEC.md) を参照してください。

## 論理の定義と検証

論理の定義は、サブモジュール `logic/`（[quint-logic](https://github.com/radiann-kswg/quint-logic)）を参照します。検証では、公称電圧の低い順に 0〜4 を当てます（平衡5進の記号に2を足した数）。インバータは `not_(x)`、NMINは `nand(a, b)`、NMAXは `nor(a, b)` と照合します。試作範囲とロジック番号の正式割当は未確定で、真理値表は未作成のため、照合は未実施です。取得は `git submodule update --init logic` です。

![図3 論理検証用サブモジュール logic/ と値・関数の対応](docs/images/logic_map.png)

## 基板の烙印文字

基板表面の型番には [PenchantManufacture](branding/PenchantManufacture/) の字形を使います。試作範囲は未確定です。[7V54の単色SVG](branding/silkscreen/7V54.svg) は系列名だけの字形見本です。

```sh
git submodule update --init -- branding/PenchantManufacture
```

KiCadの基板エディターでSVGをグラフィックとして `F.SilkS` に取り込み、原寸で字間、1番ピン表示、電源表示との間隔を確認します。烙印は、ラストラステクニカ・インストゥルメントの紋章（[`docs/brand/`](docs/brand/README.md)）と型番を組み合わせます（図5）。紋章の SVG も単色なので、同じ手順で `F.SilkS` に取り込めます。基板上の大きさと位置は基板ごとに決めます（基板にはまだ取り込んでいません）。README の冒頭と資料の表紙には、紋章と社名を並べた[銘板](branding/nameplate/README.md)を使います。

![図5 烙印（紋章と PenchantManufacture の字）](docs/images/brand.png)

## 系列の関係

本リポジトリは5値系の仕様と設計を管理します。他系列の仕様は [3値系](https://github.com/radiann-kswg/7V3400SeriesDIPComponent) と [4値系](https://github.com/radiann-kswg/7V4400SeriesDIPComponent) の各リポジトリを参照してください。既存の自作CPUとの共存は目的としません。

## 状態

構想段階です。最初の試作範囲と、AL方式の回路構成は未確定です。数値は目標値・見積もりであり、実測値はまだありません。

ロジック番号の割り当て時は、54系TTLをはじめとする既存DIP ICの型番・シリーズ番号との混同レビューを必ず行います。

## ライセンス

| 対象 | ライセンス |
|---|---|
| 設計データ（KiCad、ガーバー、BOM） | [MIT](LICENSE) |
| 文書（仕様、データシート） | [CC BY 4.0](LICENSE-DOCS.md) |
| 会話設定（[SOUL.md](SOUL.md)） | [CC BY-NC 4.0](ROLEPLAY-LICENSE.md) |
| PenchantManufactureの字形・組版したSVG | [CC BY 4.0・出典と変更内容](LICENSE-BRANDING.md) |
| ラストラステクニカ・インストゥルメントの紋章・ロゴ（[`docs/brand/`](docs/brand/README.md)）と銘板（[`branding/nameplate/`](branding/nameplate/README.md)） | [CC BY-NC 4.0](LICENSE-BRANDING.md) |
