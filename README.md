# DeepSeek Harness 工作区总览

在一个页面查看所有工作区的会话进度，筛出等待你处理的任务，点击会话就能继续对话。

![工作区总览的紧凑列表视图，展示状态筛选、置顶工作区、最近活动和项目分组](docs/assets/workspace-overview.png)

## 安装

**Web 端**运行以下命令，重启 `dsh web` 后刷新页面，从侧栏打开「工作区总览」。

```bash
dsh plugin --profile web add github:Attack825/dsh-workspace-view
```

**桌面端**打开「插件」页，添加 `github:Attack825/dsh-workspace-view`。也可以从 [Releases](https://github.com/Attack825/dsh-workspace-view/releases) 下载插件安装包。

## 常用操作

- **查看进度**　按「运行中」「等待处理」「有新结果」或「空闲」筛选会话，还能同时搜索工作区名称、路径或会话标题。
- **继续工作**　在「最近活动」中点击会话，或点击工作区旁的 `＋` 新建会话。
- **整理项目**　点击图钉置顶常用工作区，拖动工作区即可归入不同颜色的分组。
- **切换视图**　用右上角的按钮切换卡片和紧凑列表。浏览器会记住你的选择。

> 从 `⋯` 菜单删除工作区时，原文件夹和会话日志都会保留。

[MIT License](LICENSE)
