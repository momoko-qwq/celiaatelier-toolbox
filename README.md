# 塞莉娅工具箱 2.9.6

在 ALCOM 的 **软件包 → 添加存储库** 中填入 [VPM 索引地址](https://api.github.com/repos/momoko-qwq/celiaatelier-toolbox/contents/index.json)。

这个私库使用 GitHub 认证。ALCOM 需要两个仓库请求头。

| 请求头 | 值 |
|---|---|
| Accept | application/vnd.github.raw+json |
| Authorization | Bearer 你的 GitHub 访问令牌 |

使用仅限此仓库、**Contents 只读**的 fine-grained personal access token。令牌填在 ALCOM 的本机配置里。

添加后，在工程的管理软件包界面安装 **CeliaAtelier Toolbox**。本版面向 Unity 2022.3 的 VRChat Avatar 工程，依赖 VRChat SDK Avatars、Modular Avatar 和 NDMF。使用 lilToon 同步功能时，在工程中安装 lilToon。

已经使用 v2.9.3 Unity 安装包的工程可通过 ALCOM 迁移。清单按文件迁移旧工具脚本与内置资源，Avatar、场景、配置和生成的动画仍留在工程 Assets 中。

2.9.4 修复了 MA 配置副本覆盖原动画、更新菜单时丢失安装位置、关闭 UV 同步后误改滚动参数，以及播放模式下的 Avatar 记录问题。

## 2.9.5 更新

- 装饰物姿态预览支持连续按 Ctrl+Z 逐步撤回，关闭窗口后恢复预览前的场景姿态。
- 冲突扫描识别 VRCFury 的 MMD 兼容组件。发饰的位置、旋转和缩放可以正常生成，实际同属性冲突仍受保护。

## 2.9.6 更新

- lilToon 材质同步器默认使用窄窗口。常用外观随窗口宽度重新排列，材质列表按条目数量收紧，属性、分组和同步按钮可在窄窗口中使用。
- 纹理压缩、Avatar 健康检查、动骨工具和分类窗口支持更窄的布局。MA 轮盘只在材质表的颜色列较多时局部横向滚动。
- 长名称、路径和冲突提示在相关工具中适应窗口宽度。
