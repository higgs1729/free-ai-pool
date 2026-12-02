# lesson07: 顔検出

ブラウザで開いて、そのまま実行できます。

| ノートブック | Google Colab | Binder |
|---|---|---|
| Haar Cascade(`lesson07_face.ipynb`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-ai-pracice/lesson07/lesson07_face.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-ai-pracice?urlpath=lab/tree/lesson07/lesson07_face.ipynb) |
| YuNet(`lesson07_cv2.ipynb`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-ai-pracice/lesson07/lesson07_cv2.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-ai-pracice?urlpath=lab/tree/lesson07/lesson07_cv2.ipynb) |
| 追加課題・発展課題(`lesson07_experiments.ipynb`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-ai-pracice/lesson07/lesson07_experiments.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-ai-pracice?urlpath=lab/tree/lesson07/lesson07_experiments.ipynb) |

## 実行のしかた
1. 上のバッジをクリックします(**Colab がおすすめ**。Google アカウントでログインすると、すぐに起動します。Binder はログイン不要ですが、初回の起動に数分かかります)。
2. 一番上のセルから順に ▶ で実行します。Colab では「ランタイム → すべてのセルを実行」でも構いません。
   - 最初のコードセルが画像の入ったフォルダを準備します。
   - YuNet 版は、モデルファイル(約230KB)を初回だけ自動でダウンロードします。
3. 顔に緑の枠を付けた画像が表示されます。
   - 途中のセルには、`image_path` で指定した1枚の結果が出ます。
   - **最後のセル**には、`images` フォルダの全画像の結果が 2×2 の一覧で出ます(画像を追加すると一覧にも自動で加わります)。

## 試してみるとよいこと
- `image_path` の画像を `sample01.jpeg` などに変えると、別の画像で検出できます。`sample02` は横顔、`sample04` は人の写っていない風景です。
- `scaleFactor`、`minNeighbors`(Haar)や `score_threshold`(YuNet)を変えて、検出数の変化を見てみてください。

## 全画像の結果(この環境で実行した時点)
| 画像 | 内容 | Haar Cascade | YuNet |
|---|---|---|---|
| sample01 | 正面の男性1人 | 1 | 1 |
| sample02 | 横顔の女性1人 | **0(見逃し)** | 1 |
| sample03 | 4人の集合写真 | 4 | 4 |
| sample04 | 風景(人の顔なし) | 0 | 0 |

Haar Cascade(`haarcascade_frontalface_default.xml`)は正面の顔用に学習したモデルなので、横顔は検出できません。YuNet は横顔も検出でき、処理も速い傾向があります。

## 追加課題・発展課題(`lesson07_experiments.ipynb`)
1. **パラメータ実験**: `scaleFactor` / `minNeighbors` / `minSize`(Haar)、`score_threshold` / `nms_threshold` / `top_k`(YuNet)を変え、それぞれが何を表すかをまとめた。
2. **条件の違う画像**: 大人数・暗い室内・眼鏡・隠れた顔・スポーツ・犬など8枚をダウンロードして比較した(`images_extra/` に自動で保存。リポジトリには含めていない)。さらに同じ画像の回転・明るさ・ぼかし・大きさを1つずつ変えて、どの条件に弱いかを調べた。
3. **発展課題**: YuNet の5点ランドマーク(両目・鼻・口の両端)を描画し、顔の向き・首のかしげ方・顔の位置合わせを試した。

各セクションの最後に、結果のまとめ(考察)があります。
