# M3 可解释 AI 忠实性证伪协议 · 千界花园（M 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-xai-falsify/commits/main) · **千界花园 M3 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

SHAP/LIME 等解释方法的忠实性检验：随机特征扰动/特征删除/反事实替换后解释是否稳定。

**专利**：可立模板→「XAI 解释忠实性的多扰动对照判定装置」

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | SHAP/LIME 等解释方法的忠实性检验：随机特征扰动/特征删除/反事实替换后解释是否稳定 |
| 所属体系 | 千界花园 M3 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 12 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `m_xai.py`：SHAP/LIME 解释的对抗扰动稳定性判据框架 |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/m_xai.py --selftest
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-gatekeeper](https://github.com/YIMENGLAOSHI/garden-gatekeeper) | 验收检查模式 |
| [garden-memristor](https://github.com/YIMENGLAOSHI/garden-memristor) | 器件解释对象 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
