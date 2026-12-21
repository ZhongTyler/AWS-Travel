# Travel · 旅行工作流

ZhongTyler 的原创内容采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)。第 2 条排除 Anthropic 等指定主体。独立用户为自身目的使用时可自行选择工具。第三方内容保留各自许可，旧版本按随附许可使用。


[English](https://github.com/ZhongTyler/AWS-Travel/blob/main/README.en.md)

## 独立使用与相关模块

本仓是 Travel 的独立发布内容。按下方业务入口开始，实际环境要求见模块文档与 [module.json](https://github.com/ZhongTyler/AWS-Travel/blob/main/module.json)。AWS 与 meta 可以按需要提供跨模块协作和宿主治理，当前用户授权与已有宿主规则保持权威。

模块相关能力、数据交接和安装审阅见 [协作说明](https://github.com/ZhongTyler/AWS-Travel/blob/main/docs/module-cooperation.md)。只读取本次任务需要的入口，用户项目、账号、资料和工具运行环境按各业务文档放在包外。

以下管理命令用于独立 Git 仓。业务工作流导出副本沿下方 Node.js 快速开始操作。

```text
python .module/module_manager.py verify
python .module/module_manager.py related
python .module/module_manager.py audit --target <workspace> --modules <related-id>
python .module/module_manager.py fetch --target <workspace> --modules <related-id> --apply
```

先审阅已有同类模块、输入输出和数据归属，再按实际需要执行获取。已有同版本模块通过身份与库存核对后复用，具体业务接线沿协作说明决定。

<!-- module-panorama:start -->
```mermaid
flowchart LR
    knowledge["Knowledge"]
    meta["Meta"]
    research["Research"]
    skills["Skills"]
    travel["Travel"]
    travel -.-> knowledge
    travel -.-> meta
    travel -.-> research
    travel -.-> skills
```

虚线表示可选协作。具体用途与接口见 module.json 和协作说明。 / Dashed edges indicate optional cooperation. See module.json and the cooperation guide.
<!-- module-panorama:end -->

本目录是一套独立的旅行工作流，包含方法、工具、模板和测试，不包含旅行事实、订单或个人账号。通用工作流在本仓维护和发布，安装到使用者的 `modules/travel/`。不再维护同级 `released/` 副本；安装后的包可独立运行，不依赖原作者目录、meta、Knowledge 或游戏包。

## 开始使用

需要 Node.js 22+。按[快速开始](运行/快速开始.md)创建旅行，再让模型读取[协作约定](AGENTS.md)和[任务入口](SKILL.md)。核心工具不需要安装 npm 依赖，也不需要小红书账号或服务器。

```sh
node scripts/travel.mjs doctor
node scripts/travel.mjs init --project "./my-trip" --title "我的旅行" --start 2027-05-01 --end 2027-05-03
node scripts/travel.mjs build --project "./my-trip"
```

打开 `my-trip/build/index.html` 阅读。已有旅行沿用自己的事实源，不能用初始化命令覆盖。

网页以每天的项目和地图为主，时间线、餐饮、住宿、核对收在当天工具；天气、订单、餐厅、购物、指南、Wiki与手册在顶部直接进入，手机可横向滚动。项目正文与手册共用，临时选点只留在当前浏览器会话，不会改动正式行程。

## 独立试用与 AgentWorkSpace 接入

在发布仓运行 `python scripts/workspace.py init --target <workspace> --mode compatible --packages travel` 预览，加 `--apply` 安装。新建完整工作区可省略 `--mode compatible`，由安装器同时安装 meta。已有工作区先执行 `audit --target <workspace> --needs travel`，让 Agent 审阅同类旅行模块、事实归属和输入输出；安装器不会自动合并或迁移旅行。

旅行项目放在包外，例如 `<workspace>/trips/my-trip`。从工作区根运行：

```sh
node modules/travel/scripts/make-demo.mjs --project ./trips/demo
node modules/travel/scripts/travel.mjs build --project ./trips/demo
node modules/travel/scripts/travel.mjs validate --project ./trips/demo
```

打开 `trips/demo/build/index.html`。这是完全虚构的两天样例，不是已验证的景点、路线、预订或天气。`init` 可创建自己的空旅行；不要覆盖已有项目。核心 CLI 无 npm 运行依赖，小红书采集、Playwright 浏览器验收和服务器部署都可选。内置 Skills 由 Agent 按需读取，不自动注册或启用；无需安装 Skills package。

## 按任务查阅

品质复现先读[品质复现与验收](运行/品质复现与验收.md)和完整[设计skill](skills/travel-presentation/SKILL.md)。中文正文按[文案审校](运行/旅行文案审校.md)执行Humanizer。`quality --project`只提供覆盖与编辑线索，不替代语义、视觉和人工判断。

| 阶段 | 入口 | 何时结束 |
|---|---|---|
| 明确需求、研究与比较 | [需求](流程/01-需求与研究范围.md) → [收集消化](流程/02-双轨收集与提取消化.md) → [主题分析](流程/03-主题知识与综合分析.md) | 有证据支持可行方案，剩余缺口及影响明确 |
| 做出每天的安排 | [逐日路线](流程/04-逐日安排与路线.md)、[餐饮预算](流程/05-餐饮咖啡采购与预算.md)、[订单天气](流程/06-订单待办天气与出发.md) | 固定安排衔接，体验、餐食和返程可执行 |
| 生成阅读与执行页面 | [网站](流程/07-网站与信息呈现.md)、[手册](流程/08-旅行手册与素材.md) | 样章认可后扩展；展示不另写一份事实 |
| 变更、交付和复盘 | [同步验证](流程/09-同步验证与发布.md) | 受影响消费者已更新，验证及限制可复核 |

字段和事实归属见[数据合同](运行/数据合同.md)，操作见[命令参考](运行/命令参考.md)。全模块的分层呈现与截图审阅见[视觉层级与全量巡检](运行/视觉层级与全量巡检.md)。地图、天气、采集等能力按需加载，不要求每次通读所有章节。已知能力与未验证范围见[实施状态](运行/实施状态.md)。

自定义页面按[前端分工](运行/前端设计与内容分工.md)交付设计规范、机器组件合同和少量状态样例。可选 `frontend-build/check/audit` 检查字段映射、内容限制、构建新鲜度，以及数据变化后的空态和多屏宽表现；不绑定模型，也不强制迁移既有旅行。

订单、价格与手册的共同事实按[语义防漂移](运行/语义防漂移.md)引用，`semantic-audit` 给出错误与定域复查线索。关键建议按[结论级溯源](运行/结论级溯源.md)绑定具体来源、范围和日期，`claims-audit` 检查接线与到期；可直接阅读的 Markdown Wiki 和网页同源生成。

检查可复用性时按[陌生工作区验收](运行/陌生工作区验收.md)，用 acceptance-prepare 创建只含分发包和新需求的目录，再独立走完研究、规划、网站和实际阅读。工程检查、独立 Agent 试用、真人验收分别报告。

## 目录边界

```text
workflow/
  流程/ 运行/                 方法与按需能力
  scripts/ web/ schemas/      工具、基础网页和合同
  skills/ 模板/ examples/ tests/
```

旅行项目、个人偏好、账号工具和归档由使用者在包外单独存放，通过命令中的 `--project` 指定项目。包内没有默认旅行或个人档案。

```text
workspace/
  workflow/                  独立工作流
  trips/my-trip/             每趟旅行各自存事实、研究和产物
  private/                   私有偏好、凭据与账号工具
```

偏好只有在使用者指定后才读取；本次旅行要求优先于历史偏好。如何引用和覆盖见[偏好模板](模板/偏好记录.md)。已有目的地、工具运行目录和旧兼容入口留在本地，不属于通用包。

## 验证与分发

```sh
node scripts/travel.mjs package-check
node --test tests/*.test.mjs
node scripts/travel.mjs release
node scripts/travel.mjs release --apply
node scripts/travel.mjs verify-package --root "./released"
node scripts/travel.mjs pack --out "../travel-workflow-export"
node scripts/travel.mjs verify-package --root "../travel-workflow-export"
```

`release` 可按需生成带 MANIFEST 的独立副本，默认输出包内 `released/`；这只是导出功能，不是来源仓的正式维护目录。不要直接公开整个宿主工作区：它可能包含私有旅行和账号资料。`pack` 和 `release` 只读取公开白名单。复制出的工作流可独立运行；旅行离线网页仍是私人文件。发布许可、素材权利和服务器边界见[分发与隐私](运行/发布与隐私.md)。正式发布在本仓完成库存、运行验证、Git tag 和附件发布，AWS 更新引用；`pack` / `release` 仅用于按需导出，不维护第二份发布源。源码采用 MITNC-1.0，第三方内容保留各自条款，见 [许可与内容边界](LICENSE-NOTICE.md)。创建私人旅行、公开发布工作流与部署网站是不同授权。
