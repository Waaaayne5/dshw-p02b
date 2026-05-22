## P02b：CSMAR 上市公司财务特征清洗与分析

**姓名**：黄伟煌  
**学号**：25210144  

## 一、项目说明

本项目基于 CSMAR（国泰安）数据库，构建 A 股上市公司 2000—2024 年公司年度面板数据，并围绕资本结构、盈利能力、现金持有、行业负债率差异和股权结构变化开展描述性分析。

本作业重点在于从原始压缩包出发，完成数据解压、字段识别、变量构造、数据清洗、多表合并、离群值处理、数据存储和可视化分析，形成一套可复现的数据处理流程。

## 二、数据来源

| 项目 | 说明 |
| --- | --- |
| 数据库 | CSMAR（国泰安） |
| 原始文件位置 | `data/data_raw_zip/` |
| 解压后文件位置 | `data/raw/` |
| 样本范围 | A 股上市公司 |
| 样本期间 | 2000—2024 年 |
| 数据频率 | 年度 |
| 报表口径 | 合并报表 |
| 合并主键 | `code-year` |

原始数据文件体积较大，未上传至 GitHub。复现时需将 7 个 CSMAR 原始压缩包放入 `data/data_raw_zip/`，再依次运行 Notebook，即可重建清洗后数据、表格和图形。

## 三、项目目录结构

```text
dshw-p02b/
├── README.md
├── report.html
├── requirements.txt
├── .gitignore
├── 01_extract_raw_data.ipynb
├── 02_clean_construct_variables.ipynb
├── 03_analysis.ipynb
├── process_log.txt
├── data/
│   ├── data_raw_zip/
│   ├── raw/
│   ├── dict/
│   │   └── variable_dictionary.csv
│   ├── clean/
│   │   └── firm_year_clean.csv
│   ├── combined/
│   │   ├── csmar_firm_year_panel.csv
│   │   └── csmar_firm_year_panel.parquet
│   └── temp/
└── output/
    ├── tables/
    └── figures/
```

上述目录由 Python 代码自动创建，未手工逐项新建。

## 四、原始文件说明

| 原始文件或文件夹 | 主要内容 | 使用变量 |
| --- | --- | --- |
| `CSMAR常用变量-2000-2024` | 年度常用变量，包括股权结构、治理结构、机构持股和管理层信息 | `Shrcr1`, `Shrhfd5`, `Shrz`, `PropertyRightsNature`, `ConcurrentPosition`, `Boardsize2`, `IndDirector`, `StaffNumber` |
| `上市公司基本信息年度表` | 上市公司年度基本信息，包括简称、行业、地区、上市日期等 | `ShortName`, `IndustryCode`, `IndustryName`, `IndustryCodeC`, `IndustryNameC`, `LISTINGDATE`, `PROVINCE`, `FullName` |
| `资产负债表-2000-2010` | 2000—2010 年资产负债表年频数据 | `FS_Combas-A001000000`, `FS_Combas-A002000000`, `FS_Combas-A003000000`, `FS_Combas-A002100000`, `FS_Combas-A002200000` 等 |
| `资产负债表-2011-2024` | 2011—2024 年资产负债表年频数据 | 同上，用于与 2000—2010 年数据纵向拼接 |
| `利润表-现金流量表-2000-2010` | 2000—2010 年利润表和现金流量表年频数据 | `FS_Comins-B002000000`, `FS_Comscfd-C001000000` 等 |
| `利润表-现金流量表-2011-2024` | 2011—2024 年利润表和现金流量表年频数据 | 同上，用于与 2000—2010 年数据纵向拼接 |
| `上市公司基本信息变更表2000-2024` | 公司基本信息变更记录 | 作为辅助核验文件，不直接参与最终面板合并 |

## 五、变量构造说明

| 变量 | 含义 | 计算方式 | 原始变量来源 |
| --- | --- | --- | --- |
| `Lev` | 总负债率 | 总负债 / 总资产 | `FS_Combas-A002000000 / FS_Combas-A001000000` |
| `SL` | 流动负债率 | 流动负债 / 总资产 | `FS_Combas-A002100000 / FS_Combas-A001000000` |
| `LL` | 长期负债率 | 非流动负债 / 总资产 | `FS_Combas-A002200000 / FS_Combas-A001000000` |
| `SDR` | 短债比率 | 流动负债 / 总负债 | `FS_Combas-A002100000 / FS_Combas-A002000000` |
| `Cash` | 现金比率 | 货币资金 / 总资产 | `FS_Combas-A001101000 / FS_Combas-A001000000` |
| `ROA` | 总资产收益率 | 净利润 / 总资产 | `FS_Comins-B002000000 / FS_Combas-A001000000` |
| `ROE` | 净资产收益率 | 净利润 / 所有者权益 | `FS_Comins-B002000000 / FS_Combas-A003000000` |
| `SLoan` | 短期银行借款率 | 短期借款 / 总资产 | `FS_Combas-A002101000 / FS_Combas-A001000000` |
| `LLoan` | 长期银行借款率 | 长期借款 / 总资产 | `FS_Combas-A002201000 / FS_Combas-A001000000` |
| `Top1` | 第一大股东持股比例 | 第一大股东持股比例 / 100 | `Shrcr1` |
| `HHI5` | 前五大股东持股集中度 | 使用 CSMAR 前五大股东集中度字段 | `Shrhfd5` |
| `Size` | 公司规模 | ln（总资产） | `FS_Combas-A001000000` |
| `Age` | 上市年限 | 会计年度 - 上市年份 + 1 | `year`, `LISTINGDATE` |

详细变量来源、单位和口径说明见：

```text
data/dict/variable_dictionary.csv
```


## 六、数据清洗说明

### （一）主键统一

股票代码统一为 6 位字符串，记为 `code`；会计年度统一为整数型，记为 `year`。所有核心数据表均以 `code-year` 作为合并主键。

### （二）日期处理

`EndDate`、`LISTINGDATE`、`EstablishDate` 等日期字段统一转换为 `datetime64` 格式，便于后续提取年度和进行样本筛选。

### （三）样本筛选

本文保留 2000 年及以后年度观测。为避免将上市前或无有效财务报表的公司年度记录纳入分析，进一步要求资产总计非缺失且大于 0；若上市日期可得，则剔除上市年份之前的观测。

最终面板包含：

| 指标 | 数值 |
| --- | --- |
| 公司年度观测数 | 70,213 |
| 上市公司数量 | 5,819 |
| 年份范围 | 2000—2024 年 |
| 变量数量 | 73 |

### （四）重复值处理

对各表分别检查 `code-year` 是否重复。若存在重复，优先保留年报口径记录；若仍重复，则按排序规则保留一条。经处理后，各表在合并前均满足主键唯一要求。

### （五）缺失值处理

缺失值不进行均值填补或前后填补。比率变量计算过程中，若分母为 0 或缺失，则结果记为 `NaN`。该处理方式可以避免人为制造财务信息，提高数据口径的稳健性。

### （六）异常值处理

对资产总计小于等于 0、所有者权益为负、比率异常等情况进行识别和记录。负权益公司不直接删除，而是保留并设置异常标记，便于后续分析时识别。

### （七）离群值处理

对以下变量按年度 1% 和 99% 分位数进行缩尾处理：

```text
Lev, SL, LL, SDR, Cash, ROA, ROE, SLoan, LLoan, HHI5
```

同时保留缩尾前变量，命名为 `_raw` 后缀，例如 `Lev_raw` 和 `Lev`。`Size`、`Top1` 和 `Age` 不进行缩尾处理。

### （八）合并规则

以资产负债表为基准表，依次左连接利润表及现金流量表、常用变量表和上市公司基本信息表。每次合并均记录行数变化，关键处理步骤写入 `process_log.txt`。

## 七、输出文件

### （一）清洗后数据

| 文件 | 说明 |
| --- | --- |
| `data/clean/firm_year_clean.csv` | 清洗后的公司年度面板数据 |
| `data/combined/csmar_firm_year_panel.csv` | 分析用公司年度面板数据 |
| `data/combined/csmar_firm_year_panel.parquet` | Parquet 格式面板数据 |
| `data/combined/csmar_finance.db` | SQLite 数据库，本地生成，不上传 GitHub |

### （二）统计表格

| 文件 | 说明 |
| --- | --- |
| `output/tables/missing_summary.csv` | 核心变量缺失值汇总 |
| `output/tables/winsor_summary.csv` | 缩尾前后统计对比 |
| `output/tables/yearly_summary.csv` | 年度描述统计表 |
| `output/tables/yearly_summary.xlsx` | 年度描述统计 Excel 版 |
| `output/tables/industry_selected_years_summary.csv` | 指定年份行业变量均值表 |
| `output/tables/industry_selected_years_summary.xlsx` | 指定年份行业变量均值 Excel 版 |

### （三）图形输出

| 文件 | 内容 |
| --- | --- |
| `fig01_lev_mean_median.png` | Lev 年度均值和中位数 |
| `fig02_roa_cash_mean.png` | ROA 与 Cash 年度均值 |
| `fig03_industry_lev_equal_weight.png` | 行业算术平均负债率 |
| `fig04_industry_lev_asset_weighted.png` | 行业资产加权平均负债率 |
| `fig05_top1_boxplot_selected_years.png` | Top1 指定年份箱线图 |


## 八、存储方式说明

### （一）CSV

CSV 是本项目的基础提交格式。其优点在于通用性强、人类可读、跨软件兼容性好，可直接被 Python、R、Stata、Excel 等工具读取。其不足在于不支持压缩编码、缺乏 Schema 约束，且在大规模数据场景下读取效率较低。

本作业仍以 CSV 作为基础格式，主要原因是本次数据规模在单机分析范围内可承受，且 CSV 便于课程审阅和跨平台复现。

### （二）Parquet

本文额外保存 Parquet 文件：

```text
data/combined/csmar_firm_year_panel.parquet
```

Parquet 为列式存储格式，支持按列读取、类型保留和压缩编码。对于只读取少数变量的分析任务，Parquet 可以减少 I/O 开销。在扩展至季度数据、多数据库合并或更大规模面板时，Parquet 的体积和速度优势会更明显。

### （三）SQLite

本文同时构建 SQLite 数据库：

```text
data/combined/csmar_finance.db
```

数据库包含 3 张表：

| 表名 | 内容 |
| --- | --- |
| `firm_year_finance` | 公司年度财务指标 |
| `firm_info` | 公司基本信息 |
| `ownership` | 股权结构指标 |

SQLite 适合进行条件筛选、分组汇总和跨表查询。数据库文件不上传 GitHub，可通过运行 `02_clean_construct_variables.ipynb` 自动重建。


## 九、主要分析结论

### （一）样本规模持续扩张

最终样本覆盖 5,819 家 A 股上市公司。公司年度观测数由 2000 年的 1,176 条增加至 2024 年的 5,480 条，增幅为 365.99%。该变化反映了 A 股市场持续扩容，也体现出资本市场服务实体经济和高质量发展的制度基础不断完善。

### （二）资本结构呈阶段性调整

Lev 年度均值最高为 2006 年的 0.5974，最低为 2023 年的 0.4135。2000 年 Lev 均值为 0.4480，2024 年为 0.4218，整体呈现先升后降特征。该结果说明，上市公司债务扩张在早期较为明显，后期在宏观去杠杆、防范金融风险和高质量发展导向下，资本结构趋于稳健。

### （三）盈利能力承压与现金管理并存

ROA 年度均值最高为 2010 年的 0.0474，2024 年降至 0.0136，说明近年上市公司资产收益水平有所承压。Cash 年度均值由 2005 年的 0.1393 上升至 2023 年的 0.2004，表明企业在经营不确定性增强、融资环境变化和投资回报压力加大的背景下，更加重视流动性储备和现金管理。

### （四）行业债务风险存在结构差异

2023 年金融业、建筑业、房地产业 Lev 分别为 0.7706、0.6782 和 0.6232，显著高于制造业的 0.3784。资产加权后，金融业、建筑业、房地产业 Lev 分别上升至 0.9117、0.7694 和 0.7454，说明大规模企业对行业整体债务风险具有更高影响。

### （五）股权结构整体趋于分散

Top1 中位数由 2005 年的 0.3770 降至 2023 年的 0.2952，降幅为 21.70%；IQR 由 0.2632 降至 0.2056，说明第一大股东持股比例下降，且公司间差异有所收窄。该变化与股权分置改革、资本市场扩容、再融资和机构投资者发展等因素有关。


## 十、GitHub 仓库

```text
https://github.com/Waaaayne5/dshw-p02b
```


## 十一、如何运行

1. 安装依赖：

```bash
pip install -r requirements.txt
```

2. 将 7 个 CSMAR 原始压缩包放入：

```text
data/data_raw_zip/
```

3. 运行 `01_extract_raw_data.ipynb`，自动创建目录、解压原始数据并识别文件结构。

4. 运行 `02_clean_construct_variables.ipynb`，完成数据清洗、变量构造、多表合并、缩尾处理、变量字典生成、CSV/Parquet/SQLite 输出。

5. 运行 `03_analysis.ipynb`，生成年度统计表、行业统计表和 5 张核心图形。

6. 打开 `report.html` 阅读完整分析报告。


## 十二、GitHub 上传说明

由于 CSMAR 原始数据文件体积较大，且涉及数据库授权使用，以下内容不上传 GitHub：

```text
data/data_raw_zip/
data/raw/
data/temp/
*.db
```

清洗后的核心数据文件 `data/clean/` 和 `data/combined/` 是否上传，根据课程提交要求和仓库容量情况决定。无论是否上传，均可通过运行 Notebook 从原始压缩包重建。
```