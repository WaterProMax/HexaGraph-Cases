# HexaGraph 案例项目

《软件工程与项目实践》B1 组 · [HexaGraph 平台](https://github.com/WaterProMax/HexaGraph) · [预答辩与工程笔记](https://github.com/WaterProMax/HexaGraph#送审) · [个人记账小程序演示](https://github.com/WaterProMax/HexaGraph/blob/main/送审/HexaGraph-演示视频.mp4)

这里收录了用 HexaGraph 开发的四个应用。每个目录都附有原始需求或需求摘要、可运行的源码、自动化测试与验收材料。复查这些交付结果无需部署平台或配置模型密钥。

| 案例 | 可以实际验证的功能 | 源码与证据 | 任务 | 测试通过 |
| --- | --- | --- | ---: | ---: |
| [个人记账小程序](ledger-miniapp/) | 录入支出与收入，查看结余，编辑记录后核对汇总与本地恢复 | [源码](ledger-miniapp/app/) · [任务计划](ledger-miniapp/plan.json) · [验收摘要](ledger-miniapp/acceptance-summary.json) | 82 | 569 / 569 |
| [光幕剧场](lumen/) | 选择场次、锁定座位、模拟出票，退票后再次购买 | [源码](lumen/app/) · [浏览器验收](lumen/lumen.browser.json) | 12 | 56 / 56 |
| [折光群岛](prism/) | 旋转镜面、点亮灯塔，通关后继续挑战并保留存档 | [源码](prism/app/) · [浏览器验收](prism/prism.browser.json) | 7 | 98 / 98 |
| [余温工坊](ember/) | 预留原料、取消订单、称重入库，按批次查询库存流水 | [源码](ember/app/) · [浏览器验收](ember/ember.browser.json) | 6 | 32 / 32 |
| **合计** | | | **107** | **755 / 755** |

任务数来自各项目交付记录。自动测试在独立副本中用 Node.js 24.24.0 复测，0 失败、0 跳过。小程序测试覆盖本地逻辑及模拟环境，真机体验与部分性能指标仍待实测。

| [光幕剧场 · 电子票](lumen/screenshots/) | [折光群岛 · 分光关卡](prism/screenshots/) | [余温工坊 · 库存流水](ember/screenshots/) |
| --- | --- | --- |
| [![模拟购票后生成的电子票](lumen/screenshots/desktop-04-ticket.png)](lumen/screenshots/) | [![旋转镜面改变光束方向](prism/screenshots/desktop-split.png)](prism/screenshots/) | [![原料余量与批次流水](ember/screenshots/desktop-06-stock-ledger.png)](ember/screenshots/) |

## 本地运行

```bash
git clone https://github.com/WaterProMax/HexaGraph-Cases.git
cd HexaGraph-Cases
```

**个人记账小程序**　用微信开发者工具导入 `ledger-miniapp/app`。公开副本使用通用测试标识，请选择开发者工具支持的测试模式或自己的测试 AppID。推荐先记一笔支出，再增加收入，检查明细与当月结余是否同步变化。

**三个 Web 应用**　使用 Node.js 18 或更高版本。以光幕剧场为例，在仓库根目录运行下列命令。另两个项目把 `lumen` 换成 `prism` 或 `ember` 即可，无需安装额外依赖。

```bash
cd lumen/app
node server.js
```

打开 [http://127.0.0.1:3000/](http://127.0.0.1:3000/)。请逐个启动，按 Ctrl+C 停止当前服务。

## 复测与验收

在每个项目的 `app` 目录中运行对应命令。

| 项目 | 命令 |
| --- | --- |
| 个人记账小程序 | `node --test --test-concurrency=1` |
| 光幕剧场、折光群岛、余温工坊 | `node --test --test-concurrency=1 tests/*.test.js` |

浏览器验收套件和界面截图来自原交付过程，可与各目录中的需求和测试逐项对照。

- **记账**　从[需求](ledger-miniapp/ledger-spec.md)追到[任务状态记录](ledger-miniapp/task-state-events.json)，查看 W8-10 如何从等待依赖进入复验，再核对[仍需真机验证的项目](ledger-miniapp/acceptance-checklist.md)。
- **售票**　[订单一致性测试](lumen/app/tests/consistency.test.js)检查重复退掉旧订单时，座位能否继续归新订单所有。
- **解谜**　[交付测试](prism/app/tests/delivery.test.js)和[通关画面](prism/screenshots/desktop-ending.png)分别展示功能检查与实际结果。交付时在桌面和模拟触屏环境中均完成 12 关、获得 36 星。
- **库存**　[并发测试](ember/app/tests/e2e.test.js)同时提交 10 单，库存只够 5 单时，必须恰好有 5 单创建成功，其余请求因原料不足被拒绝。

## 来源与范围

四个案例取自[平台原始归档](https://github.com/WaterProMax/HexaGraph/tree/9fa316164df056a40119aa7b500366b8dfa75c40/docs/evidence/delivery-cases)。本仓库保留交付的应用代码、测试、需求和公开验收材料，调整了导读和运行路径。

开发期间，HexaGraph 调度开发、测试和评审角色，团队与外部智能体参与了规则修订、预算调整、故障处理和复核。部分修复在独立分支完成。记账项目采用较早版本的执行协议。原始运行数据库、个人数据和私有配置未随案例发布。
