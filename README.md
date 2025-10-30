该代码已在 Python 3.7.4 环境下经过测试运行，需安装以下软件包及其依赖项：

numpy==1.16.5
sklearn==0.21.3
statsmodels==0.10.1
pandas==0.25.1
tensorflow==2.1.0
keras==2.3.1
xgboost==1.5.0
本仓库中使用的股票数据是从TuShare下载的。TuShare上的股票数据是公开可用的。
使用方法
首先，运行ARIMA.py文件，通过自回归综合移动平均模型（ARIMA）进行预处理步骤。然后，运行神经网络或 XGBoost 模型。
运行LSTM.py可执行单层长短期记忆网络（LSTM）、多层长短期记忆网络（LSTM）以及双向长短期记忆网络（LSTM）模型。
运行XGBoost.py可执行极限梯度提升树（XGBoost）模型。
运行Main.py可执行我们提出的基于注意力机制的卷积神经网络 - 长短期记忆网络（CNN-LSTM）与极限梯度提升树（XGBoost）混合模型。