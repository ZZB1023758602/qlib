[![Python Versions](https://img.shields.io/pypi/pyversions/pyqlib.svg?logo=python&logoColor=white)](https://pypi.org/project/pyqlib/#files)
[![Platform](https://img.shields.io/badge/platform-linux%20%7C%20windows%20%7C%20macos-lightgrey)](https://pypi.org/project/pyqlib/#files)
[![PypI Versions](https://img.shields.io/pypi/v/pyqlib)](https://pypi.org/project/pyqlib/#history)
[![Upload Python Package](https://github.com/microsoft/qlib/workflows/Upload%20Python%20Package/badge.svg)](https://pypi.org/project/pyqlib/)
[![Github Actions Test Status](https://github.com/microsoft/qlib/workflows/Test/badge.svg?branch=main)](https://github.com/microsoft/qlib/actions)
[![Documentation Status](https://readthedocs.org/projects/qlib/badge/?version=latest)](https://qlib.readthedocs.io/en/latest/?badge=latest)
[![License](https://img.shields.io/pypi/l/pyqlib)](LICENSE)
[![Join the chat at https://gitter.im/Microsoft/qlib](https://badges.gitter.im/Microsoft/qlib.svg)](https://gitter.im/Microsoft/qlib?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

> 本文档为官方 [README.md](README.md) 的中文翻译版。若与原文有出入，请以官方英文版为准。

## 未发布的破坏性变更：artifact 加载

新的源码构建引入了一项**向后不兼容的安全默认设置**：对 recorder（记录器）的加载进行了限制。如果你需要重新加载已保存的模型/数据集、恢复在线或延迟训练，或使用 DDG-DA，请先确认 artifact 的写入方与存储权限，再通过 `trusted=True`（命令行：`--trusted=True`）显式开启。全新的内存训练以及受支持的数据只读访问无需开启该选项。HIST 映射和高频缓存路径也有相应的迁移要求。

升级前请阅读 [artifact 加载迁移指南](https://qlib.readthedocs.io/en/latest/start/artifact_migration.html)。该变更在首个包含它的标签版本发布之前**保持未发布状态**；合并进 `main` 会影响源码安装的用户，但不会影响 PyPI 版本。届时该版本的升级说明应链接到同一份指南。

> **升级配置驱动工作流的读者**：请参阅 [配置迁移指南](docs/start/config_migration.rst)，了解未发布的源码变更：每个组件需要 `trusted: true` 才能导入本地 `.py`、表达式受限、需要显式声明扩展映射。包导入仍然可用。请将该指南与你的 checkout 对照；PR 分支、`main` 与已打标签/PyPI 版本可能不同。

## :newspaper: **最新动态** &nbsp; :sparkling_heart:

近期发布的功能

### 介绍 <a href="https://github.com/microsoft/RD-Agent"><img src="docs/_static/img/rdagent_logo.png" alt="RD_Agent" style="height: 2em"></a>：面向工业数据驱动研发的 LLM 自主进化智能体

我们很高兴宣布 **RD-Agent** 的发布 📢，这是一个支持量化投资研发中自动化因子挖掘与模型优化的工具。

RD-Agent 现已在 [GitHub](https://github.com/microsoft/RD-Agent) 上开源，欢迎 star 🌟！

了解更多信息，请访问 [RD-Agent 仓库](https://github.com/microsoft/RD-Agent)。我们准备了一些公开演示视频：

| 场景 | 演示视频（英文） | 演示视频（中文） |
| -- | -- | -- |
| 量化因子挖掘 | [YouTube](https://www.youtube.com/watch?v=X4DK2QZKaKY&t=6s) | [YouTube](https://www.youtube.com/watch?v=X4DK2QZKaKY&t=6s) |
| 基于研报的量化因子挖掘 | [YouTube](https://www.youtube.com/watch?v=ECLTX2ZSx-c) | [YouTube](https://www.youtube.com/watch?v=ECLTX2ZSx-c) |
| 量化模型优化 | [YouTube](https://www.youtube.com/watch?v=dm0WL49Bc0&t=104s) | [YouTube](https://www.youtube.com/watch?v=dm0WL49Bc0&t=104s) |

- 📃**论文**：[R&D-Agent-Quant: A Multi-Agent Framework for Data-Centric Factors and Model Joint Optimization](https://arxiv.org/abs/2505.15155)
- 👾**代码**：https://github.com/microsoft/RD-Agent/
```BibTeX
@misc{li2025rdagentquant,
    title={R\&D-Agent-Quant: A Multi-Agent Framework for Data-Centric Factors and Model Joint Optimization},
    author={Yuante Li and Xu Yang and Xiao Yang and Minrui Xu and Xisen Wang and Weiqing Liu and Jiang Bian},
    year={2025},
    eprint={2505.15155},
    archivePrefix={arXiv},
    primaryClass={cs.AI}
}
```
![image](https://github.com/user-attachments/assets/3198bc10-47ba-4ee0-8a8e-46d5ce44f45d)

***

| 功能 | 状态 |
| -- | -- |
| [R&D-Agent-Quant](https://arxiv.org/abs/2505.15155) 已发表 | 将 R&D-Agent 应用于 Qlib 量化交易 |
| BPQP 端到端学习 | 📈即将推出！（[审阅中](https://github.com/microsoft/qlib/pull/1863)） |
| 🔥LLM 驱动的自动量化工厂🔥 | 🚀 已于 8 月 8 日在 [♾️RD-Agent](https://github.com/microsoft/RD-Agent) 发布 |
| KRNN 与 Sandwich 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/1414/)，2023 年 5 月 26 日 |
| Qlib v0.9.0 发布 | :octocat: [已发布](https://github.com/microsoft/qlib/releases/tag/v0.9.0)，2022 年 12 月 9 日 |
| 强化学习框架 | :hammer: :chart_with_upwards_trend: 2022 年 11 月 10 日发布。[#1332](https://github.com/microsoft/qlib/pull/1332)、[#1322](https://github.com/microsoft/qlib/pull/1322)、[#1316](https://github.com/microsoft/qlib/pull/1316)、[#1299](https://github.com/microsoft/qlib/pull/1299)、[#1263](https://github.com/microsoft/qlib/pull/1263)、[#1244](https://github.com/microsoft/qlib/pull/1244)、[#1169](https://github.com/microsoft/qlib/pull/1169)、[#1125](https://github.com/microsoft/qlib/pull/1125)、[#1076](https://github.com/microsoft/qlib/pull/1076) |
| HIST 与 IGMTF 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/1040)，2022 年 4 月 10 日 |
| Qlib notebook 教程 | 📖 [已发布](https://github.com/microsoft/qlib/pull/1037)，2022 年 4 月 7 日 |
| Ibovespa 指数数据 | :rice: [已发布](https://github.com/microsoft/qlib/pull/990)，2022 年 4 月 6 日 |
| Point-in-Time 数据库 | :hammer: [已发布](https://github.com/microsoft/qlib/pull/343)，2022 年 3 月 10 日 |
| Arctic 存储后端与订单簿数据示例 | :hammer: [已发布](https://github.com/microsoft/qlib/pull/744)，2022 年 1 月 17 日 |
| 基于元学习的框架与 DDG-DA | :chart_with_upwards_trend: :hammer: [已发布](https://github.com/microsoft/qlib/pull/743)，2022 年 1 月 10 日 |
| 基于规划的组合优化 | :hammer: [已发布](https://github.com/microsoft/qlib/pull/754)，2021 年 12 月 28 日 |
| Qlib v0.8.0 发布 | :octocat: [已发布](https://github.com/microsoft/qlib/releases/tag/v0.8.0)，2021 年 12 月 8 日 |
| ADD 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/704)，2021 年 11 月 22 日 |
| ADARNN 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/689)，2021 年 11 月 22 日 |
| TCN 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/668)，2021 年 11 月 4 日 |
| 嵌套决策框架 | :hammer: [已发布](https://github.com/microsoft/qlib/pull/438)，2021 年 10 月 1 日。示例：[Example](https://github.com/microsoft/qlib/blob/main/examples/nested_decision_execution/workflow.py)，文档：[Doc](https://qlib.readthedocs.io/en/latest/component/highfreq.html) |
| Temporal Routing Adaptor (TRA) | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/531)，2021 年 7 月 30 日 |
| Transformer 与 Localformer | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/508)，2021 年 7 月 22 日 |
| Qlib v0.7.0 发布 | :octocat: [已发布](https://github.com/microsoft/qlib/releases/tag/v0.7.0)，2021 年 7 月 12 日 |
| TCTS 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/491)，2021 年 7 月 1 日 |
| 在线服务与自动模型滚动 | :hammer: [已发布](https://github.com/microsoft/qlib/pull/290)，2021 年 5 月 17 日 |
| DoubleEnsemble 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/286)，2021 年 3 月 2 日 |
| 高频数据处理示例 | :hammer: [已发布](https://github.com/microsoft/qlib/pull/257)，2021 年 2 月 5 日 |
| 高频交易示例 | :chart_with_upwards_trend: [部分代码已发布](https://github.com/microsoft/qlib/pull/227)，2021 年 1 月 28 日 |
| 高频数据（1 分钟） | :rice: [已发布](https://github.com/microsoft/qlib/pull/221)，2021 年 1 月 27 日 |
| Tabnet 模型 | :chart_with_upwards_trend: [已发布](https://github.com/microsoft/qlib/pull/205)，2021 年 1 月 22 日 |

2021 年之前发布的功能不再列出。

<p align="center">
  <img src="docs/_static/img/logo/1.png" />
</p>

Qlib 是一个开源、面向 AI 的量化投资平台，旨在利用 AI 技术在量化投资中释放潜力、赋能研究、创造价值，覆盖从探索想法到落地生产的全过程。Qlib 支持多种机器学习建模范式，包括监督学习、市场动态建模和强化学习。

越来越多的 SOTA 量化研究成果/论文在 Qlib 中发布，共同应对量化投资中的关键挑战。例如：1）使用监督学习从丰富异构的金融数据中挖掘市场复杂的非线性模式；2）使用自适应概念漂移技术建模金融市场的动态特性；3）使用强化学习建模连续投资决策，辅助投资者优化交易策略。

它包含数据处理、模型训练、回测的完整机器学习流水线，覆盖量化投资的全链条：Alpha 寻找、风险建模、组合优化和订单执行。更多细节请参阅论文 ["Qlib: An AI-oriented Quantitative Investment Platform"](https://arxiv.org/abs/2009.11189)。

<table>
  <tbody>
    <tr>
      <th>框架、教程、数据与 DevOps</th>
      <th>量化研究的主要挑战与解决方案</th>
    </tr>
    <tr>
      <td>
        <li><a href="#规划"><strong>规划</strong></a></li>
        <li><a href="#qlib-框架">Qlib 框架</a></li>
        <li><a href="#快速开始">快速开始</a></li>
          <ul dir="auto">
            <li type="circle"><a href="#安装">安装</a></li>
            <li type="circle"><a href="#数据准备">数据准备</a></li>
            <li type="circle"><a href="#自动化量化研究工作流">自动化量化研究工作流</a></li>
            <li type="circle"><a href="#通过代码构建自定义量化研究工作流">通过代码构建自定义量化研究工作流</a></li></ul>
        <li><a href="#量化数据集动物园"><strong>量化数据集动物园</strong></a></li>
        <li><a href="#学习框架">学习框架</a></li>
        <li><a href="#更多关于-qlib">更多关于 Qlib</a></li>
        <li><a href="#离线模式与在线模式">离线模式与在线模式</a>
        <ul>
          <li type="circle"><a href="#qlib-数据服务器性能">Qlib 数据服务器性能</a></li></ul>
        <li><a href="#相关报告">相关报告</a></li>
        <li><a href="#联系我们">联系我们</a></li>
        <li><a href="#贡献">贡献</a></li>
      </td>
      <td valign="baseline">
        <li><a href="#量化研究中的主要挑战与解决方案">量化研究的主要挑战与解决方案</a>
          <ul>
          <li type="circle"><a href="#预测寻找有价值的信号模式">预测：寻找有价值的信号/模式</a>
            <ul>
              <li type="disc"><a href="#量化模型论文动物园"><strong>量化模型（论文）动物园</strong></a>
                <ul>
                  <li type="circle"><a href="#运行单个模型">运行单个模型</a></li>
                  <li type="circle"><a href="#运行多个模型">运行多个模型</a></li>
                </ul>
              </li>
            </ul>
          </li>
          <li type="circle"><a href="#适应市场动态">适应市场动态</a></li>
          <li type="circle"><a href="#强化学习建模连续决策">强化学习：建模连续决策</a></li>
          </ul>
        </li>
      </td>
    </tr>
  </tbody>
</table>

# 规划

新功能正在开发中（按预计发布时间排序）。
你的反馈对我们非常重要。

<!-- | 功能 | 状态 | -->
<!-- | -- | -- | -->

# Qlib 框架

<div style="align: center">
<img src="docs/_static/img/framework-abstract.jpg" />
</div>

上图展示了 Qlib 的高层框架（深入了解 Qlib 设计细节时，可以查阅[详细框架](https://qlib.readthedocs.io/en/latest/introduction/introduction.html#framework)）。
各组件设计为松耦合模块，每个组件都可以单独使用。

Qlib 为量化研究提供了强大的基础设施。[数据](https://qlib.readthedocs.io/en/latest/component/data.html)始终是重要的一环。
强大的学习框架支持多种学习范式（例如[强化学习](https://qlib.readthedocs.io/en/latest/component/rl.html)、[监督学习](https://qlib.readthedocs.io/en/latest/component/workflow.html#model-section)）以及不同层次的模式（例如[市场动态建模](https://qlib.readthedocs.io/en/latest/component/meta.html)）。
通过对市场建模，[交易策略](https://qlib.readthedocs.io/en/latest/component/strategy.html)生成交易决策并执行。不同层次或粒度的多种交易策略和执行器可以[嵌套优化并一起运行](https://qlib.readthedocs.io/en/latest/component/highfreq.html)。
最后，系统会提供全面的[分析](https://qlib.readthedocs.io/en/latest/component/report.html)，模型也可以低成本地[在线服务](https://qlib.readthedocs.io/en/latest/component/online.html)。

# 快速开始

本快速开始指南试图说明：
1. 使用 _Qlib_ 构建完整的量化研究工作流并验证你的想法非常容易。
2. 即使使用*公开数据*和*简单模型*，机器学习技术在实际量化投资中**表现也非常出色**。

这里有一个快速 **[演示](https://terminalizer.com/view/3f24561a4470)**，展示如何安装 ``Qlib`` 并用 ``qrun`` 运行 LightGBM。**但**在此之前，请确保你已按照[数据准备](#数据准备)的说明准备好数据。

## 安装

下表展示了 `Qlib` 支持的 Python 版本：

| | pip 安装 | 源码安装 | 绘图 |
| ------------- |:---------------------:|:--------------------:|:------------------:|
| Python 3.8 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Python 3.9 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Python 3.10 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Python 3.11 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Python 3.12 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

**注意**：
1. 建议使用 **Conda** 管理 Python 环境。某些情况下，在 `conda` 环境之外使用 Python 可能导致头文件缺失，从而造成某些包安装失败。
2. 请注意，在 Python 3.6 中安装 cython 会在从源码安装 ``Qlib`` 时报错。如果机器上使用 Python 3.6，建议将 Python *升级*到 3.8 或更高版本，或使用 `conda` 的 Python 来从源码安装 ``Qlib``。

### 通过 pip 安装

用户可以按以下命令通过 pip 轻松安装 ``Qlib``：

```bash
  pip install pyqlib
```

**注意**：pip 安装的是最新稳定版 qlib。但 qlib 的 main 分支处于活跃开发中。如果你想测试 main 分支的最新脚本或功能，请使用下面的方法安装。

### 从源码安装

此外，用户也可以按以下步骤从源码安装最新的开发版 ``Qlib``：

* 从源码安装 ``Qlib`` 前，需要安装一些依赖：

  ```bash
  pip install numpy
  pip install --upgrade cython
  ```

* 克隆仓库并按如下方式安装 ``Qlib``：

    ```bash
    git clone https://github.com/microsoft/qlib.git && cd qlib
    pip install .  # 开发时推荐使用 `pip install -e .[dev]`，详见 docs/developer/code_standard_and_dev_guide.rst
    ```

**提示**：如果你的环境中安装 `Qlib` 或运行示例失败，对比一下你的步骤与 [CI 工作流](.github/workflows/test_qlib_from_source.yml) 可能有助于发现问题。

**Mac 用户提示**：如果你使用 M1 Mac，可能会遇到构建 LightGBM wheel 的问题，原因是缺少 OpenMP 依赖。解决办法是先运行 ``brew install libomp`` 安装 openmp，然后再执行 ``pip install .`` 即可成功构建。

## 数据准备

❗ 由于数据安全策略收紧，官方数据集暂时停用。你可以尝试使用社区贡献的[这个数据源](https://github.com/chenditc/investment_data/releases)。以下是下载最新数据的示例：

```bash
wget https://github.com/chenditc/investment_data/releases/latest/download/qlib_bin.tar.gz
mkdir -p ~/.qlib/qlib_data/cn_data
tar -zxvf qlib_bin.tar.gz -C ~/.qlib/qlib_data/cn_data --strip-components=1
rm -f qlib_bin.tar.gz
```

下面的官方数据集将在不久的将来恢复。

----

运行以下代码加载并准备数据：

### 通过模块获取

  ```bash
  # 获取日频数据
  python -m qlib.cli.data qlib_data --target_dir ~/.qlib/qlib_data/cn_data --region cn

  # 获取 1 分钟频数据
  python -m qlib.cli.data qlib_data --target_dir ~/.qlib/qlib_data/cn_data_1min --region cn --interval 1min

  ```

### 通过源码获取

  ```bash
  # 获取日频数据
  python scripts/get_data.py qlib_data --target_dir ~/.qlib/qlib_data/cn_data --region cn

  # 获取 1 分钟频数据
  python scripts/get_data.py qlib_data --target_dir ~/.qlib/qlib_data/cn_data_1min --region cn --interval 1min

  ```

该数据集由[爬虫脚本](scripts/data_collector/)收集的公开数据生成，这些脚本已在同一个仓库中发布。
用户可以用它生成相同的数据集。[数据集说明](https://github.com/microsoft/qlib/tree/main/scripts/data_collector#description-of-dataset)

*请**注意**，数据来自 [Yahoo Finance](https://finance.yahoo.com/lookup)，可能并不完美。
如果你拥有高质量数据集，建议准备自己的数据。更多信息请参阅[相关文档](https://qlib.readthedocs.io/en/latest/component/data.html#converting-csv-format-into-qlib-format)*。

### 每日频数据自动更新（来自 Yahoo Finance）

  > 如果你只想在历史数据上测试模型和策略，这一步是*可选的*。
  >
  > 建议先手动更新一次数据（`--trading_date 2021-05-25`），然后再设置为自动更新。
  >
  > **注意**：不能基于 Qlib 提供的离线数据增量更新（为减小数据体积，部分字段已被移除）。应使用 [yahoo collector](https://github.com/microsoft/qlib/tree/main/scripts/data_collector/yahoo#automatic-update-of-daily-frequency-datafrom-yahoo-finance) 从零下载 Yahoo 数据，然后再增量更新。
  >
  > 更多信息请参阅：[yahoo collector](https://github.com/microsoft/qlib/tree/main/scripts/data_collector/yahoo#automatic-update-of-daily-frequency-datafrom-yahoo-finance)

  * 每个交易日自动更新数据到 "qlib" 目录（Linux）
      * 使用 *crontab*：`crontab -e`
      * 设置定时任务：

        ```
        * * * * 1-5 python <脚本路径> update_data_to_bin --qlib_data_1d_dir <你的数据目录>
        ```
        * **脚本路径**：*scripts/data_collector/yahoo/collector.py*

  * 手动更新数据
      ```
      python scripts/data_collector/yahoo/collector.py update_data_to_bin --qlib_data_1d_dir <你的数据目录> --trading_date <开始日期> --end_date <结束日期>
      ```
      * *trading_date*：交易日开始日期
      * *end_date*：交易日结束日期（不包含）

### 检查数据健康度

  * 我们提供了一个检查数据健康度的脚本，可以运行以下命令检查数据是否正常：
    ```
    python scripts/check_data_health.py check_data --qlib_dir ~/.qlib/qlib_data/cn_data
    ```
  * 当然，你也可以添加一些参数来调整检查结果，例如：
    ```
    python scripts/check_data_health.py check_data --qlib_dir ~/.qlib/qlib_data/cn_data --missing_data_num 30055 --large_step_threshold_volume 94485 --large_step_threshold_price 20
    ```
  * 如果想了解更多关于 `check_data_health` 的信息，请参阅[文档](https://qlib.readthedocs.io/en/latest/component/data.html#checking-the-health-of-the-data)。

## Docker 镜像

1. 从 docker hub 仓库拉取镜像：
    ```bash
    docker pull pyqlib/qlib_image_stable:stable
    ```
2. 启动一个新的 Docker 容器：
    ```bash
    docker run -it --name <容器名称> -v <挂载的本地目录>:/app pyqlib/qlib_image_stable:stable
    ```
3. 此时你已进入 docker 环境，可以运行 qlib 脚本。示例：
    ```bash
    >>> python scripts/get_data.py qlib_data --name qlib_data_simple --target_dir ~/.qlib/qlib_data/cn_data --interval 1d --region cn
    >>> python qlib/cli/run.py examples/benchmarks/LightGBM/workflow_config_lightgbm_Alpha158.yaml
    ```
4. 退出容器：
    ```bash
    >>> exit
    ```
5. 重启容器：
    ```bash
    docker start -i -a <容器名称>
    ```
6. 停止容器：
    ```bash
    docker stop <容器名称>
    ```
7. 删除容器：
    ```bash
    docker rm <容器名称>
    ```
8. 如需更多信息，请参阅[文档](https://qlib.readthedocs.io/en/latest/developer/how_to_build_image.html)。

## 自动化量化研究工作流

Qlib 提供了一个名为 `qrun` 的工具，可自动运行整个工作流（包括构建数据集、训练模型、回测和评估）。你可以按以下步骤启动自动化量化研究工作流并获得图形化报告分析：

1. 量化研究工作流：使用 LightGBM 工作流配置（[workflow_config_lightgbm_Alpha158.yaml](examples/benchmarks/LightGBM/workflow_config_lightgbm_Alpha158.yaml)）运行 `qrun`：
    ```bash
      cd examples  # 避免在含有 `qlib` 目录的路径下运行程序
      qrun benchmarks/LightGBM/workflow_config_lightgbm_Alpha158.yaml
    ```
    如果希望在调试模式下使用 `qrun`，请使用以下命令：
    ```bash
    python -m pdb qlib/cli/run.py examples/benchmarks/LightGBM/workflow_config_lightgbm_Alpha158.yaml
    ```
    `qrun` 的结果如下，结果含义请参阅[文档](https://qlib.readthedocs.io/en/latest/component/strategy.html#result)。

    ```bash

    '以下是不计成本的超额收益分析结果'
                           risk
    mean               0.000708
    std                0.005626
    annualized_return  0.178316
    information_ratio  1.996555
    max_drawdown      -0.081806
    '以下是计入成本的超额收益分析结果'
                           risk
    mean               0.000512
    std                0.005626
    annualized_return  0.128982
    information_ratio  1.444287
    max_drawdown      -0.091078
    ```
    关于 `qrun` 和[工作流](https://qlib.readthedocs.io/en/latest/component/workflow.html)的详细文档请参见此处。

2. 图形化报告分析：先运行 `python -m pip install .[analysis]` 安装所需依赖，然后用 `jupyter notebook` 运行 `examples/workflow_by_code.ipynb` 即可得到图形化报告。
    - 预测信号（模型预测）分析
      - 分组累计收益
      ![Cumulative Return](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/analysis_model_cumulative_return.png)
      - 收益分布
      ![long_short](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/analysis_model_long_short.png)
      - 信息系数（IC）
      ![Information Coefficient](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/analysis_model_IC.png)
      ![Monthly IC](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/analysis_model_monthly_IC.png)
      ![IC](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/analysis_model_NDQ.png)
      - 预测信号（模型预测）的自相关
      ![Auto Correlation](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/analysis_model_auto_correlation.png)

    - 组合分析
      - 回测收益
      ![Report](https://github.com/microsoft/qlib/blob/main/docs/_static/img/analysis/report.png)
   - 上述结果的[解释说明](https://qlib.readthedocs.io/en/latest/component/report.html)

## 通过代码构建自定义量化研究工作流

自动化工作流不一定适合所有量化研究员的研究流程。为支持灵活的量化研究工作流，Qlib 还提供了模块化接口，允许研究员通过代码构建自己的工作流。[这里](examples/workflow_by_code.ipynb)是一个通过代码构建自定义量化研究工作流的示例。

# 量化研究中的主要挑战与解决方案

量化投资是一个非常特殊的场景，存在许多需要解决的关键挑战。
目前，Qlib 为其中若干挑战提供了解决方案。

## 预测：寻找有价值的信号/模式

准确预测股价走势是构建盈利组合的重要环节。
然而，金融市场中海量且格式各异的数据，使构建预测模型充满挑战。

越来越多的 SOTA 量化研究成果/论文在 `Qlib` 中发布，专注于构建预测模型，从复杂的金融数据中挖掘有价值的信号/模式。

### [量化模型（论文）动物园](examples/benchmarks)

以下是基于 `Qlib` 构建的模型列表：

- [基于 XGBoost 的 GBDT（Tianqi Chen 等，KDD 2016）](examples/benchmarks/XGBoost/)
- [基于 LightGBM 的 GBDT（Guolin Ke 等，NIPS 2017）](examples/benchmarks/LightGBM/)
- [基于 Catboost 的 GBDT（Liudmila Prokhorenkova 等，NIPS 2018）](examples/benchmarks/CatBoost/)
- [基于 pytorch 的 MLP](examples/benchmarks/MLP/)
- [基于 pytorch 的 LSTM（Sepp Hochreiter 等，Neural Computation 1997）](examples/benchmarks/LSTM/)
- [基于 pytorch 的 GRU（Kyunghyun Cho 等，2014）](examples/benchmarks/GRU/)
- [基于 pytorch 的 ALSTM（Yao Qin 等，IJCAI 2017）](examples/benchmarks/ALSTM)
- [基于 pytorch 的 GATs（Petar Velickovic 等，2017）](examples/benchmarks/GATs/)
- [基于 pytorch 的 SFM（Liheng Zhang 等，KDD 2017）](examples/benchmarks/SFM/)
- [基于 tensorflow 的 TFT（Bryan Lim 等，International Journal of Forecasting 2019）](examples/benchmarks/TFT/)
- [基于 pytorch 的 TabNet（Sercan O. Arik 等，AAAI 2019）](examples/benchmarks/TabNet/)
- [基于 LightGBM 的 DoubleEnsemble（Chuheng Zhang 等，ICDM 2020）](examples/benchmarks/DoubleEnsemble/)
- [基于 pytorch 的 TCTS（Xueqing Wu 等，ICML 2021）](examples/benchmarks/TCTS/)
- [基于 pytorch 的 Transformer（Ashish Vaswani 等，NeurIPS 2017）](examples/benchmarks/Transformer/)
- [基于 pytorch 的 Localformer（Juyong Jiang 等）](examples/benchmarks/Localformer/)
- [基于 pytorch 的 TRA（Hengxu Dong 等，KDD 2021）](examples/benchmarks/TRA/)
- [基于 pytorch 的 TCN（Shaojie Bai 等，2018）](examples/benchmarks/TCN/)
- [基于 pytorch 的 ADARNN（YunTao Du 等，2021）](examples/benchmarks/ADARNN/)
- [基于 pytorch 的 ADD（Hongshun Tang 等，2020）](examples/benchmarks/ADD/)
- [基于 pytorch 的 IGMTF（Wentao Xu 等，2021）](examples/benchmarks/IGMTF/)
- [基于 pytorch 的 HIST（Wentao Xu 等，2021）](examples/benchmarks/HIST/)
- [基于 pytorch 的 KRNN](examples/benchmarks/KRNN/)
- [基于 pytorch 的 Sandwich](examples/benchmarks/Sandwich/)

非常欢迎提交新量化模型的 PR。

各模型在 `Alpha158` 和 `Alpha360` 数据集上的表现可参见[这里](examples/benchmarks/README.md)。

### 运行单个模型

上面列出的所有模型都可以用 ``Qlib`` 运行。用户可以在 [benchmarks](examples/benchmarks) 目录中找到我们提供的配置文件和模型细节，更多信息可查阅上面列出的模型文件。

`Qlib` 提供了三种运行单个模型的方式，用户可以选择最适合自己情况的一种：

- 使用上文提到的 `qrun` 工具，基于配置文件运行模型的工作流。
- 基于 `examples` 目录下的[示例](examples/workflow_by_code.py)创建 `workflow_by_code` Python 脚本。

- 使用 `examples` 目录下的脚本 [`run_all_model.py`](examples/run_all_model.py) 运行模型。具体命令示例：`python run_all_model.py run --models=lightgbm`，其中 `--models` 参数可以接受上面列出的任意数量的模型（可用模型见 [benchmarks](examples/benchmarks/)）。更多用例请参阅文件的 [docstrings](examples/run_all_model.py)。
    - **注意**：每个 baseline 的环境依赖不同，请确保 Python 版本符合要求（例如 TFT 由于 `tensorflow==1.15.0` 的限制，仅支持 Python 3.6~3.7）。

### 运行多个模型

`Qlib` 还提供了脚本 [`run_all_model.py`](examples/run_all_model.py)，可以多次迭代运行多个模型。（**注意**：目前该脚本仅支持 *Linux*，未来会支持其他操作系统。此外，它也不支持同一模型并行运行多次，这将在后续开发中修复。）

该脚本会为每个模型创建独立的虚拟环境，并在训练后删除这些环境。因此只会生成并保存 `IC` 和 `backtest` 等实验结果。

以下是运行所有模型 10 次的示例：
```python
python run_all_model.py run 10
```

它还提供了 API，可一次性运行指定模型。更多用例请参阅文件的 [docstrings](examples/run_all_model.py)。

### 破坏性变更

在 `pandas` 中，`group_key` 是 `groupby` 方法的参数之一。从 `pandas` 1.5 到 2.0，`group_key` 的默认值从 `no default` 改为 `True`，这会导致 qlib 运行时报错。因此我们设置了 `group_key=False`，但不能保证以下程序都能正常运行：
* qlib\examples\rl_order_execution\scripts\gen_training_orders.py
* qlib\examples\benchmarks\TRA\src\dataset.MTSDatasetH.py
* qlib\examples\benchmarks\TFT\tft.py

## [适应市场动态](examples/benchmarks_dynamic)

由于金融市场环境的非平稳性，数据分布在不同时期可能发生变化，导致基于训练数据构建的模型在未来测试数据上的表现衰减。
因此，让预测模型/策略适应市场动态，对模型/策略的表现非常重要。

以下是基于 `Qlib` 构建的解决方案列表：
- [滚动重训练](examples/benchmarks_dynamic/baseline/)
- [基于 pytorch 的 DDG-DA（Wendi 等，AAAI 2022）](examples/benchmarks_dynamic/DDG-DA/)

## 强化学习：建模连续决策

Qlib 现在支持强化学习，这一特性专门用于建模连续的投资决策。它通过与环境交互学习来最大化累积奖励，从而帮助投资者优化交易策略。

以下是基于 `Qlib` 构建的解决方案，按场景分类：

### [用于订单执行的强化学习](examples/rl_order_execution)

[这里](https://qlib.readthedocs.io/en/latest/component/rl/overall.html#order-execution)介绍了该场景。所有方法的比较见[这里](examples/rl_order_execution)。
- [TWAP](examples/rl_order_execution/exp_configs/backtest_twap.yml)
- [PPO："An End-to-End Optimal Trade Execution Framework based on Proximal Policy Optimization"，IJCAI 2020](examples/rl_order_execution/exp_configs/backtest_ppo.yml)
- [OPDS："Universal Trading for Order Execution with Oracle Policy Distillation"，AAAI 2021](examples/rl_order_execution/exp_configs/backtest_opds.yml)

# 量化数据集动物园

数据集在量化中扮演着非常重要的角色。以下是基于 `Qlib` 构建的数据集列表：

| 数据集 | 美国市场 | 中国市场 |
| -- | -- | -- |
| [Alpha360](./qlib/contrib/data/handler.py) | √ | √ |
| [Alpha158](./qlib/contrib/data/handler.py) | √ | √ |

[这里](https://qlib.readthedocs.io/en/latest/advanced/alpha.html)是一个使用 `Qlib` 构建数据集的教程。
非常欢迎提交构建新量化数据集的 PR。

# 学习框架

Qlib 具有高度可定制性，其许多组件都是可学习的。
可学习组件是 `Forecast Model`（预测模型）和 `Trading Agent`（交易智能体）的实例。它们基于 `Learning Framework`（学习框架）层进行学习，然后应用到 `Workflow`（工作流）层的多个场景中。
学习框架也会利用 `Workflow` 层（例如共享 `Information Extractor`（信息提取器）、基于 `Execution Env`（执行环境）创建环境）。

基于学习范式，它们可以分为强化学习和监督学习。
- 监督学习的详细文档见[这里](https://qlib.readthedocs.io/en/latest/component/model.html)。
- 强化学习的详细文档见[这里](https://qlib.readthedocs.io/en/latest/component/rl.html)。Qlib 的强化学习框架利用 `Workflow` 层的 `Execution Env` 来创建环境。值得注意的是，它还支持 `NestedExecutor`。这使用户能够同时优化不同层次的策略/模型/智能体（例如，针对特定组合管理策略优化订单执行策略）。

# 更多关于 Qlib

如果你想快速浏览 qlib 最常用的组件，可以尝试[这里](examples/tutorial/)的 notebook。

详细文档整理在 [docs](docs/) 目录中。
构建 HTML 格式文档需要 [Sphinx](http://www.sphinx-doc.org) 和 readthedocs 主题。
```bash
cd docs/
conda install sphinx sphinx_rtd_theme -y
# 或者，也可以用 pip 安装
# pip install sphinx sphinx_rtd_theme
make html
```
你也可以直接在线查看[最新文档](http://qlib.readthedocs.io/)。

Qlib 正在持续活跃开发中。我们的计划记录在 roadmap 中，以 [github project](https://github.com/microsoft/qlib/projects/1) 形式管理。

# 离线模式与在线模式

Qlib 的数据服务器可以部署为 `Offline`（离线）模式或 `Online`（在线）模式，默认是离线模式。

在 `Offline` 模式下，数据部署在本地。

在 `Online` 模式下，数据部署为共享数据服务。数据和缓存由所有客户端共享。由于缓存命中率更高，数据检索性能有望提升，同时占用更少的磁盘空间。在线模式的文档见 [Qlib-Server](https://qlib-server.readthedocs.io/)。在线模式可以通过[基于 Azure CLI 的脚本](https://qlib-server.readthedocs.io/en/latest/build.html#one-click-deployment-in-azure)自动部署。在线数据服务器的源代码见 [Qlib-Server 仓库](https://github.com/microsoft/qlib-server)。

## Qlib 数据服务器性能

数据处理性能对于 AI 这类数据驱动方法至关重要。作为面向 AI 的平台，Qlib 提供了数据存储与处理方案。为了展示 Qlib 数据服务器的性能，我们将其与其他几种数据存储方案进行了比较。

我们通过完成同一任务来评估几种存储方案的性能：从股票市场的基础 OHLCV 日频数据（2007 至 2020 年，每天 800 只股票）创建一个包含 14 个特征/因子的数据集。该任务涉及数据查询和处理。

| | HDF5 | MySQL | MongoDB | InfluxDB | Qlib -E -D | Qlib +E -D | Qlib +E +D |
| -- | -- | -- | -- | -- | -- | -- | -- |
| 总计（1CPU）（秒） | 184.4±3.7 | 365.3±7.5 | 253.6±6.7 | 368.2±3.6 | 147.0±8.8 | 47.6±1.0 | **7.4±0.3** |
| 总计（64CPU）（秒） | | | | | 8.8±0.6 | **4.2±0.2** | |
* `+(-)E` 表示启用（禁用）`ExpressionCache`
* `+(-)D` 表示启用（禁用）`DatasetCache`

大多数通用数据库加载数据耗时过长。深入底层实现后我们发现，在通用数据库方案中，数据经过了过多层接口和不必要的格式转换。
这些开销极大地拖慢了数据加载过程。
Qlib 数据以紧凑格式存储，能高效地组合成数组以供科学计算。

# 相关报告

- [Guide To Qlib: Microsoft's AI Investment Platform](https://analyticsindiamag.com/qlib/)
- [微软也搞AI量化平台？还是开源的！](https://mp.weixin.qq.com/s/47bP5YwxfTp2uTHjUBzJQQ)
- [微矿Qlib：业内首个AI量化投资开源平台](https://mp.weixin.qq.com/s/vsJv7lsgjEi-ALYUz4CvtQ)

# 联系我们

- 如有任何问题，请在[这里](https://github.com/microsoft/qlib/issues/new/choose)创建 issue，或在 [gitter](https://gitter.im/Microsoft/qlib) 上留言。
- 如果想为 `Qlib` 做贡献，请[创建 pull request](https://github.com/microsoft/qlib/compare)。
- 其他事宜，欢迎通过邮件联系我们（[qlib@microsoft.com](mailto:qlib@microsoft.com)）。
  - 我们正在招募新成员（全职和实习生都欢迎），欢迎投递简历！

加入 IM 讨论群：

|[Gitter](https://gitter.im/Microsoft/qlib)|
|----|
|![image](https://github.com/microsoft/qlib/blob/main/docs/_static/img/qrcode/gitter_qr.png)|

# 贡献

感谢所有贡献，感谢所有贡献者！
<a href="https://github.com/microsoft/qlib/graphs/contributors"><img src="https://contrib.rocks/image?repo=microsoft/qlib" /></a>

在 2020 年 9 月将 Qlib 作为开源项目发布到 Github 之前，Qlib 是我们组内的内部项目。遗憾的是，内部提交历史没有保留下来。组内许多成员也为 Qlib 做出了很大贡献，包括 Ruihua Wang、Yinda Zhang、Haisu Yu、Shuyu Wang、Bochen Pang 和 [Dong Zhou](https://github.com/evanzd/evanzd)。特别感谢 [Dong Zhou](https://github.com/evanzd/evanzd) 贡献了 Qlib 的初始版本。

## 指南

本项目欢迎各种贡献和建议。  
**以下是提交 pull request 的一些[代码标准与开发指南](docs/developer/code_standard_and_dev_guide.rst)。**

做贡献并不难。解决一个 issue（哪怕只是回答 [issues 列表](https://github.com/microsoft/qlib/issues)或 [gitter](https://gitter.im/Microsoft/qlib) 中提出的问题）、修复/提交一个 bug、改进文档，甚至修正一个拼写错误，都是对 Qlib 的重要贡献。

例如，如果你想为 Qlib 的文档/代码做贡献，可以按照下图中的步骤操作。
<p align="center">
  <img src="https://github.com/demon143/qlib/blob/main/docs/_static/img/change%20doc.gif" />
</p>

如果你不知道如何开始贡献，可以参考以下示例：

| 类型 | 示例 |
| -- | -- |
| 解决问题 | [回答问题](https://github.com/microsoft/qlib/issues/749)；[提交](https://github.com/microsoft/qlib/issues/765)或[修复](https://github.com/microsoft/qlib/pull/792) bug |
| 文档 | [改进文档质量](https://github.com/microsoft/qlib/pull/797/files)；[修正拼写错误](https://github.com/microsoft/qlib/pull/774) |
| 功能 | 实现[请求的功能](https://github.com/microsoft/qlib/projects)，例如[这个](https://github.com/microsoft/qlib/pull/754)；[重构接口](https://github.com/microsoft/qlib/pull/539/files) |
| 数据集 | [添加数据集](https://github.com/microsoft/qlib/pull/733) |
| 模型 | [实现新模型](https://github.com/microsoft/qlib/pull/689)，[模型贡献说明](https://github.com/microsoft/qlib/tree/main/examples/benchmarks#contributing) |

标有 [Good first issues](https://github.com/microsoft/qlib/labels/good%20first%20issue) 的 issue 表示易于上手，适合作为贡献起点。

你可以通过 `rg 'TODO|FIXME' qlib` 找到 Qlib 中一些有待完善的实现。

如果你希望成为 Qlib 的维护者以贡献更多（例如帮助合并 PR、分类 issue），请通过邮件（[qlib@microsoft.com](mailto:qlib@microsoft.com)）联系我们。我们很乐意帮你提升权限。

## 许可证

大多数贡献需要你同意 Contributor License Agreement（CLA），声明你有权且确实授予我们使用你的贡献的权利。详情请访问 https://cla.opensource.microsoft.com。

当你提交 pull request 时，CLA 机器人会自动判断你是否需要提供 CLA，并相应地标记 PR（例如状态检查、评论）。只需按照机器人提供的说明操作即可。你只需在所有使用我们 CLA 的仓库中完成一次此操作。

本项目已采纳 [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/)。
更多信息请参阅[行为准则 FAQ](https://opensource.microsoft.com/codeofconduct/faq/)，或发送邮件至 [opencode@microsoft.com](mailto:opencode@microsoft.com) 咨询任何问题或意见。
