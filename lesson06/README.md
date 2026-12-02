# lesson06: 多腕バンディットと Q学習

ブラウザで開いて、そのまま実行できます(Colab がおすすめ)。

| ノートブック | 内容 | Google Colab | Binder |
|---|---|---|---|
| `lesson06_gridworld.ipynb` | 多腕バンディット(ε-greedy)の穴埋め解答 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-patch-1/lesson06/lesson06_gridworld.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-patch-1?urlpath=lab/tree/lesson06/lesson06_gridworld.ipynb) |
| `lesson06_battery.ipynb` | バッテリー残量管理の Q学習の穴埋め解答 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-patch-1/lesson06/lesson06_battery.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-patch-1?urlpath=lab/tree/lesson06/lesson06_battery.ipynb) |
| `lesson06_experiments.ipynb` | 追加課題・発展課題の実験と考察 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/higgs1729/free-ai-pool/blob/higgs1729-patch-1/lesson06/lesson06_experiments.ipynb) | [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/higgs1729/free-ai-pool/higgs1729-patch-1?urlpath=lab/tree/lesson06/lesson06_experiments.ipynb) |

## 実行のしかた
1. バッジをクリックします。
2. 「ランタイム → すべてのセルを実行」を選びます(`lesson06_experiments.ipynb` は全体で1分ほどかかります)。
3. GitHub 上でノートブックを開くと、実行済みの結果をそのまま見られます。

## `lesson06_experiments.ipynb` の構成
| 部 | 内容 |
|---|---|
| A. 多腕バンディット | A-1 `epsilon` を変える / A-2 `true_means`・`true_stds` を変える / A-3 アームを 3→6〜10 台に増やす |
| B. バッテリー Q学習 | B-1 割引率・探索減衰を変える / B-2 報酬・罰を変える / B-3 4つ目の行動「フル充電」を追加 |
| C. 発展課題 | 毎ステップのエネルギー自然減少を追加 |

各部の最後に、結果のまとめ(考察)があります。
