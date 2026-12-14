# JEPA Radar — JEPA 范式爆发前夜：LeCun × 浙大孙俊涵技术全景与突破推演

🌐 **在线访问地址（GitHub Pages）**：https://wenyu-robot.github.io/jepa-radar/

一个零依赖、单页交互式 **JEPA（Joint-Embedding Predictive Architecture）世界模型研究梳理与前瞻情报站**，帮助科研人员、具身智能工程师与技术关注者快速看懂 **Yann LeCun（Meta / AMI Labs）** 与 **浙江大学孙俊涵团队（ZJU CAD&CG）** 的核心脉络与最新突破。

![JEPA Radar Cover](./og-cover.png)

## ✨ 页面亮点

1. **第一性原理对比（JEPA vs LLM/VLA vs 视频生成世界模型）**
   - 交互切换三种范式的数据流与算力分配，拆解 JEPA 长期存在的三大瓶颈（表征坍缩、测试时搜索慢、少样本跨域泛化）。
2. **双线演进项目图谱（11 个核心里程碑）**
   - **LeCun / Meta / AMI Labs 线**：`I-JEPA` → `V-JEPA 2 / 2-AC` → `LeJEPA (SIGReg)` → `VL-JEPA` → `V-JEPA 2.1` → `LeWorldModel (LeWM)` → `AMI Labs`
   - **浙大孙俊涵 (zju3dv) 线**：`INTACT`（3ms 免搜索同构意图控制）→ `SADL`（零参数单边供需正则，坍缩率 50%→0%）→ 2026.12 前瞻动态
3. **硬核原理交互实验室**
   - **SADL 供需几何交互模拟器**：实时调节投影端需求 $q$ 与编码器供给 $k$，观察单边损失 $\mathcal{L}_{\text{SADL}}$ 与梯度反传机制。
   - **INTACT 同构意图 vs CEM 搜索对比图**：可视化 1.48s 采样搜索到 3ms 直出动作的 300× 提速原理。
4. **前瞻动态技术推理板 & 6 项冷静核验清单**
   - 基于已发表论文（LeWM / INTACT / SADL）与 2026.12 社区公开前瞻线索，交叉推演 18M 无预训练零样本真机背后的可能机制，并提供防 hype 的 6 项实证核验指标。
5. **早期入局实操路线图**
   - 科研切入点、低成本具身复现路径、端侧极小多模态机会，以及核心开源仓库直达与本地保存的抢跑清单。

## 🚀 本地预览与 GitHub Pages 部署

- **本地打开**：直接双击根目录的 `index.html` 即可离线浏览（无任何外部 CDN 依赖）。
- **GitHub Pages 上线**：
  1. 将本仓库推送到 GitHub；
  2. 进入仓库 **Settings → Pages**；
  3. **Source** 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，点击 **Save**；
  4. 等待约 30 秒，即可通过 https://wenyu-robot.github.io/jepa-radar/ 公开访问！

## 📚 核心参考文献与项目

- **I-JEPA**: [arXiv:2301.08243](https://arxiv.org/abs/2301.08243)
- **V-JEPA 2**: [arXiv:2506.09985](https://arxiv.org/abs/2506.09985)
- **LeJEPA (SIGReg)**: [arXiv:2511.08544](https://arxiv.org/abs/2511.08544)
- **VL-JEPA**: [arXiv:2512.10942](https://arxiv.org/abs/2512.10942)
- **V-JEPA 2.1**: [arXiv:2603.14482](https://arxiv.org/abs/2603.14482)
- **LeWorldModel (LeWM)**: [arXiv:2603.19312](https://arxiv.org/abs/2603.19312)
- **INTACT**: [arXiv:2607.26056](https://arxiv.org/abs/2607.26056) · [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA)
- **SADL**: [arXiv:2611.21596](https://arxiv.org/abs/2611.21596) · [zju3dv/SADL](https://github.com/zju3dv/SADL)

## ⚠️ 免责声明

本页面中的“前瞻技术推演”板块属于基于公开学术论文与社区讨论的逻辑分析与假说推演，不代表任何作者或机构的官方立场，请以正式发表的论文与开源代码为准。
