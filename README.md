# DeepSeek Harness 工作区总览

在一个页面查看所有工作区的会话进度，筛出等待你处理的任务，点击会话就能继续对话。

![工作区总览的紧凑列表视图，展示状态筛选、置顶工作区、最近活动和项目分组](docs/assets/workspace-overview.png)

## 安装与支持的 profile

| Profile | 安装方式 |
| --- | --- |
| `web` | 运行下方命令，重启 `dsh web` 后刷新页面 |
| `desktop` | 在桌面端「插件」页添加 `github:Attack825/dsh-workspace-view` |

```bash
dsh plugin --profile web add github:Attack825/dsh-workspace-view
```

安装后，从侧栏打开「工作区总览」。也可以从 [Releases](https://github.com/Attack825/dsh-workspace-view/releases) 下载插件安装包。

## 常用操作

- **查看进度**　按「运行中」「等待处理」「有新结果」或「空闲」筛选会话，还能同时搜索工作区名称、路径或会话标题。
- **继续工作**　在「最近活动」中点击会话，或点击工作区旁的 `＋` 新建会话。
- **整理项目**　点击图钉置顶常用工作区，拖动工作区即可归入不同颜色的分组。
- **切换视图**　用右上角的按钮切换卡片和紧凑列表。浏览器会记住你的选择。

## 权限与数据

- **工作区与会话**　读取工作区名称、路径、会话标题、更新时间和运行状态。点击会话或 `＋` 时，调用 DSH 打开或新建会话。
- **文件与网络**　插件将工作区路径发给同源 DSH Host，检查目录是否存在、能否访问。检查时不读取项目文件内容，也不向第三方发送数据。
- **布局存储**　分组、配色、折叠和置顶状态保存在 Host 的 `$DSH_HOME/dsh-workspace-view/groups.json`，默认位于 `~/.dsh/dsh-workspace-view/groups.json`。浏览器缓存布局并记住视图偏好。
- **删除工作区**　需要 DSH 允许删除工作区（`workspace/delete`）。确认后仅移除工作区注册，保留原文件夹和会话日志。

## 兼容性

需要支持 Web 客户端插件的 DeepSeek Harness，提供侧栏、布局、语言和工作区服务。纯命令行环境不显示总览页。最低兼容版本尚未验证。

布局同步和目录检查依赖 Host 的 `webServer` 服务。无法连接这些接口时，仍可使用浏览器缓存的布局，但无法同步布局或检测目录状态。

## 许可证

[MIT License](LICENSE)
