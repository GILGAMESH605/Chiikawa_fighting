# 森林大乱斗 · Forest Rumble XII

**《森林大乱斗》是一款受《吉伊卡哇》启发的非官方 2D 平台格斗游戏。你可以独自闯关，也可以和朋友共用一把键盘，互相切磋或联手讨伐巨兽。**

An unofficial 2D platform fighter inspired by *Chiikawa*. Take on the CPU, challenge a friend, or share a keyboard and fight a boss together.

最初，我看到一段乌萨奇和飞鼠的格斗视频，特别想亲手打一局。做着做着，连它们的小动作也变成了招式。乌萨奇能趴在地上扭着往前挪，飞鼠能抱住大尾巴，借力弹起来横扫。

It started with a clip of Usagi fighting Momonga. I wanted to play that match myself. Along the way, even the little mannerisms became playable moves. Usagi can wriggle along the ground, and Momonga can curl around that enormous tail and bounce into a sweep.

**7 位角色 · 5 个舞台 · 2 位首领 · 18 套连段挑战 · 108 段招式演示**  
7 fighters · 5 stages · 2 bosses · 18 combo trials · 108 move demos

[快速开始 / Play](#play) · [角色 / Fighters](#fighters) · [模式 / Modes](#modes) · [键位 / Controls](#controls) · [练习 / Training](#training) · [胜利演出 / Finishes](#finishes) · [开发 / Development](#development)

<a name="play"></a>

## 快速开始 · Quick start

用电脑浏览器打开单文件版 `ForestRumble_v12.html` 即可离线游玩。游戏界面为简体中文，下面的按键也可以直接进入对应模式。第一次点击或按键后，浏览器才会播放声音。

Open `ForestRumble_v12.html` in a desktop browser to play offline. The game UI is in Simplified Chinese. The shortcuts below let you navigate directly from character select. Click or press a key to enable audio.

| 想做什么 | What to try | 按键 / Keys |
| --- | --- | --- |
| 选择左右两位角色 | Pick the left and right fighters | `A` / `D` · `←` / `→` |
| 调整电脑难度，开始单挑 | Choose CPU difficulty and start a duel | `↑` / `↓`, `Enter` |
| 和朋友对战 | Play a local versus match | `2` |
| 两人一起讨伐粉色巨兔 | Fight the Giant Pink Rabbit together | `0` → `2` |
| 先看乌萨奇的胜利演出 | Watch Usagi’s winning round | `V` → `1` |

> **第一次玩？** 对战时，伤害百分比越高，挨打时通常飞得越远。100% 依然能打。只要还没越过场外边界，就有机会用二段跳、空中闪避或上升技能回到台上。对手只剩最后一条命时，把对方击出场外就能获胜。
>
> **First match?** Higher damage usually means more knockback. You can still win at 100%. Until you cross the outer boundary, a double jump, air dodge, or rising special can get you back onstage. Knock your opponent out of bounds on their last life to win.

<a name="fighters"></a>

## 七位角色 · Meet the fighters

以下用单人默认键位。`+` 表示按住前一个键再按后一个，招式之间的 `→` 表示依次输入。`I` 系必杀需要满能量。  
These examples use the solo layout. Hold the first key in a `+` combination, then tap the second. Between moves, `→` means “then.” Supers on `I` require a full meter.

| 角色 / Fighter | 中文 | English |
| --- | --- | --- |
| **乌萨奇**<br>Usagi | `S + J` 趴下扭着前进，再次操作或被击中才停。跳起后按 `U`，长棍喷火，带着乌萨奇飞出去。 | `S + J` starts a low, wriggling advance. Interrupt it with a fresh input. Getting hit stops it too. Press `U` in midair to ride a fire-powered staff. |
| **飞鼠**<br>Momonga | `U` 甩线把人拉近。落下时按住 `K` 滑翔，等对手出招落空，再用大尾巴拍下去。 | Reel an opponent in with `U`. Hold `K` while falling to glide, bait a whiff, then bring that enormous tail down. |
| **红团**<br>Hongtuan | `J` → `J` → `U` 接绯红三连爪。对手想从上方逃走时，用 `W + I` 飞翼升爪追击。 | Chain `J` → `J` → `U` into a three-hit claw flurry. Catch an airborne escape with the rising `W + I` super. |
| **小八**<br>Hachiware | 讨伐棒控制距离，`P` 贴身连挠。`S + U` 先用扫帚近身扫两下，第三下把旋风送出去。 | Keep opponents at the tip of the fork or use `P` for close-range claws. `S + U` sweeps twice with the broom, then sends a gust across the stage. |
| **吉伊**<br>Chiikawa | 挡招和受击能积攒勇气。地面按 `U` 丢弹跳饭团，按 `I` 叫来独眼巨人冲撞，`W + I` 召唤独角仙向上挑飞。 | Build courage by blocking or taking hits. On the ground, `U` tosses a bouncing rice ball, `I` calls in a charging cyclops, and `W + I` summons a beetle to launch opponents. |
| **栗子大叔**<br>Kurimanju | 完整打完一次必杀，进入约 12 秒的微醺状态。四种技能一起变招，`U` 的回旋披萨换成飞瓶，`S + U` 变成滚桶。 | Finish a super to enter a tipsy state for about 12 seconds. All four specials change. `U` swaps a returning pizza for a flying bottle, and `S + U` rolls a barrel. |
| **海獭师傅**<br>Rakko | 空中松开方向按 `U` 斜下冲斩，落地引雷。地面贴身用 `S + I` 使出星爆气流斩，最多十六击。 | Release the direction keys and press `U` in midair for a diagonal dive slash that calls down lightning on landing. Up close on the ground, `S + I` can land 16 hits. |

**试试同一招的两种用法。** 乌萨奇的喷火飞棍既能从场外冲回台上，也能在对手起跳时横穿半空，把人截下来。

**One move, two uses.** Usagi’s rocket staff can carry you back from offstage or cut across an opponent’s jump.

<a name="modes"></a>

## 玩法与舞台 · Modes and stages

| 选人页 / Menu | 中文 | English |
| --- | --- | --- |
| `1` / `Enter` | **人机对战** · 三档难度。可以在设置里把每人的命数调成 1 至 3 条。 | **Vs. CPU** · Pick one of three difficulty levels and set one to three stocks per fighter. |
| `2` | **双人对战** · 同键盘本地对战，可以选相同角色。 | **Local versus** · Two players on one keyboard. Mirror matches are welcome. |
| `3` | **练习场** · 满能量开局，切换陪练行为，练拆投和连段。 | **Training** · Start with full meter, change dummy behavior, and practice throw escapes and combos. |
| `4` | **招式回放** · 浏览 108 段演示，支持特写、慢放和逐帧查看。 | **Move viewer** · Study 108 demonstrations in close-up, slow motion, or frame by frame. |
| `5` | **森林挑战赛** · 选定一位角色，依次打赢另外六位。失败后可以在原关重试。 | **Forest Tour** · Take one fighter through the rest of the roster. Retry a loss without restarting the tour. |
| `6` | **三人小队** · 每队选三位不同角色，每人一命。可以换人追击，也能叫队友援护。 | **3v3 tag** · Draft three different fighters per side, each with one stock. Tag mid-combo or call an assist. |
| `7` | **无尽战** · 带着剩余命数和能量迎战下一位，每三胜选一次补给。 | **Endless** · Carry stocks and meter into the next fight. Pick a supply item every third win. |
| `8` | **舞台选择** · 按 `1` 到 `5` 选择森林原野、樱花小径、星夜海岸、黄昏食堂街或游戏厅前。 | **Stage select** · Keys `1`–`5` choose Forest Clearing, Cherry Blossom Path, Starlit Coast, Sunset Food Street, or Arcade Plaza. |
| `9` | **战绩** · 查看出场次数、最高连击和连胜纪录。按 `Enter` 回看最近一场已保存对战。 | **Records** · Review fighter usage, best combo, and win streak. Press `Enter` to replay the latest saved match. |
| `0` | **巨兽讨伐** · 单人挑战或双人合作，左右切换粉色巨兔和橡果大王。 | **Boss raids** · Go solo or team up. Use the left and right arrows to switch between the Giant Pink Rabbit and the Acorn King. |

### 讨伐粉色巨兔 · Taking on the Giant Pink Rabbit

巨兔举起拳套时，先看脚下的木轮。跳过去，绕到背后，等它收拳再出手。半血后它会狂暴，巨剑落地还会震出地波。打满失衡条，再把攒好的必杀放出来。

When the rabbit raises its gloves, watch for the wooden roller. Jump over it, get behind it, and strike as it recovers. At half health it enrages, and the sword landing sends a shockwave along the ground. Save your super for the stagger.

- **`0` → `1` / `2`**　单人 / 合作。每人三条命，队友互不造成伤害。一人出局后，另一人可以继续打。  
  In co-op, each player gets three stocks. Friendly fire is off, and the surviving player can finish the fight.
- **`0` → `3`**　拆招练习。用 `1`–`4` 分别练拳套冲锋、左右重拳、巨剑升空和月牙飞翼。空格重试，`Enter` 进入正式单人讨伐。  
  In boss practice, keys `1`–`4` isolate the glove charge, punch combination, rising sword, and crescent waves. Press `Space` to retry or `Enter` to start a solo raid.

<a name="controls"></a>

## 默认键位 · Default controls

**上方向和跳跃是两个键。** 单人按 `K` 起跳，按 `W + J` 打上挑。双人对战和合作讨伐使用同一套双人布局。  
**Up and jump are separate inputs.** In solo play, `K` jumps and `W + J` launches the opponent. Local versus and co-op raids share the two-player layout.

| 动作 / Action | 单人 / Solo | 双人 / P1 | 双人 / P2 |
| --- | --- | --- | --- |
| 移动 / Move | `A` `D` | `A` `D` | `←` `→` |
| 上方向 / Up | `W` | `W` | `↑` |
| 下方向、防御 / Down, guard | `S` | `S` | `↓` |
| 普攻 / Attack | `J` | `F` | `J` |
| 跳跃、二段跳 / Jump, double jump | `K` | `G` | `K` |
| 闪避 / Dodge | `L` | `H` | `L` |
| 技能 / Special | `U` | `R` | `U` |
| 个人绝技 / Signature move | `P` | `E` | `P` |
| 必杀 / Super | `I` | `T` | `I` |
| 抓取、拆投 / Grab, escape a throw | `O` | `Y` | `O` |
| 挑衅 / Taunt | `Q` | `Q` | `/` |
| 小队换人 / Tag | `Z` | `Z` | `,` |
| 小队援护 / Assist | `X` | `X` | `.` |

`F1` 出招表与改键 / Move list and remapping · `Esc` 暂停 / Pause · `Tab` 切换对战界面 / Toggle HUD · `M` 静音 / Mute · `F2` 帧率 / FPS

<details>
<summary><strong>防御、拆投和换人时机 · Guarding, throw escapes, and tags</strong></summary>

- **防御 / Guard**　按住下方向防御，快挨打时再按可以弹反。一直防御会消耗护盾，也会给对手靠近抓取的机会。  
  Hold down to guard. Tap it just before impact to parry. Staying in guard drains your shield and leaves you open to grabs.
- **投技 / Throws**　抓住后，朝前、朝后、向上或向下决定投法。乌萨奇、飞鼠、小八和吉伊在地面按下方向加抓取会使出专属招式。要下砸，先抓住，再按下方向。被抓时尽快按抓取键拆投。  
  After a grab, steer forward, back, up, or down to choose a throw. Usagi, Momonga, Hachiware, and Chiikawa have a special grounded down-grab. For a slam, grab first and then press down. If you get caught, quickly tap grab to break free.
- **小队 / Teams**　在地面空闲时换人，或在普攻命中后换人追击。换人冷却 4 秒，援护冷却 7 秒。替补保留各自的伤害、能量和角色状态。改键后请以组队页显示的按键为准。  
  Tag from a grounded neutral stance or after landing a normal attack. Tags take 4 seconds to recharge and assists take 7. Benched fighters retain their damage, meter, and character states. If you remap keys, check the team screen for updated bindings.

</details>

<a name="training"></a>

## 从第一套连招到逐帧复盘 · From your first combo to frame-by-frame replay

**试试乌萨奇的乌拉连环拳。** 选乌萨奇当 1P，按 `3` 进入练习场，再按 `2` 看慢速示范。按 `1` 开始挑战。贴身打出 **`J` → `J` → `I`**，在第二拳打中时接必杀。游戏会数实际命中的连击，中途让对手恢复就会断连。

**Try Usagi’s punch barrage.** Pick Usagi for P1, press `3` for training, and press `2` to watch the slow demo. Press `1` to try it yourself. Get close and enter **`J` → `J` → `I`**, triggering the super as the second punch connects. The trial counts hits. If the opponent recovers between them, the combo breaks.

| 场景 / Screen | 中文 | English |
| --- | --- | --- |
| 练习场 / Training | `[` 换自己，`]` 换陪练，`B` 切换六种陪练行为，`3` 换连段，空格复位。 | `[` changes your fighter, `]` changes your sparring partner, `B` cycles six dummy behaviors, `3` changes trials, and `Space` resets. |
| 新招演武 / Move guide | 选人页按 `P`，方向键浏览。`C` 看演示，`T` 带着同样的角色和起手距离开始练习。 | Press `P` at character select and browse with the arrows. `C` plays the demo. `T` opens training with the same fighters and starting distance. |
| 回放 / Replay | `P` 暂停，`,` 和 `.` 逐帧退进，空格切换慢放。招式演示里还可按 `C` 切换特写。 | `P` pauses, `,` and `.` step backward and forward, and `Space` toggles slow motion. In move demos, `C` toggles the close-up. |

人机、双人和小队战会在本地保留最近完成的一局。练习、挑战赛、无尽战、讨伐和胜利预览都不会覆盖这份录像。  
The game keeps your most recent completed CPU, local versus, or tag match. Training, Forest Tour, Endless, raids, and victory previews leave that replay untouched.

<a name="finishes"></a>

## 决胜一击 · The final hit

只剩最后一条命时，被打飞了也还有机会回场。确认出界后，画面才切回真正造成击飞的那一击。普通终结炸开红金色光芒，必杀终结则闪过蓝白电光。

On your last stock, the game gives you time to recover. Once the ring-out is confirmed, the camera cuts back to the hit that sent you flying. A regular finish bursts into red and gold. A super finish lights up the screen in blue and white.

乌萨奇转完棍子，背过身扭屁股。吉伊捧着一束花，越哭越厉害。海獭师傅收剑前还要把樱桃稳稳放到布丁上。战斗音乐渐弱，胜利曲接上，角色立绘从侧面冲入画面，接着响起胜者的叫声。

Usagi twirls the staff, turns around, and wiggles. Chiikawa clutches a bouquet and bursts into tears. Rakko uses the tip of the sword to set a cherry on a pudding. As the battle music fades into the victory cue, the winner’s portrait slides in with a signature voice line.

- **选人页 / Character select**　`V` 打开胜利演出，`←` `→` 切换，`1`–`7` 按上方角色表顺序直选。  
  Press `V` for the victory gallery. Cycle with `←` `→` or use `1`–`7` in roster order.
- **结算 / Results**　确认胜负后按空格跳到结算。`R` 重温终结，`Enter` 再战或继续，`Esc` 返回选人。  
  Once the result is confirmed, press `Space` to skip to the results. `R` replays the finish, `Enter` rematches or continues, and `Esc` returns to character select.

<a name="development"></a>

## 开发与构建 · Development and build

**JavaScript · Canvas 2D · Web Audio · Python 3 · Node.js**

源码版在包含 `build.py` 和 `index.html` 的目录执行下面的命令。Python 只用标准库，将脚本、样式、图集和声音打包进一个 HTML 文件。玩单文件版无需安装 Python 或 Node.js。

For the source edition, run the following in the directory containing `build.py` and `index.html`. The Python build uses only the standard library to bundle scripts, styles, sprite sheets, and audio into a standalone HTML file. Playing the built game requires neither Python nor Node.js.

```sh
python3 build.py
```

生成文件 / Output · `ForestRumble_v12.html`

<details>
<summary><strong>战斗、动画和录像是怎么工作的？ · How combat, animation, and replays work</strong></summary>

| 模块 / Files | 中文 | English |
| --- | --- | --- |
| `engine.js` · `scene.js` | 战斗每秒固定模拟 60 步。渲染时对姿势、位置和镜头做插值，实际帧率取决于设备。 | Combat runs at 60 simulation ticks per second. The renderer interpolates poses, positions, and camera movement between ticks. Display FPS varies by device. |
| `atlas.js` · `motion.js` · `ink.js` | 图集保存关键姿势，程序绘制表情、武器和动态特效。角色的耳朵、尾巴和道具能跟随动作分别变化。 | Sprite sheets supply key poses. Canvas paths and timed animation drive facial details, weapons, effects, and secondary motion. |
| `squads.js` · `raid.js` · `rabbitRaid11.js` | 小队成员各自保留状态。讨伐战单独处理首领预警、攻击阶段与失衡。 | Team members keep individual state. Raids add boss telegraphs, attack phases, and stagger windows. |
| `tape.js` · `drills.js` | 录像保存初始配置、随机种子和发生变化的游戏指令，播放时重新模拟对局。连段挑战通过实际命中事件判定。 | Replays store the initial setup, random seed, and changes in player commands. Playback runs the simulation again. Combo trials validate actual hit events. |
| `finals12.js` · `flare12.js` · `victory.js` | 记录可能致胜的命中，确认胜负后才播放特写、庆祝动作与立绘。 | The game keeps a snapshot of a potential finishing blow and waits for the result before playing the close-up, celebration, and portrait reveal. |
| `play.js` · `voices.js` | 处理输入、按键映射、声音和本地设置。角色发声时，背景音乐会自动降低音量。 | These modules handle input, remapping, audio, and local settings. Music ducks briefly during character voices. |

</details>

<details>
<summary><strong>运行测试 · Run the tests</strong></summary>

安装 Node.js 后，在源码目录用 Bash 运行全部 11 组测试。无需安装 npm 依赖。  
With Node.js installed, run all 11 test suites from the source directory in Bash. No npm packages are required.

```bash
for file in *test.cjs
do
  node "$file" || exit 1
done
```

测试覆盖战斗判定、电脑对局、连段、角色绘制、换人援护、讨伐、录像复现与胜利演出。  
The suites cover combat interactions, CPU matches, combo trials, rendering checks, tags and assists, raids, replay consistency, and victory sequences.

</details>

## 本地数据与作品说明 · Local data and credits

设置、战绩和最近一局录像保存在当前浏览器。自选语音与胜利音乐使用 IndexedDB 保存在本机。浏览器限制本地存储时，部分数据可能只在本次打开期间有效。

Settings, records, and the latest replay stay in the current browser. Custom voice clips and victory audio are stored locally in IndexedDB. If the browser restricts local storage, some data may last only for the current session.

这是一个出于个人兴趣制作的非官方、非商业同人项目，灵感来自 Nagano 的《吉伊卡哇》和同人对战短片。角色动作结合了参考画面、精灵图集和程序绘制。招式判定、伤害、连段与首领机制为本项目设计。「红团」是这个项目里给第三位角色起的名字。

This is an unofficial, noncommercial fan project inspired by Nagano’s *Chiikawa* and fan-made battle clips. The animation combines reference footage, sprite sheets, and programmatic drawing. Move timing, damage, combo rules, and boss mechanics were designed for this game. “Hongtuan” is the name used in this project.

角色、参考画面、音乐和录音归各自权利人所有。声音来自参考片段和自制拟声，小八和吉伊的部分短句分别取自 SoundboardBox 和 Soundboard.pro。第三方素材的使用与再分发许可不随本文档授予。

Characters, reference footage, music, and recordings belong to their respective rights holders. The game combines audio from reference clips with synthesized effects. Short clips for Hachiware and Chiikawa came from SoundboardBox and Soundboard.pro, respectively. This document grants no permission to reuse or redistribute third-party assets.
