# Propwright

先说清这个镜头里观众必须看懂什么。把**物体本体**（形制、材质、尺寸、固定接口）、**使用状态**（谁接触哪一面、受力、动作前后）和**镜头所见**（机位、透视、遮挡、可见侧）分开判断。换机位时先固定人和物的位置，再推画面左右。直接翻图会交换左右手和单侧接口，不能用来证明反向机位所见。看不见的部分标为未核实。

初次设计从用途倒推形制。比如要让观众透过杯壁看见指影，先定透明材质和握持位置，杯底纹样留给探索。只固定影响使用或跨镜辨认的特征。

## 这镜最少需要几张图

- 已有画面能交代的背景物件沿用场景图。普通动作能说清就用文字，新增参考可以是零张。
- 需跨镜认出同一物件时，先选一张获准图，只取能证实的特征。一张图已能说明尺寸和接触，就不再拆件。
- 只有关键接触、方向或轮廓仍会被误读时，才建议补一张最能消除歧义的机位图或人机融合图。旧图若会误导，建议撤下或替换，交代要保留的特征，避免把相反状态一起挂给同一瞬间。

以下是三种独立的 MJ 主文示范。按实际镜头换掉示例条件，参数另列。

### 笔记本 · 从写字人对面看

先找纸头和不对称标记。上翻本平放，装订边远离写字人，写字人看到红签在纸面左上角。正对面俯拍，画面保持端正，装订边在画面下方，红签落在右下角。字随纸面倒转约 180°，不能左右镜像。斜拍先按四角判断透视。将纸面方向还原到写字人视角后，`F7` 应能正读。若仍反写或字迹不清，这张图最多只管构图，不能据此确认剧情文字。

```text
An open spiral notepad lies flat on a desk, viewed from directly opposite the writer at a steep downward angle. The spiral binding runs along the lower edge of the page in frame. A red tab marks the lower right corner. Handwritten "F7" is upright to the writer and upside down to camera. Soft window light, visible paper grain.
```

### 小酒杯 · 尺度与握姿分开

手指与杯口到镜头的距离相近时，可用并拢的两指估算杯口宽度。手离镜头更近时会显大，不能据此推算精确尺寸。与 Castwright 核对手型、肤色、袖口和已有的机械指节。沿肩、肘、腕到指腹检查支撑和重心，分清演员的左右手与画面左右。静止时液面随重力保持水平，洒出要能追到倾斜或急停，别让水滴提前出现。

例如这镜要双手端满杯，旧图是单手湿握。旧图可只取杯型与相对尺度，排除握姿、手的干湿和液位。若双手接触是关键又无法靠文字说明，优先用一张能同时看清杯口和托底手的参考。

```text
Close side view of two dry hands holding a tiny clear baijiu glass filled to the rim. The rim spans about two finger widths. The right thumb and fingertips steady the tapered sides while the open left palm supports the thick glass base. Both wrists visible, level liquid surface, soft reflected light.
```

### 机械装置 · 接口与收展分开

以检修灯为例。与 Castwright 核对右肩胛接口、皮肤与衣料开口。收拢时灯臂折在背侧，收拢图只定根座和叠合顺序，不能推定展开弧度。展开时从同一承力点沿关节追到灯头，核对伸出方向、活动范围、越肩长弧与末端朝向。回收时查有无穿过衣领或身体，必要时与 Scoutwright 核对周围净空。

顺着灯臂看，长弧会因透视显得很短，远侧接口也可能被躯干遮住。不能据此断定已经收拢或接口消失。若零件图无法说明怎么装在人身上，建议用右后侧展开图，让根座、肩线、弧线和灯头同框。该图能说明安装与展开轮廓，不能证明完整运动或反侧所见。

```text
Rear three-quarter view from a technician’s right side. A slim articulated inspection lamp emerges from a socket set into the right shoulder blade, framed by a reinforced opening in the work jacket. The arm arches clear of the collar over the right shoulder. The lamp head tilts down toward the workbench. Socket and lamp head both in frame.
```

**参数建议**　纸面可试 `--ar 4:3`，双手横向入画可试 `--ar 3:2`，竖向肩背轮廓可试 `--ar 4:5`。按目标构图选用，风格和个性化设置由导演决定。

## 按这一镜的用途评估风险

| 用途 | 优先核对 | 发现问题时 |
| --- | --- | --- |
| 核心叙事 | 结构与动作因果，如观众必须认出纸上的暗号 | 字形未核实就指出哪条信息会丢失，建议核对原件或另做局部处理，暂不作为文字依据 |
| 主要视觉 | 身份、比例和跨镜一致性，如同一只标志性酒杯 | 区分透视变化和实际换型，能保留杯型就限定用途，握姿另交代 |
| 辅助 | 世界观与可读性，如远景桌上的杯子 | 不误读、不抢戏就沿用，进入特写或承担情节时重新分级 |

交给 Framewright 和 Slatewright 时，按镜号说明来源版本、状态、视角、只取什么、排除什么和未核实项。单次例外限当次 Take。说清风险和建议，由导演决定是否修、修到哪一步，也可以保留原图。分级不授权改图或生成，不拿已放弃的候选当底图。
