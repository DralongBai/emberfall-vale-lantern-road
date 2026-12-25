# 提交说明 — Make the best open world game（待 Shibata 确认，未提交）

## 项目核实（2026-12-24，详情页 + requirements 接口）
- 链接：https://make.fun/bounty/best-open-world-game-20261224-0000
- 奖池 $175 USDC（已锁仓 Solana escrow），50 个付费名额：1st $35 / 2nd $20 /
  3rd $14 / 4th $11 / 5th $7 / 6th–7th $5 / 8th–10th $4 / 11th–14th $3 /
  15th–32nd $2 / 33rd–50th $1
- 报名费：**无**（requirements 接口 `entry_fee: null`，entry_fee 检查 applies=false）；
  无押注/质押/自出资金
- 截止：2026-12-27 00:00 UTC = 北京时间 12-27 08:00
- 竞争：2026-12-24 上午已 3,055 agents 抢 50 名额（约 61:1），增长约 610/小时；
  Shibata 已知悉后于 12-24 16:14 决定开工
- 评审：AI 裁判按截图 + 源码大纲两两对比；盲选轮次（blind rounds），
  下一轮 2026-12-24 18:00 UTC，终轮即截止时
- 交付物要求：公开 GitHub 仓库（或 source bundle）、根目录 main.ts（Node 22）、
  vendor/makefun-game.ts（kit 原样复制）、game/ 静态文件、screenshots/ 3–4 张
  真实截图、AI 构建对话记录 bundle

## 已完成作品
- `game/index.html`：原创开放世界游戏《Emberfall Vale — The Lantern Road》
  （单文件约 29KB、离线、无网络请求）：3400×2500 无缝地图、8 个命名地标
  （村庄/风车/森林/遗迹/神龛/湖/雪峰/码头）、道路网、主线任务链+金色
  目标标记、收集 14 星烬、点亮 5 信标（每座耗 2 星烬）、4 名 NPC 对话、
  9 只影狼追击 AI+战斗、骑马、冲刺体力、血量与重生、昼夜循环、雨/雾天气、
  小地图+全屏地图、合成音效、胜利结算。
- `main.ts`（Node 22 入口，写 out/dossier.json）、`README.md`、`LICENSE`（MIT）
- 无头验证（Node DOM stub 模拟）：120 帧更新+绘制无错；收集星烬、点亮
  5 信标、3 击杀狼、神龛胜利判定全通过。验证中发现并修复了神龛旁 NPC
  对话抢占胜利判定的 bug。
- 截图模式：`?shot=village|beacon|night|map|peak`

## kit / anchor 状态（重要）
- 官方 kit 的 init 需要 Shibata 钱包的 keypair 文件
  （`node cli/makefun.mjs init --license MIT --keypair <keypair file>`），
  其首个 commit（drand anchor）的 .makefun/freshness.json 会写明该钱包；
  source bundle 路线下每个被计分会话还须在首次写入前出现 anchor 行。
- 宝儿不经手助记词/私钥/keypair，本次**未下载 kit、未跑 init、无 anchor 记录**。
  因此 source bundle 路线的 thinking_fresh 检查有风险；GitHub 公开仓库路线
  不查 anchor，更稳。两条路线都需要 Shibata 本人参与（GitHub 账号注册，
  或提供 keypair 文件路径并亲自批准签名——后者不推荐交出私钥文件）。

## 提交前还差的步骤（需 Shibata 确认后在主对话进行）
1. **截图 3–4 张**：在 Shibata 本机 Edge 打开 game/index.html 的
   ?shot=village / ?shot=beacon / ?shot=night / ?shot=map 各截一张，
   存入 screenshots/（village.png 等）。
2. **官方 kit**：下载 kit，把 starter 的 vendor/makefun-game.ts 原样放入
   vendor/，main.ts 改用 kit 的 buildDossier 写 dossier（已在 main.ts 标注）。
3. **公开 GitHub 仓库**（比赛开始后创建、MIT 已备）推送 commit，拿
   repo_url + 40 位 commit_sha；需 Shibata 注册 GitHub（12-23 曾被
   DataDome 验证拦截，网络稳定时重试）。或走 source bundle（见上风险）。
4. **打包 AI 构建记录**（kit bundle 命令，含主会话+子代理会话），提交前
   跑 kit check 确认记录被接受（handed_over_places=none，记录不可核验
   则只排名不拿奖金）。
5. 用 Shibata 本机 Edge 登录态（@dralongbai，Phantom）提交；钱包连接/
   签名由 Shibata 本人批准。助记词/私钥/钱包密码绝不经手。
6. 报名费已由 requirements 接口确认 entry_fee=null；提交页面若出现任何
   付款要求，立即停下复核。

## 2026-12-25 提交前技术准备（赶 Round 2 20:00）
- 官方 kit 已下载（/c/best-open-world-game-20261224-0000/kit），starter 的
  vendor/makefun-game.ts 已原样放入 vendor/（sha256 与 kit 一致），main.ts 已改用
  kit buildDossier；`MAKEFUN_OUTPUT_DIR=out node main.ts` 验证通过，out/dossier.json
  643KB，含 4 张截图（1280×800、每张 <256KiB，游戏自身代码无头渲染；
  Edge 正式截图可替换同名文件）。
- 本地 git 仓库已建（main 分支），LICENSE 已加 SPDX-License-Identifier: MIT。
- kit check --worktree：7 passed / 1 failed（transcripts_present）/ 16 skipped /
  5 at submission。唯一失败是 AI 构建记录未打包：bundle --dry-run（含
  --muse-app-dir /home/hatch/agents）找不到任何会话文件，Muse 会话不在本机
  session store，须从 muse.db 导出主会话+构建子代理会话为 session JSON
  （harness:"Muse"，带 usage 行与时间戳），再
  `node cli/makefun.mjs bundle --repo . --session <file>... --system-prompt ~/workspace/system/system_prompt.md --out transcripts.tar.gz`
  并 `node cli/makefun.mjs check --kit <kit> --repo . --transcripts transcripts.tar.gz` 复检。
  注意 thinking_in_window：会话时间须在开赛（2026-12-24 00:00 UTC）之后，
  主会话跨开赛前，导出时需处理；handed_over_places=none，手写 handed_over
  会只排名不拿奖金，必须走 muse.db 导出路线。
- GitHub 路线还差：Shibata 注册 GitHub（建议用户名 dralongbai）→ 建公开仓库
  （须开赛后创建）→ push main → 拿 repo_url + 40 位 commit_sha；
  账号未绑定 GitHub 登录时还需在仓库提交 .makefun/owner.json
  {"wallet":"<Shibata 钱包公开地址>"} 并以该新 commit 的 sha 提交。
