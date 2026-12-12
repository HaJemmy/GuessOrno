# GuessOrno
![GuessOrno 首页](docs/screenshot.png)
> 一个完全运行在浏览器本地的概率抽奖实验，以及一个只有 **81 个参数** 的小型 PyTorch 模型。
>
> A local-first probability playground with a tiny, fully reproducible PyTorch model.

GuessOrno 是一个开源的学习项目：它把「带权随机、档位下注、十连抽、模型调节权重」做成一个可直接打开的网页，同时把模型、训练代码、合成数据和构建脚本完整公开。项目不涉及真实货币、充值、支付、线上博彩或任何形式的真实赌博。

**这个项目适合用来学习：**

- 纯 HTML / CSS / JavaScript 的状态机、Canvas 刮奖、无障碍弹窗与响应式布局；
- 用合成数据训练一个极小 MLP，再把权重移植到浏览器；
- 可复现实验、模型卡、MIT 开源协作与单文件交付。

---

## 预览

![GuessOrno 首页](docs/screenshot.png)

![启动说明](docs/notice.png)

![开奖结果](docs/result.png)

![十连抽结果](docs/ten-pull.png)

---

## 快速开始

### 方式一：直接打开

下载或克隆仓库后，双击：

```text
dist/GuessOrno.html
```

这是一个约 220 KB 的单文件，内嵌样式、脚本、十连抽页面和模型权重，不依赖网络、字体、图片或服务器。

### 方式二：开发模式

```bash
# 在仓库根目录
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000/web/index.html
```

开发模式会把十连抽作为同目录的 `gacha.html` 加载；单文件构建则使用 `srcdoc` 内嵌，不需要外部文件。

---

## 玩法（公开版）

1. 输入本局参考总分，支持正负数和 0；
2. 从可用额度里选择 `10 / 50 / 100 / 150 / 梭哈` 五档之一；
3. 每次开奖按所选下注额计算「基准」，再把结果计入总分；下注额本身不扣总分；
4. 每人 5 次计分机会；前 5 次固定 **3 次扣分、2 次加分**；
5. 特殊事件可改变结果，包含幸运、倒霉、返还、翻倍、十连抽等；
6. 抽中十连抽会启动独立页面；十连结果返回后计入总分；
7. 所有普通负分不超过下注额的 2 倍；全局止损为起始总分绝对值的 2 倍（最低 600）；单次结果上限 +666 / -888；
8. 负分状态下正分结果 ×1.2，鼓励回归；
9. 分数归零会弹出重新录入提示。

> 这是一个概率演示，不是投资、金融、博彩或任何真实收益产品。请不要把它用于真实金钱往来。

---

## 项目结构

```text
GuessOrno/
├─ web/
│  ├─ index.html          # 主页面（无外部图片）
│  └─ gacha.html           # 十连抽动画页（可独立打开）
├─ ml/
│  ├─ generate_data.py     # 10,000 条合成数据
│  ├─ train_model.py       # 3→16→1 MLP 训练
│  └─ predictor.py         # Python 推理接口
├─ model/
│  ├─ adjuster_model.pth   # 训练好的 3,278 字节 checkpoint
│  └─ weights.json          # 便于审计/移植的权重导出
├─ data/
│  └─ train_data.csv       # 可复现的合成训练集
├─ scripts/
│  ├─ build_single.py      # 生成 dist/GuessOrno.html
│  └─ export_js_weights.py # checkpoint → JSON
├─ tests/
│  ├─ test_predictor.py
│  └─ test_dataset.py
├─ docs/
│  ├─ screenshot.png
│  ├─ notice.png
│  ├─ mobile.png
│  ├─ result.png
│  └─ ten-pull.png
├─ dist/
│  └─ GuessOrno.html       # 单文件成品
├─ README.md
├─ MODEL_CARD.md
├─ LICENSE
├─ AUTHORS.md
├─ CONTRIBUTING.md
├─ requirements.txt
└─ .gitignore
```

---

## 模型

| 项目 | 值 |
|---|---|
| 名称 | `GuessOrno-MLP` |
| 结构 | `3 → 16 → ReLU → 1 → Sigmoid` |
| 可训练参数 | **81** |
| 输入 | `consecutive_fails`、`total_draws`、`current_score` |
| 输出 | `0.5 – 1.5` 的权重系数 |
| 训练数据 | 10,000 条本地合成样本，seed 42 |
| 训练 | 140 epochs，batch 1024，Adam，MSE，90/10 划分 |
| 验证 MSE | 0.000519 |
| 验证 MAE | 0.018663 |
| 训练耗时 | 约 9.7 秒（CPU） |
| 单次推理 | 约 0.05 ms |
| 文件大小 | 3,278 bytes（checkpoint） |

模型只调节**档位权重的相对大小**，不直接决定正负、不预测真实世界结果。完整说明、适用边界和限制见 [MODEL_CARD.md](MODEL_CARD.md)。

### 复现训练

> 推荐 Python 3.10 / 3.11（PyTorch 2.2.2 的官方 wheel 覆盖较稳）。

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
# source .venv/bin/activate

pip install -r requirements.txt
# CPU-only PyTorch（推荐，体积较小）：
# pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu

python ml/generate_data.py
python ml/train_model.py
python scripts/export_js_weights.py
```

默认路径已经适配仓库结构：

- 数据：`data/train_data.csv`
- 模型：`model/adjuster_model.pth`

### Python 推理

```python
import sys
sys.path.insert(0, "ml")
from predictor import LotteryAdjuster

adjuster = LotteryAdjuster()
print(adjuster.get_adjustment(12, 340, -180))
# {'multiplier': 1.2459}
```

---

## 构建单文件

```bash
python scripts/build_single.py
```

输出：

```text
dist/GuessOrno.html
```

构建脚本会：

- 把 `web/gacha.html` 作为字符串嵌入 `window.GACHA_HTML`；
- 确认没有 `1.jpg` 等外部图片引用；
- 确认模型脚本存在；
- 打印外部 `src`/`href` 检查结果。

---

## 发布到 GitHub

在 GitHub 新建一个空仓库（不要勾选自动生成 README），然后在本目录执行：

```bash
git init -b main
git add .
git commit -m "Initial public release: GuessOrno"
git remote add origin https://github.com/<你的用户名>/GuessOrno.git
git push -u origin main
```

首次提交前请设置 Git 身份：

```bash
git config user.name "你的名字"
git config user.email "你的 GitHub 邮箱"
```

建议把仓库描述写成：`A local-first probability demo with a tiny PyTorch model — educational, MIT licensed.`

---

## 测试

```bash
python -m unittest discover -s tests -v
```

浏览器冒烟测试（可选，需要 Edge/Chrome）：

1. 打开 `dist/GuessOrno.html`；
2. 确认启动说明、模型说明、320 px / 1280 px 布局；
3. 输入 +100，确认 150 档置灰；
4. 开一次奖；确认结果、历史、模型名；
5. 抽中十连抽时确认独立页面与返回汇总。

---

## 数据与隐私

- 没有后端、没有账号、没有网络请求、没有遥测；
- 总分与历史只保存在当前页面内存；刷新即清空；
- 合成数据不包含任何真人或学生信息；
- 不收集、不上传任何输入。

---

## 许可证

代码、合成数据与模型权重均以 [MIT License](LICENSE) 发布。你可以自由学习、修改、再发布；请保留版权与许可声明。

如果你在课堂、社团或作品集中使用本项目，欢迎在 [AUTHORS.md](AUTHORS.md) 中补充你的署名与说明。

---

## English summary

GuessOrno is a local-first, single-page probability demo and a tiny PyTorch model. It includes a reproducible synthetic dataset, a 3→16→1 MLP with 81 parameters, a Python inference API, an embedded ten-pull animation, and a fully self-contained HTML build. There is no backend, no network request, no account, and no real-money gambling. Code, data, and weights are released under the MIT License. See [MODEL_CARD.md](MODEL_CARD.md) for intended use and limitations.

---

## 致谢

- 概率、Canvas、前端状态机与模型移植的实现全部在本仓库内；
- 视觉方向受工业科幻界面与轨道图形启发，但未使用任何第三方游戏素材、角色、音频或商标；
- 感谢所有愿意阅读代码、复现实验和提出改进的人。
