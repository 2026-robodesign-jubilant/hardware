# hardware

ロボット設計製作論 2026 チーム Jubilant の、CRANE-X7 に取り付ける部品の設計データです。
アームの先端に RealSense D435 とライト（LED）を固定するための部品で、3D プリンタで作ります。

![固定パーツ A〜D](docs/parts_ABCD.png)

左から A・B・C・D（このリポジトリの STL から描いた図）。

## 何のための部品か

- 机の上の紙をカメラ（D435）で見て、ライトの明るさで眠気を表すので、どちらもアームの先端に付けます
- 同じアームではんこも持つので、**ハンド（指）を塞がない形**に設計し直しました
- カメラを別のものに替えることも考えて、固定具を 2 パターン用意しました

## 中身

すべて [`CRANE-7用接続パーツ/`](CRANE-7用接続パーツ) にあります。

| ファイル | 内容 | 大きさ [mm] |
|---|---|---|
| `CRANE-X7_D435_LightmountA` | いちばん大きい部品。ねじ穴のある板と、丸い開口のある受けが一体になっている | 75 × 98 × 25 |
| `CRANE-X7_D435_LightmountB` | 両端に筒（軸を通す穴）が付いた板 | 40 × 47 × 7 |
| `CRANE-X7_D435_LightmountC` | 箱形の部品 | 40 × 60 × 24 |
| `CRANE-X7_D435_LightmountD` | 穴が 1 つある小さな部品 | 30 × 10 × 9 |
| `Assembly_CRANE-X7etc.iam` | 組み立てた状態のアセンブリ（部品どうしの向きはここで見る） | ― |
| `1-4 inch adapter`、`1-4 inch adapter_2` | 1/4 インチねじ用のアダプタ | 39 × 11 × 5、39 × 63 × 5 |

ファイルの種類は次のとおりです（A〜D は、同じ名前で `.stl` と `.ipt` の両方があります）。

| 拡張子 | 何か | 使うとき |
|---|---|---|
| `.stl` | 形だけのデータ（単位は mm） | そのまま 3D プリンタのスライサーに読み込んで印刷する。GitHub の画面でファイルを開くと、立体で見られる |
| `.ipt`・`.iam` | Autodesk Inventor の部品とアセンブリ | 寸法や形を変える |
| `.sc` | アダプタの CAD の元データ | アダプタの形を変える |

## 使うときに知っておくこと

- チームが使っている CRANE-X7 の URDF（`use_d435:=true`）には、D435 は入っていますが、**ライトとこの固定パーツは入っていません**。
  MoveIt は、ライトや固定パーツが腕や机に当たるかどうかを見ません。
  チームで起きた問題と対応は、[robodesign2026_jubilant の評価の記録](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/blob/main/docs/integration/full_flow_evaluation.md)にあります
- 先端が重くなります。チームの実機では、カメラ・ライト・はんこを付けた状態で前腕を水平に近づけると、
  肘の関節が過負荷で脱力することがありました（2026-12-19）

## 関連するリポジトリ

| リポジトリ | 内容 |
|---|---|
| [micon_for_light](https://github.com/2026-robodesign-jubilant/micon_for_light) | ライトを光らせるマイコンのプログラム |
| [crane-x7-sleep-model](https://github.com/2026-robodesign-jubilant/crane-x7-sleep-model) | 眠気を計算し、ライトの明るさを決めて PC から送る |
| [robodesign2026_jubilant](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant) | チーム全体のそろえ方と動かし方（最初に読む） |

## ライセンス

[BSD 3-Clause](LICENSE)
