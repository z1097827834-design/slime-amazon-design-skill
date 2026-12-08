# 生产交接单

- Run: `B0HR1JGKMX-美国站-主图Aplus-20261208`
- Selected style: **A**（A+B 组合；B 用于安装位与 A+ 安装模块）
- 范围：主图 1:1 ×7 + 4:5 ×7；Premium A+ 7 模块 / 桌面端 10 张 / 移动端 0
- 状态：可进入 `production_plan.json` 编制与正式出图
- 上游文件：`production_context_pack.md`、`01_product_truth.md`、`03_product_detail_locks.md`、`我的产品信息与卖点优先级.md`、`竞品卖点与展示逻辑整理.md`、`visual_preference_profile.json`、`reference_fidelity_lock.json`
- 出图位命名规则（由 derive 脚本强制）：
  - 1:1 主图 → `main_1x1/*.png`，raw 在 `raw_generated/`
  - 4:5 主图 → `main_portrait/*.png`
  - A+ 桌面端 → `a_plus_premium_desktop/*.png`，目标 `1464x600`
- 目标尺寸：1:1 = 2000×2000；4:5 = 1600×2000；A+ desktop = `1464×600`（固定）
