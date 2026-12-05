# catalog-qr-notion-pipeline

把工厂产品画册（PDF 二维码 + Excel 产品清单与内嵌白底图）全自动采集、清洗并同步为高质量 Notion 多媒体产品总库的可复用 Skill。

> 本 Skill 沉淀自实战构建三大工厂画册（`MAGICSTAR` 60 款 + `ZHENGWO` 117 款 + `VLAND` 724 款 = **901 个 SKU**）全量上库 Notion 并通过 `A0–A6` 零信任审计的完整工程经验。

---

## 一、这套方法解决什么问题？

传统抓取画册二维码再导表上库，通常会踩中以下隐蔽问题：

1. **HTML 表格在 Notion 里炸裂**：微信图文里的参数 `<table>` 若按纯文本抓，会散落成几十个平铺 `heading_3`，既难看又丢失“包装与重量”字段。
2. **图片漏抓、空白页多**：草料（Clewm）SPA 未渲染完就缓存成空页面；微信公众号“账号已迁移”跳转未追踪；未印二维码或文章已删导致 Notion 页面一片空白。
3. **原厂画册本身印错二维码**：画册排版把相邻两个 SKU 二维码印反，或把 A 车型的二维码印到了 B 车型上，直接抓取会导致张冠李戴。
4. **Notion 接口限流与大视频阻塞**：批量并发删除/上传极易触发 `429 Too Many Requests` 或系统休眠断连；超过 `20 MiB` 的长视频会严重拖慢全库同步速度。

---

## 二、5 步流水线总览

```text
Step 1: PDF + Excel 扫描绑定   ──► manifest.json（SKU、Excel行号、QR链接、错码配置）
Step 2: 浏览器实采 (Ego Lite) ──► meta.json + raw/（微信单遍DOM / 草料SPA / 迁移追踪）
Step 3: 媒体清洗与规格提取     ──► processed.json + processed/（白底主图置顶 / GIF去重 / faststart）
Step 4: Notion 同步与大视频分流 ──► Notion总库 + notion_sync_state.json + 待传大视频队列
Step 5: 独立子智能体零信任审计 ──► audit_report.json（A0–A6 全量实库核对）
```

### 各阶段核心做法

- **Step 1（数据底座）**
  - 以 Excel 作为 SKU、主品牌、品类的权威基准（允许同 SKU 多行变体）。
  - 过滤无效的官网首页/小程序通用码；通过 `PDF_QR_ERRATA` 提前声明 **画册对调码（`swaps`）** 与 **印错码（`misprints`）**。
- **Step 2（抓取阶段，Ego Lite）**
  - **微信图文**：用单遍 DOM walker 把 `#js_content` 内的 `<table>` 与正文文本流彻底分离；`colspan=1` 节标题自动转 `heading_2`；抓取 `og:image` 封面图；自动跟随“账号已迁移”重定向（最多 2 跳）；显式区分 `deleted_article`。
  - **草料 SPA**：等待真实内容渲染，绝不把 `\u200e` 空壳缓存为 `ok`；识别企业权限锁为 `team_locked`（`原厂外链受限`）。
- **Step 3（媒体与参数）**
  - 提取 Excel `ws._images` 对应行白底实物图作为 `catalog_00`，**放在产品图集首位**，保证无码/删文/受限/错码 SKU 也不空页。
  - 全局统计 `.gif` 哈希频次，自动过滤高频装饰图与公众号关注页尾 GIF。
  - 优先从 HTML `<table>` 解析净重、毛重、外箱尺寸（回填 Notion `包装与重量`），无表格时再用 OCR 兜底。
- **Step 4（Notion 同步与大视频策略）**
  - 为 `ntn` 加上 `120s` 超时、`0.30s` 全局 API 节流锁、10 次指数退避重试，以及删旧块遇到 `archived` 的幂等跳过；长耗时命令配合 `caffeinate -i` 防休眠。
  - HTML 表格统一渲染为 Notion 原生带边框 `table` 块，且**图集排在表格之前**。
  - **大体积视频分流（`--max-video-mb 20`）**：已有 Notion 页面上已上传的 `>20 MiB` 视频**原样保留**；未上传的 `>20 MiB` 视频输出到 `_manual_large_videos/` 软链接（按 `序号_SKU_文档ID__原文件名.mp4` 命名）与 `manual_video_queue.md`，并在 Notion `QR素材状态` 列标注 **`待传大视频`** 方便筛选跟进。
- **Step 5（独立零信任审计 `A0–A6`）**
  - 在独立 `self` 子智能体中拉取 Notion 实库全量校验：`A0` 召回率、`A1` 品牌品类绑定、`A2` 托管媒体与计数一致性、`A3` 命名与去噪、`A4` 筛选字段、`A5` 跨型号/错码隔离、`A6` 原生表格完整性。

---

## 三、如何触发使用这个 Skill

当你后续拿到新的工厂产品画册（PDF + Excel）需要整理入库 Notion 时，可以直接这样对 Agent 说：

- **建新目录入库**：
  > 使用 `catalog-qr-notion-pipeline` 技能，把 `<目录PDF>` 和 `<Excel表>` 按这 5 步流水线抓取并同步到 Notion 总库，完成后跑一遍 `A0–A6` 零信任审计。
- **排查错码 / 表格炸裂 / 漏图**：
  > 按 `catalog-qr-notion-pipeline` 规范检查 Notion 实库里的表格渲染、漏图、错码隔离和 `待传大视频` 状态标注。

---

## 四、目录结构

```text
catalog-qr-notion-pipeline/
├── SKILL.md     # 给 AI Agent 读取执行的完整规范与防坑清单
└── README.md    # 给人看的流程总览、设计背景与用法说明
```
