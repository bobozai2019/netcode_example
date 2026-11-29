# 示例仓工作约定

实施任何改动前，必须在当前任务说明或对话中确认主责层、预计修改的源码或资源、涉及的其他层及验证入口。跨层改动逐项划分职责，定位变化时先更新判断。本地双仓工作区可查阅同级框架仓的 `docs/decisions/engine-boundary.md`。[架构归属与实例](https://github.com/bobozai2019/photon_fusion_copy/blob/main/docs/decisions/engine-boundary.md#改动前确认归属)

玩法规则、游戏场景和具体同步参数在本仓维护。通用同步与会话规则归框架 Core，引擎节点及编辑器行为归框架 Platform，TCP 或 Direct 的连接收发归传输驱动。示例随附的 SDK 从对应源码构建后更新。
