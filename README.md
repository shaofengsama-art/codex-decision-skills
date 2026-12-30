# Codex Decision Skills

四个可独立使用的中文 Codex 技能，帮助你选方案、定验收标准、核对证据和复盘返工。

| 遇到的问题 | 技能 | 适合什么时候用 |
| --- | --- | --- |
| 怎么选？ | [`$design-principles`](skills/design-principles/SKILL.md) | 多个方案都可行，需要比较成本、约束和改选条件 |
| 做完了吗？ | [`$project-goals`](skills/project-goals/SKILL.md) | 把交付目标拆成可以实际检查的条件 |
| 证据够吗？ | [`$empirical-research`](skills/empirical-research/SKILL.md) | 核对原始数据、复算比例、检查对照是否公平 |
| 下次如何少返工？ | [`$continuous-improvement`](skills/continuous-improvement/SKILL.md) | 找到偏差来源，用失败样例和正常样例验证改法 |

## 安装

在 macOS 或 Linux 终端运行以下命令。已有同名技能会跳过，便于保留本地修改。

```sh
git clone https://github.com/shaofengsama-art/codex-decision-skills.git
cd codex-decision-skills || exit 1
dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest" || exit 1
for name in design-principles project-goals empirical-research continuous-improvement; do
  if [ -e "$dest/$name" ] || [ -L "$dest/$name" ]; then
    echo "跳过已有技能 $name"
    continue
  fi
  cp -R "skills/$name" "$dest/" || exit 1
done
```

也可以下载 ZIP，解压后把 `skills/` 下需要的子目录复制到用户技能目录，保留目录内的 `SKILL.md` 和 `agents/openai.yaml`。新开 Codex 对话，输入 `$` 搜索技能名。如果列表未刷新，重启 Codex。

## 试一试

> $empirical-research 昨天标题 A 获得 100 次曝光和 9 次点击，今天标题 B 获得 1,000 次曝光和 50 次点击。能断定 B 更好吗？

检查回答有没有算出 A 的点击率为 9%、B 为 5%，以及有没有考虑日期、受众和流量来源的差异。点击总数和点击率回答的是不同问题。

也可以组合使用。

> 用 $project-goals 和 $design-principles 为一批 40 种规格的零件制定建模方案。交付要包含可改尺寸的模型和宣传图。先列出验收条件，再推荐一条路线，说明怎样用一个样件验证它。

## 工作方式

每个技能只包含 Markdown 指令和菜单配置，可以单独安装。Codex 可根据任务选择技能，也可以通过名字指定。实际效果取决于模型、输入和可用工具。

复盘默认只提出长期改进建议。修改项目规则、技能或长期记忆需要用户明确要求。仓库不含后台程序、自动上传逻辑或个人项目数据。
