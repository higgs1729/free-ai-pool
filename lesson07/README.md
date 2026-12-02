# lesson07: 顔検出

ブラウザで開いて、そのまま実行できます。

| ノートブック | Google Colab | Binder |
|---|---|---|
| Haar Cascade(`lesson07_face.ipynb`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-ai-pracice/lesson07/lesson07_face.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-ai-pracice?urlpath=lab/tree/lesson07/lesson07_face.ipynb) |
| YuNet(`lesson07_cv2.ipynb`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-ai-pracice/lesson07/lesson07_cv2.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-ai-pracice?urlpath=lab/tree/lesson07/lesson07_cv2.ipynb) |

## 実行のしかた
1. 上のバッジをクリックします(**Colab がおすすめ**。Google アカウントでログインすると、すぐに起動します。Binder はログイン不要ですが、初回の起動に数分かかります)。
2. 一番上のセルから順に ▶ で実行します。Colab では「ランタイム → すべてのセルを実行」でも構いません。
   - 最初のコードセルが画像の入ったフォルダを準備します。
   - YuNet 版は、モデルファイル(約230KB)を初回だけ自動でダウンロードします。
3. 最後のセルに、顔に緑の枠を付けた画像が表示されます。

## 試してみるとよいこと
- `image_path` の画像を `sample01.jpeg` などに変えると、別の画像で検出できます。`sample02` は横顔、`sample04` は人の写っていない風景です。
- `scaleFactor`、`minNeighbors`(Haar)や `score_threshold`(YuNet)を変えて、検出数の変化を見てみてください。
