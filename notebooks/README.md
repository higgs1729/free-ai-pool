# notebooks

`.ipynb` をブラウザで手軽に実行するためのフォルダです。インストールは不要で、バッジをクリックすると起動します。

| 方法 | 起動 | 特徴 |
|---|---|---|
| **Google Colab**(おすすめ) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/notebook-env/notebooks/example.ipynb) | 起動が速く、GPU が使える。PyTorch・TensorFlow など主要ライブラリは導入済み。Google アカウントが必要 |
| **Binder** | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/notebook-env?urlpath=lab/tree/notebooks) | ログイン不要。初回の起動に数分かかる。`binder/requirements.txt` のライブラリが入った JupyterLab が開く |

> どちらも、このリポジトリが **Public** で、ファイルが `notebook-env` ブランチに push 済みであることが前提です。
> 編集内容は自動では GitHub に保存されません(Colab では「ファイル → GitHub にコピーを保存」で保存できます)。

## ファイル

```
notebooks/
  example.ipynb      動作確認用のサンプル(集計・グラフ・回帰)
  template.ipynb     新しいノートブックのひな形
binder/
  requirements.txt   Binder で最初から入るライブラリ
  runtime.txt        Binder の Python バージョン
```

## ライブラリを追加する

- **そのノートブックだけで使う場合**:先頭のセルに書いて実行します。
  ```python
  %pip install -q lightgbm japanize-matplotlib
  ```
- **毎回使う場合**:`binder/requirements.txt` に1行追記します(Binder の起動時に自動で入ります。Colab では上の `%pip` を使います)。

## ノートブックを追加する

1. `template.ipynb` をコピーして名前を変えます。
2. 1つ目のセルにある Colab バッジの URL の末尾を、新しいファイル名に変えます。
3. コミットして `notebook-env` ブランチに push します。

> `main` にマージした後は、URL 中の `notebook-env` を `main` に置き換えてください。
