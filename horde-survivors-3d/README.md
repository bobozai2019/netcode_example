
# Breakwater · Horde Survivors 3D

Windows x64 上的双人 Godot 3D 生存战。两名玩家开一间原生 Netcode TCP 房，每人用固定方位正交相机跟随自己的角色。活过前两波并击败第 5 分钟登场的 Boss。全员倒地或 Boss 活到 6:00 时本局失败。倒地者切到幸存队友的视角。

## 启动

需要 Windows x64、Python 3.11 或以上版本以及 Godot 4.6.1。在本目录运行以下命令。

```powershell
python -B launch.py --pair
```

启动脚本默认使用本项目 `addons/netcode` 随附的 Windows x64 原生插件，并导入项目内的资源。士兵模型和 CC0 许可位于 `assets/quaternius`。首次使用编辑器时，可先运行启动脚本并传入 `--prepare-only` 登记插件和导入资源，再打开 `project.godot` 并按 F5。脚本可用 `--godot-exe` 或环境变量 `NETCODE_GODOT_EXE` 指定 Godot，用 `--sdk` 安装指定的 Windows SDK。

当前随附的 Windows x64 SDK 构建为 `090b3f587fe5a5df/cbf5e42faf86fa66`。核对房主和客机版本时，读取各自项目的 [SDK 构建标识](addons/netcode/build-id.txt)。

左边窗口选 B 档、点击 **Host room**。右边使用 **Join room**，同机地址为 `127.0.0.1:43391`。局域网两台机器分别启动一个窗口，客机填写房主的 LAN 地址和房间端口。双方入房并取得角色战斗写权后自动开局。

房主在大厅的 **Play mode** 选择玩法。**Survival** 是普通六分钟生存战。**Stress test** 让双方无敌，开局分批刷怪至 1024 只，击杀后自动补刷，对局持续到玩家离开。1024 是当前压测的最高目标档。界面显示活怪数与目标，A/B/C 仍决定角色和怪物的写权。

- **WASD** 移动，武器自动瞄准并攻击。队色为青色与琥珀色。
- 贴近经验石可拾取。团队升级时选 **1**、**2** 或 **3**，也可点击选项。
- 看到橙色范围时及时离开。**F3** 显示写权数量、RTT、帧间隔 P95、远端怪物更新间隔、单帧位移和停帧比例。

| 模式 | 角色移动 | 普通怪 |
| --- | --- | --- |
| A | 房主推进两人的移动，客机发送输入 | 房主模拟 |
| B | 每位玩家推进自己的移动 | 房主模拟 |
| C | 每位玩家推进自己的移动 | 出生时按批分给两端，失联后房主收回 |

三档均由攻击者确认本地命中目标、玩家确认自己的受击。房主统一保存怪物伤害版本、死亡、掉落、经验和局末结果。Boss、冲锋精英及对局时限均由房主推进。

拾取、升级及其结果在业务队列提交前优先排队，同类拾取和命中请求继续合包。升级按玩家和轮次结算，拾取按石头结算，已排队的相同请求只保留一份。F3 同时显示业务队列长度、最老队龄、TCP/Core 待发量、快照延后计数和业务拒绝计数。拥塞时先延后新攻击，把队列空间留给已经开始的结算。持续 12 秒无法投递业务消息，或升级持续 15 秒无法确认时，房间返回大厅并显示原因。

A 档移动在提交给 SDK 前保留最新输入，最多同时等待 4 条输入的回执。客机首次校时成功后附带模拟步号，房主过滤已过期的样本。校时前按输入序号处理。普通远端危险提示如果晚到，至少留 6 步反应时间，并遵守原危险结束时间。

## 在编辑器中调整场景

| 内容 | 编辑入口 |
| --- | --- |
| 地图、障碍碰撞、边界和出生点 | [地图场景](arena/map.tscn)。成组移动 `Cover` 下的障碍时，移动碰撞和出生避障会读取各组的 `Collision` |
| 士兵、脚圈、护甲材质和简化外观 | [士兵基场景](actors/soldier.tscn)、[Tide](actors/soldier_tide.tscn) 和 [Ember](actors/soldier_ember.tscn) |
| 怪物外观、批次数量、血量、速度、半径和掉落 | [怪物模型](actors/enemy_models.tscn)、[模型批次](actors/batches.tscn) 和 [怪物类型](actors/enemy_types.tscn)。在批次节点的 MultiMesh 资源上调整实例容量 |
| 相机、灯光、菜单、战斗界面和特效模板 | [呈现场景](arena/presentation.tscn)、[界面场景](ui/interface.tscn) 和 [特效场景](effects/mesh_effect.tscn) |

### 调整玩家和怪物的网络同步

在 Godot 中打开下表的场景，选中根节点下的 **Sync**。右侧 Inspector 配置整个网络对象；底部 **Netcode 同步属性** 面板配置各字段。

| 要调整的状态 | 场景和资源 |
| --- | --- |
| 玩家移动、朝向和速度 | [motion.tscn](actors/motion.tscn) 内置的 `Fields` 资源 |
| 玩家血量和无敌截止步 | [vitals.tscn](actors/vitals.tscn) 内置的 `Fields` 资源 |
| 怪物位置、血量和攻击状态 | [enemy.tscn](actors/enemy.tscn) 引用的 [enemy_replication.tres](actors/enemy_replication.tres)，由怪物实例共用 |

**Sample Interval** 控制持权端隔几个物理帧读取属性。优先使用属性行的正数覆盖值；属性行填 `0` 时使用节点值，节点也填 `0` 时使用资源默认值。当前三个场景都继承资源默认的 `1` 帧。怪物的 `entity_id` 行显式设为 `1`，其余 12 个字段继承。要让怪物血量每 6 个物理帧采集一次，只需在怪物资源里将 `hp` 行的采集间隔设为 `6`。

**Update Interval** 以房间发送步为单位控制整个对象的普通状态发送，当前三个场景均为默认值 `1`。压力房间的基础发送步为 30 ms。怪物模板设为 `4` 时，配置了该值的一端约每 120 ms 有一次发送机会，并使用最近的采样。持权客机用自己的节点配置向房主提交，房主用自己的节点配置逐客机发送差量。采集仍按各字段的物理帧间隔执行。

当前三个模板均使用全局兴趣（**Interest → Global**）和 **Root Replication → None**。移动通过脚本字段 `position_xz` 等同步。**Object Interpolation Time** 默认 `0.15 s`，供启用 SDK 插值的字段共用。怪物画面默认由游戏按快照间隔插值；用下方的 `--netcode-smoothing` 回放可观察 SDK 插值时间对位置和朝向的影响。

1024 怪压测沿用 Global。屏幕裁剪只影响绘制，远处怪物仍可进入房主的发送候选。SDK 的空间 AOI 配置需要对象选择 **Area**，并由客机的 `NetcodeInterestArea` 订阅格子。此时区域的 `send_divisor` 参与决定房主对该客机的下行频率。怪物使用普通 `Node` 保存 `position_xz`，在 Area 对照场应将它设为 `spatial_position_property`。C 档的测试还应核对客机持权怪物出区、重入和交权时的状态。[压力场景统计口径与验证入口](../task/horde-survivors-3d/1024怪压力场景卡顿交接.md#复现和验收)

核对编辑器配置时，在本目录运行 `python -B launch.py --prepare-only`，打开上述场景并检查 Sync 与属性行。核对双端表现时，运行 `python -B launch.py --pair`，选 C 档并按 **F3** 查看远端怪物更新间隔。该指标还受状态变化和网络投递影响。

## 复现

```powershell
python -B benchmark/run.py --cases rules --delay 0 64 --label combat
python -B benchmark/run.py --skip-prepare --cases before after --modes C --label handoff
python -B benchmark/run.py --skip-prepare --cases win down timeout natural --label outcomes
python -B benchmark/run.py --skip-prepare --cases capacity --modes A B C --sizes 128 256 512 1024 --scenes split merge burst --windowed --label matrix
```

回放从真实 TCP 入口双进程运行。验证器将 JSON、逐帧 CSV、TCP 流计数和日志写入示例仓的 `out/horde-survivors-3d/<label>/`。`--delay` 配置 relay 附加的总 RTT，实际 RTT 以客机 SDK 采样为准。`--windowed --simple` 保留显示并减少渲染开销。无窗口运行测量逻辑层。`--capture <局内模拟步>` 可与 `--windowed` 一起保存画面。

下面的命令在 C 档 1024 怪回放中，将客机下行在 relay 连通后第 6 到第 12 秒限至 8 KiB/s，随后恢复常速。传入 `--scenes burst` 可复跑爆发战斗。摘要包含业务队列峰值与队龄、快照延后计数、写入确认合并计数和双方账本校验。

```powershell
python -B benchmark/run.py --skip-prepare --cases capacity --modes C --sizes 1024 --warmup 6 --seconds 7 --delay 40 --slow-downlink-kib 8 --slow-downlink-window 6 12 --label queue-recovery
```

远端怪物默认按快照间隔插值。复查画面顿感时，可用 `--raw-enemies` 对照直接绘制，或用 `--netcode-smoothing` 测量 SDK 的 `smooth_properties`。原生模式将平滑配置应用到怪物位置和方向，两端使用相同参数。回放加 `--debug` 会自动打开游戏内诊断栏。每次使用独立的输出标签。

分机容量回放使用相同的 Godot、SDK 和项目文件。下面的 IPv4 是示例，运行时填两台机器的实际 LAN 地址。房主先启动，客机随后连接。协调端口为 TCP 43400，游戏 relay 为 TCP 43401。

```powershell
# 房主机器
python -B benchmark/lan.py host --bind 192.168.3.10 --peer 192.168.3.20 --label first-host

# 客机机器
python -B benchmark/lan.py guest --connect 192.168.3.10 --label first-host
```

默认运行 A/B/C、四档密度和三种场景，每格预热 10 秒、采样 30 秒、重复三次。用 `--sizes 128 --delay 40` 可单跑附加延迟组，按客机实测总 RTT 调整 `--delay`。交换主客后用新标签复跑。房主本地归档机器配置、双端逐帧文件、游戏 TCP 流量和对账结果。仅用于协调器复查的同机回放标为 `loopback-smoke`。

把两轮房主输出放到同一处后，用以下命令生成对照表。传入第二个目录时，脚本核对两台 Windows 安装的标识、构建和交换后的角色，并列出两轮覆盖的共同用例与单侧用例数量。容量表保留短测结果。某档至少三轮独立回放均达预算、每轮预热至少 10 秒并采样至少 30 秒时，才列入重复达标档。

```powershell
python -B benchmark/report_lan.py ../out/horde-survivors-3d/lan-first-host-host ../out/horde-survivors-3d/lan-swapped-host
```

### 上行限速拾取回放

在 `horde-survivors-3d` 目录执行以下命令。两端使用 C 档压力模式并持续推进 1024 怪，夹具关闭自动攻击，在客机脚下放置 240 颗经验石，并丢弃客机收到的第一份升级回执。relay 从连接后的第 6 至 12 秒仅限制客机到房主方向，附加 40 ms RTT。

```powershell
python -B benchmark/run.py --cases pickup-queue --modes C --sizes 1024 --delay 40 --slow-uplink-kib 8 --slow-uplink-window 6 12 --label pickup-uplink
```

双端 JSON 以各自的单调时钟记录实际放置时刻 `stones_placed_at_ms`，以及从放置到首颗和全部收齐的 `first_pickup_ms` 和 `all_pickups_ms`。同一份报告含升级确认时延、队列峰值和结算记录。`tcp.json` 分别报告两条方向的限速转发量。比较无上行限速的基线时，省略两个 `--slow-uplink` 参数并更换输出标签。

- [任务与验收](../task/horde-survivors-3d/执行状态.md)
- [士兵来源与许可](assets/sources.json)
