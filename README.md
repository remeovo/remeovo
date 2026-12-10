# Echo Reme

我是一名前端开发者，平时用 TypeScript 写 Vue 和 React。最近，我把更多时间花在 AI Agent、知识检索和 Go 服务端上。我喜欢沿着一个真实问题读源码，从页面交互追到接口、状态和存储，再用最小复现和回归测试确认自己的理解。

## 我在做的项目

- **Orbit** 是一个基于 Mastra 的 AI Agent 工作台。我在同一套工作台里做 Agent 配置、技能管理、SOP 工作流和版本发布，也在打磨运行中的流式反馈和人工确认。[仓库](https://github.com/remeovo/Orbit)
- **KnowBase** 是一个从文档上传、解析和索引走到问答的知识库。我关注混合检索在部分召回失败时怎么降级，以及回答里的引用能不能回到原文。[仓库](https://github.com/remeovo/KnowBase)
- **OpenContinuity** 是一个本地优先的 Agent 记忆和任务交接工具。它探索怎样让用户决定哪些上下文值得保留，以及换一个工具时怎么接着做。[仓库](https://github.com/remeovo/open-continuity)
- **校园三维场景** 是一个用 Cocos Creator 做的可漫游校园。我用它练习场景建模、地图和交互。[仓库](https://github.com/remeovo/creator)

## 开源贡献

我参与 TDesign 的 Vue、移动端和公共样式开发。做组件改动时，我会顺着实现核对类型和 API 文档，再回到浏览器里验证交互和兼容性。

- 为移动端 Vue、小程序和 UniApp 的 Popup 增加可选最大宽度，并同步居中样式和 API 定义。[移动端 Vue](https://github.com/Tencent/tdesign-mobile-vue/pull/2414) · [小程序与 UniApp](https://github.com/Tencent/tdesign-miniprogram/pull/4742) · [公共样式](https://github.com/Tencent/tdesign-common/pull/2791) · [API](https://github.com/TDesignOteam/tdesign-api/pull/1074)
- 修复 Table 固定列在透明选中背景下透出底层内容的问题，也提交了表格选择控件和分页跳转框的无障碍修复。[固定列](https://github.com/Tencent/tdesign-common/pull/2807) · [无障碍 PR](https://github.com/Tencent/tdesign-vue-next/pull/7144)

## 最近在学

我在用 Go 写一个任务队列，研究任务怎样被领取、超时和重试，以及进程重启后怎样用预写日志和快照恢复。学到新机制时，我习惯画一张状态图，再写个小实验把正常路径和失败路径都走一遍。
