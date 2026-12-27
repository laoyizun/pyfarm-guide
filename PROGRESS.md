# 编程农场 · 项目进度交接（PROGRESS）

> 读者：老师 + 新接手 Agent。开工只读本文 + 目标文件，不要整仓扫描。
> 基准：`origin/main`，核实时间 2026-12-27。

## 1. 项目概况

- 仓库：`laoyizun/pyfarm-guide`（GitHub）
- 线上：https://laoyizun.github.io/pyfarm-guide/index.html
- 主分支：`main`
- 最新 commit：`242e885`（`fix(首页): howto 矿场链路改为真实 8 章顺序`）
- 核实方式：`git fetch origin main` 后看 `git log --oneline -1 origin/main`。本文只写 `origin/main` 上已推送的内容，不包含任何未推送分支。
- 本仓库是浅克隆（`git rev-parse --is-shallow-repository` 返回 `true`，历史只有 1 条），**不能靠 `git log` 回看旧提交**，项目进度以本文和文件现状为准。

## 2. 已完成（已上线并推送）

- 阶段 S1–S7 全部有页面、答案、首页入口。
- 特殊订单 1–6 页面与首页入口齐全；答案缺特殊订单 5（向日葵）。
- 矿场订单 1–8 页面、答案、首页入口齐全；9–12 只有设计稿。
- S4 已拆成订单 1 / 订单 2，字典内容整体移到特殊订单 6（`stage-4.html` 只有两个 order-tag；答案 S4 开头写明「订单 2 不许用字典、函数、列表」）。
- 特殊订单 6 字典页已上线（`special-dict.html`，4 张知识卡）。
- S6 迷宫图已上线（`docs/images/s6-maze-wallfollow.svg`，`stage-6.html` 已引用）。
- 首页矿场 1–8 入口、howto 矿场链路已修正并推送（`242e885`）。
- `docs/` 与 `编程农场指导手册/` 的 23 个 HTML 目前逐字一致（`cmp` 全部通过）；手册目录另有 `DEPLOY.md`、`deploy.sh`、`README.md` 三个文件，不要反向同步进 `docs/`。

### 阶段进度

| 阶段 | 主题 | 页面 | 答案 | 首页入口 |
|---|---|---|---|---|
| S1 | 让无人机活着 | ✅ | ✅ | ✅ |
| S2 | 算一算再种田 | ✅ | ✅ | ✅ |
| S3 | 把数据存起来 | ✅ | ✅ | ✅ |
| S4 | 混种与伴生（订单 1/2） | ✅ | ✅ | ✅ |
| S5 | 排序算法 | ✅ | ✅ | ✅ |
| S6 | 走进迷宫（含迷宫图） | ✅ | ✅ | ✅ |
| S7 | 巨型农场 · 多无人机 | ✅ | ✅ | ✅ |

### 特殊订单进度

| 订单 | 主题 | 页面 | 答案 | 首页入口 |
|---|---|---|---|---|
| 特殊 1 | 大南瓜 | ✅ | ✅ | ✅ |
| 特殊 2 | goto(x, y) | ✅ | ✅ | ✅ |
| 特殊 3 | 更快的迷宫（BFS/DFS） | ✅ | ✅ | ✅ |
| 特殊 4 | 恐龙帽 | ✅ | ✅ | ✅ |
| 特殊 5 | 向日葵能量机 | ✅ | ❌ 缺 | ✅ |
| 特殊 6 | 字典 | ✅ | ✅ | ✅ |

### 矿场进度

| 矿场 | 主题 | 页面 | 答案 | 首页入口 |
|---|---|---|---|---|
| 1 | 采矿入门 | ✅ | ✅ | ✅ |
| 2 | 水稻梯田 | ✅ | ✅ | ✅ |
| 3 | 煤炭与跳转 | ✅ | ✅ | ✅ |
| 4 | 铁矿与探查 | ✅ | ✅ | ✅ |
| 5 | 竹子 | ✅ | ✅ | ✅ |
| 6 | 特殊土壤与石化南瓜 | ✅ | ✅ | ✅ |
| 7 | 石英 | ✅ | ✅ | ✅ |
| 8 | 蘑菇 | ✅ | ✅ | ✅ |
| 9 | 炸药与爆破钻头 | ❌ | ❌ | ❌ |
| 10 | 藏宝图 | ❌ | ❌ | ❌ |
| 11 | 金字塔与彩色地块 | ❌ | ❌ | ❌ |
| 12 | 地下排行榜 | ❌ | ❌ | ❌ |

## 3. 待办 / 未做

1. **矿场 9–12 页面未建**：设计稿 `编程矿场订单设计.md` 第 236–294 行有完整订单设计（炸药 / 藏宝图 / 金字塔 / 排行榜），但没有 HTML、没有答案、没有首页入口。
2. **特殊订单 5 答案缺失**：页面 `docs/special-sunflower.html` 有 5 张知识卡和订单 1/2；`编程农场阶段答案.md` 从 `## 特殊订单 4`（1738 行）直接跳到 `## 特殊订单 6`（1994 行），中间没有特殊 5。
3. **首页「全站地图」表已过时**：`docs/index.html` 第 331–334 行只列矿场 1–4，且描述与真实章节不符（例如「矿场 2」写成煤/铁/炸药，实际 `mine-2` 是水稻梯田）；特殊 1–3 也没进表。`242e885` 只修了 howto 链路（第 21–22 行），这张表没动。
4. **旧交接信息已过时**：团队知识里「mine 5–8 缺答案与首页入口」「手册缺 mine-8」的说法，2026-12-27 核实已不成立——答案在 1368 行起，入口在 `index.html` 183–226 行，手册与 docs 一致。不要再照抄旧结论。
5. **知识卡张数口径不一致**：团队规范写「每章 3 张」，实际页面是 3–6 张（stage-1=3、stage-2=5、stage-3=6、stage-4=3、mine-1=6）。改页面前先按现有页面，不要为凑 3 张删内容；新口径待老师拍板。

## 4. 关键文件地图

| 路径 | 作用 | 现状 |
|---|---|---|
| `docs/` | GitHub Pages 发布源（指向 `/docs`） | 23 个 HTML + `css/farm.css` + `js/main.js` + `images/` |
| `编程农场指导手册/` | 发布用同步副本 | 与 `docs/` 逐字一致；多 `DEPLOY.md` / `deploy.sh` / `README.md` |
| `编程农场阶段答案.md` | 老师用答案 | 2296 行；覆盖 S1–S7、特殊 1/2/3/4/6、矿场 1–8；缺特殊 5 |
| `编程矿场订单设计.md` | 矿场 12 章设计稿 | 309 行；第 9–12 章只有设计，未落页面 |
| `docs/js/main.js` | 前端公共脚本 | 151 行；复制按钮 + localStorage 进度（`data-key`、`data-stage-card`、`data-key-prefix`、`data-total`） |
| `docs/index.html` | 总览页 | 394 行；TOC、进度联动、全站地图表（表待修，见待办 3） |

答案文件的结构：每个阶段/订单一个 `##` 标题，代码块紧跟「依据 / 评分要点 / 常见错误 / 换需求测试」等小节。新增答案照这个结构补，不要另起文件。

## 5. 红线与验证

### 内容红线

- **订单三步阶梯**：订单 1 只用已讲概念、照着做跑通；订单 2 把算法拆成几个独立小练习；订单 3 综合且不给骨架。
- **骨架**：8–9 个空，只挖本订单的新知识点；种地、移动、打印这类常规操作保持完整代码，不许把核心逻辑给全、琐碎操作挖空。每个空旁边写提示注释。
- **同步**：改 `docs/` 必须同步 `编程农场指导手册/`，两份逐字一致。
- **样式**：复用现有 CSS，不新增类名；所有 `<details>` 默认折叠，不得出现 `open`。
- **样例输出**按游戏真实格式：`print` 用空格连接参数，tuple 显示 `(a,b)`，dict 显示 `{"k":v}`（此格式本身待核），Entity 显示 `Entities.Carrot`。
- **机制**：没核准的机制不写进页面；只有单一来源时标「单源，未实测」，并给教师提示。
- **流程**：写完页面不自调浏览器，交老师看；本 Agent 不 push，发布管理员推。
- **API 硬事实**：没有 `d.items()`、`sum()`、`list.index()` / `sort()` / `count()`；列表方法只有 `append` / `insert` / `pop` / `remove` / `len`；不支持 f-string；`set_world_size` 只收单个整数（最小 3）；烂南瓜用 `Entities.Dead_Pumpkin` 判断；迷宫消失用 `Entities.Hedge` 判断。

### 验证命令（仓库实际可用）

```bash
# 1) 远端基准
git fetch origin main && git log --oneline -1 origin/main

# 2) docs 与手册逐字同步（应无输出）
for f in docs/*.html docs/css/*.css docs/js/*.js; do
  cmp -s "$f" "编程农场指导手册/${f#docs/}" || echo "DIFF $f"
done

# 3) details 不得带 open（应无输出）
grep -rn '<details[^>]*open' docs/ 编程农场指导手册/

# 4) HTML 闭合 + details/open 统计（自写脚本，仓库无现成校验器）
python3 - <<'PY'
import glob
from html.parser import HTMLParser
class C(HTMLParser):
    def __init__(s): super().__init__(); s.st=[]; s.open=0; s.err=[]
    def handle_starttag(s,t,a):
        if t=='details' and any(k=='open' for k,v in a): s.open+=1
        if t not in ('br','img','meta','link','input','hr'): s.st.append(t)
    def handle_endtag(s,t):
        if t in ('br','img','meta','link','input','hr'): return
        if t in s.st:
            while s.st and s.st.pop()!=t: pass
        else: s.err.append(t)
for f in sorted(glob.glob('docs/*.html')):
    c=C(); c.feed(open(f,encoding='utf-8').read())
    print(f,'open=%d'%c.open,'balance=%s'%c.st,'stray=%s'%c.err)
PY
```

禁用 API 可用 `grep -rnoE 'f"|sum\(|\.items\(|\.index\(|\.sort\(|\.count\(' docs/*.html` 粗筛，但会命中讲解文字和反例（`stage-3.html` 明确用 `sum()` 作错误示范），结果必须人工判断。答案覆盖用 `grep -n '^## ' 编程农场阶段答案.md` 核对。

## 6. 已知「待核」

| # | 事项 | 现状 / 位置 |
|---|---|---|
| 1 | 竹子等待 3 秒 | 估值，非实测；答案 1385、1421、1474、1499 行的 `do_a_flip()` 注释 |
| 2 | 石化南瓜层数 | 官方没给深度；答案 `step = 4` 是起点值，需实测调（1520、1544 行） |
| 3 | 地下株 `hover` 基准偏移 | `measure()` 相对竹子基座、`hover(n)` 相对脚下；换算与 0–18 上限未实测（1487–1493 行） |
| 4 | 石英深度预算 | `max_z = -80` 是起点值，待核（1589 行） |
| 5 | 蘑菇「同类才自动收获」判定 | 比的是坑底那一块的类型，页面没写死（1643 行） |
| 6 | 蘑菇层 `clear()` 后是否再生 | 设计稿第 7 节标「未实测」，答案 1730 行同样待核 |
| 7 | 蘑菇每格是否要重取 `depth` | 挖坑/推/跟之后 z 会变，答案暂保留原写法，待实测（1730 行） |
| 8 | dict 整本打印格式 | `special-dict.html` 第 49 行标「待核」，站内无实测 |
| 9 | 伴生「3 格以内」「不能同种」 | 单源、未实测；判卷不看这两条，只跟 `get_companion()` 坐标（答案 314 行） |
| 10 | 特殊 5 文档自相矛盾 | 8 倍 vs 5x、「花瓣最多」vs「达到上限」、10 株边界；`special-sunflower.html` 343–345 行，靠订单 1 实测裁决 |
| 11 | `quick_print(None)` 是否合法 | 待核；答案为此单独存 `dist`（1628 行） |
| 12 | 知识卡张数口径 | 规范 3 张 vs 实际 3–6 张，待老师定 |

## 7. 单 Agent 交接提示词（可直接粘贴）

```text
你在 /workspace/pyfarm-guide-yp1nld5l（仓库 laoyizun/pyfarm-guide，分支 main）做一个小任务。
第一步只读 PROGRESS.md 和目标文件，不要整仓扫描，不要通读全部 docs。
目标文件：docs/<页面>.html；同步副本：编程农场指导手册/<页面>.html。
任务：<一句话写清改哪个订单、订单 1/2/3 哪一层、骨架挖哪 8–9 个空>。
约束：不新增 CSS 类名；<details> 不加 open；不引入 f-string、sum()、items()、index()、sort()、count()；
机制不确定就标「待核」，不要编；改完两份文件保持逐字一致。
验证：跑 PROGRESS.md 第 5 节的 cmp、details、HTML 解析三条命令，只贴摘要行。
交付：git diff 生成的 patch + 5 行内摘要（改了哪些文件、依据、未核实项）。
不要 push，不要整仓格式化，不要改与任务无关的文件。
```

## 8. 省 token 约定

- 先读 `PROGRESS.md` 和目标文件，不整仓扫描、不重复读相邻章节（只有要抄模板时才读）。
- 脚本校验只贴摘要行（如 `DIFF`、`open=1`、`broken: []`），不贴全量输出。
- 交接用 patch / `/home/trae/handoff/` 共享文件，不贴整份 HTML。
- 单文件小改交给单 Agent；跨多章、要重新设计阶梯时才上 AgentTeam。
- 机制不确定一次问清，不靠反复试错；不确定的结论直接写「待核」。

最后更新：2026-12-27
