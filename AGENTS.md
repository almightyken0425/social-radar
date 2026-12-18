# SocialRadar 產品規則

- 本 repo 是 SocialRadar 的 Product git
- 產品為跨社群平台巡邏分類推播機器人
- 首個平台為 Threads，監測目的見 `no1_product_initiation/no1_product_definition.md`

## 多層 git 結構

- Product git 承載提案與規劃層
- Spec git 位於 `no3_product_specs/no1_content_monitor/`
- Impl git 位於 `no5_product_development/no1_content_monitor/`
- Design、Quality、Release git 皆不建立，profile 為 app_basic
- 依公司 `company-impact` 核對模組配對，來源為 `~/Doc/ai-company/company_control/data/products/products_registry.md`。

---

## 目錄責任

- `no1_product_initiation/`
  - 承載產品定義
- `no2_product_planning/`
  - 承載需求層與 Product Map
  - 目前為 placeholder，需求尚未正式寫入
- `no3_product_specs/`
  - 承載獨立 Module Spec git
- `no5_product_development/`
  - 承載獨立 Module Impl git

---

## 原生工作規則

- 任何改動先使用 `product-scope`
- Markdown 改動使用 `doc-markdown`
- Spec 文件改動先使用 `code-spec`
- 跨層改動使用同名 feat branch
- 配對 commit 使用相同 subject 與 body
- 上游需求與 Product Map 目前未建
- 不得假設上游對應已存在

---

## 歷史脈絡

- 本產品源起於 SuSuGiGi 的 Threads 成長監控需求
- 判斷為跨產品共用能力，獨立註冊為產品
- 現行層編號自 2026-07-21 生效

---

## 相容與漂移控制

- `AGENTS.md` 是本目錄的規則真相
- `CLAUDE.md` 只保留 Claude Code 入口
- 產品規則不得複製回相容入口
- 漂移檢查確認相容入口只含導向規則

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
