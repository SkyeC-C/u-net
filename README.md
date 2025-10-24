# U-Net for Antarctic Krill Extraction

基于U-Net的南极磷虾声呐图像分割项目。

## 项目结构

```
u-net/
├── data_preprocessing/          # 数据预处理脚本
│   ├── 1_makedataset_0_300.py  # 从原始.raw声呐数据生成h5数据集
│   ├── 2_cropall_256_180_selectdata.py  # 裁剪并筛选数据(256x256, stride=180)
│   └── 3_split_dataset.py      # 划分训练集和验证集(7:3)
├── util_raw/                    # 声呐数据读取和处理工具
│   ├── read.py                  # 读取.raw文件
│   ├── process.py               # 数据处理函数
│   ├── cmap.py                  # 颜色映射
│   └── CCAMLR.py               # CCAMLR标准相关
├── packages/                    # 第三方依赖包
│   └── echolab2/               # 声呐数据处理库
├── networks/                    # 神经网络模型
│   ├── unet.py                 # U-Net模型定义
│   └── net_factory.py          # 网络工厂
├── fully_supervision/           # 全监督训练代码
│   ├── train.py                # 训练脚本
│   ├── test.py                 # 测试脚本
│   ├── dataloader.py           # 数据加载器
│   └── Metric.py               # 评估指标
└── requirements.txt             # Python依赖

```

## 数据预处理流程

```
原始声呐数据(.raw)
    ↓
1_makedataset_0_300.py (生成h5数据集，深度范围0-300m)
    ↓
2_cropall_256_180_selectdata.py (裁剪为256x256的patch，步长180)
    ↓
3_split_dataset.py (划分训练/验证集，比例7:3)
    ↓
训练集/验证集
```

## 环境配置

```bash
pip install -r requirements.txt
```

## 使用说明

### 1. 数据预处理

#### 步骤1: 生成h5数据集

```bash
cd data_preprocessing
python 1_makedataset_0_300.py
```

**配置参数:**
- `root_path`: 原始.raw数据文件夹路径
- `out_path`: 输出h5文件的路径
- `choosedepth`: 选择的深度范围，默认[0, 300]

**功能:**
- 读取120kHz、70kHz、38kHz三个频率的声呐数据
- 噪声去除（干扰噪声、背景噪声、低信噪比噪声）
- 海底检测和掩码
- 磷虾群检测
- 生成标签（0: 背景, 1: 磷虾, 2: 海底）

#### 步骤2: 裁剪和筛选数据

```bash
python 2_cropall_256_180_selectdata.py
```

**配置参数:**
- `path`: 步骤1生成的h5数据集路径
- `out_path`: 输出裁剪后数据的路径
- `size`: 裁剪尺寸，默认256
- `stride`: 滑动步长，默认180
- `set_trainday`: 选择前N天的数据，默认21
- `choose_everyday`: 每天选择的文件数，默认5

**功能:**
- 将大图像裁剪为256x256的小patch
- 只保留包含标签的patch（过滤空白区域）
- 生成可视化PNG图像

#### 步骤3: 划分训练/验证集

```bash
python 3_split_dataset.py
```

**配置参数:**
- `h5_crop_path`: 步骤2生成的裁剪数据路径
- `train_ratio`: 训练集比例，默认0.7

**功能:**
- 随机划分训练集和验证集（7:3）
- 将文件移动到train/val子文件夹
- 生成训练/验证数据记录文件

### 2. 模型训练

```bash
cd fully_supervision
python train.py
```

### 3. 模型测试

```bash
python test.py
```

## 预训练模型

原始项目提供了不同频率组合的预训练模型，可从以下链接下载：

| 输入频率 | .pkl文件 | .pth文件 |
| --- | --- | --- |
| 38 kHz | [38.pkl](https://drive.google.com/file/d/1NuL_89BaajEex2lpCnmbffFqtXEJfXIX/view?usp=sharing) | [38.pth](https://drive.google.com/file/d/1tpq0KwHU1F6UviS2vnNCQMJ9ZiQE99pw/view?usp=drive_link) |
| 70 kHz | [70.pkl](https://drive.google.com/file/d/1KR1_-XXkfpm9BXDTseY9_9SwuVPSLSrJ/view?usp=drive_link) | [70.pth](https://drive.google.com/file/d/1SU2-Roiz7PUbC1JYy3NA10SwHrqPMcIa/view?usp=drive_link) |
| 120 kHz | [120.pkl](https://drive.google.com/file/d/1vhLiLkg1OqvddzJaDaiP_pAPjseR2DoG/view?usp=sharing) | [120.pth](https://drive.google.com/file/d/1iDnkRJcT2BzpwUrsNkL5s_no5RnYrDMC/view?usp=drive_link) |
| 70+38 kHz | [70+38.pkl](https://drive.google.com/file/d/1j9Fy4L5uF1w3ssScXboGBQx2RjlFiGJF/view?usp=drive_link) | [70+38.pth](https://drive.google.com/file/d/1A43IFyXsQjUzEe_plsbUz9m2lXQlU-XS/view?usp=drive_link) |
| 120+70 kHz | [120+70.pkl](https://drive.google.com/file/d/16SRmp3VoSrn3sE_LuLQ2b3FQsgehDAIm/view?usp=drive_link) | [120+70.pth](https://drive.google.com/file/d/1uoYoT1k4eIdKUtMLMaqDXksCN9yl9oju/view?usp=drive_link) |
| 120+38 kHz | [120+38.pkl](https://drive.google.com/file/d/134Kk2wZtdnUcb3iT4FXiZbKt5y0P2swc/view?usp=drive_link) | [120+38.pth](https://drive.google.com/file/d/11IrRnW4uoxdqMIJxZp4Iui-fSTez1aRi/view?usp=drive_link) |
| 120+70+38 kHz | [120+70+38.pkl](https://drive.google.com/file/d/1tVo1mtkQridOTZo-zzrfg2ozEo53EL_0/view?usp=drive_link) | [120+70+38.pth](https://drive.google.com/file/d/1sC2KqAHwPngDS3bdH9HQGwtL5Yn6XOrZ/view?usp=drive_link) |

## 数据格式

### 输入数据 (.raw)
- Simrad EK60/EK80 原始声呐数据文件
- 多频率（38kHz, 70kHz, 120kHz）

### 中间数据 (.h5)
- image: [7, height, width] - 包含Sv120, Sv70, Sv38, range, nautical_mile, lat, lon
- label: [height, width] - 分割标签（0: 背景, 1: 磷虾, 2: 海底）

## 注意事项

1. 数据预处理脚本中的路径需要根据实际情况修改
2. 确保有足够的磁盘空间存储中间数据和最终数据集
3. echopy库可能需要额外配置，请参考其官方文档
4. 预处理过程可能需要较长时间，建议使用GPU加速

## 原始代码仓库

https://github.com/972497768/code

## 许可证

请参考原始项目的许可证要求。
