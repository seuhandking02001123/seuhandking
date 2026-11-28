# seuhandking

口播短视频剧情项目。目标平台：抖音（9:16 竖屏，15–60 秒）。

## 目录结构

```
video/
├── raw/                  原始素材
├── clips/                剪辑后片段
├── audio/                配音 / BGM
├── output/               成片
├── shot-list.md          分镜表（填这里）
├── edit-rules.yaml       剪辑规则（可调）
└── assets-manifest.json  素材清单（填这里）
```

## 工作流

1. 原始素材放入 `video/raw/`，命名 `镜号_场景_序号.mp4`（如 `01_开场_01.mp4`）
2. 在 `video/assets-manifest.json` 登记素材（路径、时长、标签）
3. 在 `video/shot-list.md` 填分镜（镜号、口播文案、字幕关键词、对应素材）
4. 交给 WorkBuddy 按 `edit-rules.yaml` 自动剪辑
5. 成片输出到 `video/output/`

## 提效要点

- 素材命名统一 → 脚本可自动匹配
- 分镜表结构化 → 口播文案直接转字幕
- 规则配置化 → 调参数不重做流程

## 参与

通过 Issue 和 Pull Request 协作。模板见 [.github/ISSUE_TEMPLATE](.github/ISSUE_TEMPLATE/)。

## 许可证

[MIT](LICENSE)
