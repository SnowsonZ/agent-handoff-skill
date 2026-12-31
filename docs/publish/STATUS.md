# 发布状态

更新时间：2026-09-20

`0.4.1` 发布（2026-09-20）：入口块机制退役，规程仅由用户显式请求经全局 Skill 通道加载，
`setup.py` 只保留 `status`/`disable` 清理旧入口块。GitHub tag 为 `v0.4.1`（公开仓提交 `b6727dd`），
Actions run `35504978082` 全绿，含「Confirm the exact version is public」（本轮轮询窗口内即转公开，
无 warning）；发布后版本 API 复核 12 个上传文件路径与 SHA-256 全部一致。审计终态
`suspicious`/medium，见下方终态结论。

`0.4.0` 发布（2026-09-14）：精简接力协议。任务状态收敛为 `current.md`，阶段历史写入 `history.md`
（过长先存原文再压缩），删除 owner、ack、hop、特殊 commit trailer 与强制任务分支，压缩不再依赖
已提交基线。设计见
`docs/superpowers/specs/2026-09-14-simple-handoff-design.md`；验证见
`docs/verification/2026-09-14-simple-handoff.md`，10 个真实 Codex 场景全部通过。GitHub tag 为
`v0.4.0`（公开仓提交 `edfd6ff`），Actions run `34815619413` 全绿：CI 轮询窗口内尚未转公开打了一条
warning，发布后数分钟用版本 API 复核，12 个上传文件全部公开、`comm` 缺集为空。

`0.3.0` 已于 2026-09-13 发布：GitHub tag 为 `v0.3.0`（公开仓提交 `3e75737`），Actions run
`34715721480` 全绿，含「Confirm the exact version is public」，版本 API 逐文件比对 12/12。全局
Skill 成为可隐式调用的日常接力入口；完整规程、模板与账本只在全局 Skill，业务仓库只保存任务与归档数据。

**审计终态结论（2026-09-20 复查，三条件均满足）**：`0.3.0` 与 `0.4.0` 均为 `benign`/high。
`0.4.1` 为 `suspicious`/medium，唯一 `concern` 在 instruction_scope：SKILL.md 声明仅显式请求使用，
但 `agents/openai.yaml` 的 `allow_implicit_invocation: true` 与宽泛的 default prompt
（"continue the current handoff task"）与之存在表述歧义；其余维度均为 note。是否整改另行决策，
若处理需随新版本发布。终态判定命令见 [CLAWHUB.md](CLAWHUB.md)。

发版步骤见 [CLAWHUB.md](CLAWHUB.md)。正常路径是往公开仓库推 `vX.Y.Z` tag，由 workflow 自动发布
ClawHub；**不要在推 tag 之后再手工执行 `clawhub skill publish`**，那会对同一版本形成第二次发布尝试。

| 渠道 | 状态 | 地址 | 说明 |
| --- | --- | --- | --- |
| GitHub | 已发布 | <https://github.com/SnowsonZ/agent-handoff-skill> | `v0.4.1`（2026-09-20）；`v0.4.0` run `34815619413`、`v0.3.0` run `34715721480` 成功 |
| skills.sh | 已收录 | <https://www.skills.sh/snowsonz/agent-handoff-skill/handoff-installer> | 地址随 2026-09-02 GitHub 仓库改名一并变化 |
| ClawHub | `0.4.1` 已发布，审计终态 `suspicious`/medium | <https://clawhub.ai/snowsonz/skills/agent-handoff-skill/security-audit> | `0.4.1` 版本 API 12/12 一致；终态结论见上 |
| OpenAI Plugins Directory | 延期 | <https://platform.openai.com/plugins> | 用户决定暂不发布；未创建草稿、未上传 bundle、未提交审核 |

## 当前发布标识

- 公开 Plugin、GitHub 仓库和市场 slug：`agent-handoff-skill`
- 安装 Skill：`handoff-installer`（即全局日常接力入口）
- 公开版本：`0.4.1`
- 许可证：MIT-0

## 历史审计记录

- `0.1.10` 的完整异步审计终态为 `benign`（页面 Pass）：VirusTotal 回写（59 引擎，0 恶意 0 可疑），
  SkillSpector 与主审计同刻且晚于 VirusTotal。该结论仅对应 `0.1.10`，不能推及后续版本。
- `0.1.11` 初审暂定 `suspicious`/high 且非终态，未等到 VirusTotal/SkillSpector 回写；指出的
  `.agents` 符号链接越界写入问题已在 `0.1.12` 修复。
- `0.1.12` 已发布（2026-09-10，run `34438473089` 成功），初审暂定 `suspicious`/high 非终态，所指
  安装器问题与该版已修复项一致。
- `0.2.0` 已于 2026-09-11 发布（公开仓 `36a8b64` + tag，Actions `34551454086` 全步骤 success）。
