# PCA 鸢尾花降维实践

本仓库包含附件 `pca降维.ipynb` 中“实践 1：鸢尾花降维”的整理与扩展成果。

## 文件

- `01_鸢尾花PCA实践_详细注释.ipynb`：已执行、带输出和详细注释的实验 Notebook。
- `02_PCA工具函数学习笔记.ipynb`：`load_iris`、`np.mean`、`np.cov`、`np.linalg.eig`、`np.argsort`、`np.dot`、累计方差贡献率及 `sklearn PCA` 的学习笔记。
- `iris-pca-visualizer.html`：单文件、无外部依赖的交互式 PCA 可视化页面。

## 运行

```powershell
python -m pip install -r requirements.txt
jupyter notebook
```

也可以直接用浏览器打开 `iris-pca-visualizer.html`。

## 核心结论

鸢尾花数据包含 150 个样本和 4 个特征。按原源码只做中心化后，前两个主成分累计保留约 97.77% 的方差。原代码中的 `stand_data` 实际只执行了去均值；如果各特征量纲差异明显，应额外使用 `StandardScaler`。
