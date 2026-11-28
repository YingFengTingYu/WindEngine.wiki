# WindEngine Wiki

第一次接入，从[开发指南](https://github.com/YingFengTingYu/WindEngine/blob/main/docs/%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97.md)的第一个窗口开始。业务项目引用 `WindEngine`，平台入口项目引用对应的 `WindEngine.Platforms.*`。用到 Spine、模型、粒子、MO3 或视频时再加运行时扩展。资源编译器装在构建机上，生成的目录和 bundle 随游戏分发。

## 按包查

| 页面 | 收录范围 |
| --- | --- |
| [WindEngine 主包](https://github.com/YingFengTingYu/WindEngine/wiki/%E6%A0%B8%E5%BF%83%E5%8C%85) | `App`、`Assets`、`Resources`、`Graphics`、`Input`、`UI`、`Localization`、`Accessibility`、`System`、`Audio`、`Music`、`Sound`、`Video` |
| [平台包](https://github.com/YingFengTingYu/WindEngine/wiki/%E5%B9%B3%E5%8F%B0%E5%8C%85) | Windows、SDL、Android、iOS、旧 iOS、tvOS、Mac Catalyst、macOS、UWP、Web、OpenHarmony、Switch |
| [图形后端](https://github.com/YingFengTingYu/WindEngine/wiki/%E5%9B%BE%E5%BD%A2%E5%90%8E%E7%AB%AF) | Direct3D 9/11/12、OpenGL / OpenGL ES / WebGL、Vulkan、Metal、WebGPU、Deko3d |
| [运行时扩展](https://github.com/YingFengTingYu/WindEngine/wiki/%E8%BF%90%E8%A1%8C%E6%97%B6%E6%89%A9%E5%B1%95) | Spine、Models、CocosParticle、Mo3、ManagedVideo |
| [构建与发布包](https://github.com/YingFengTingYu/WindEngine/wiki/%E6%9E%84%E5%BB%BA%E4%B8%8E%E5%8F%91%E5%B8%83%E5%8C%85) | WindEngine.Build、插件接口和实现、`windpack`、各目标的 Windows NativeAOT 发布 SDK |
| [测试与示例](https://github.com/YingFengTingYu/WindEngine/wiki/%E6%B5%8B%E8%AF%95%E4%B8%8E%E7%A4%BA%E4%BE%8B) | WindEngine.Testing、回归程序、浏览器测试及示例项目 |

包名按各项目和[本地打包脚本](https://github.com/YingFengTingYu/WindEngine/blob/main/build/pack-local.ps1)列出。发布 SDK 由[单独的脚本](https://github.com/YingFengTingYu/WindEngine/blob/main/build/pack-windows-aot.ps1)按目标制作。

## 按任务查

- [把素材变成游戏资源](https://github.com/YingFengTingYu/WindEngine/blob/main/docs/%E8%B5%84%E6%BA%90%E6%9E%84%E5%BB%BA.md)，包括清单、图集、构建插件和发布内容。
- [在不同系统发布](https://github.com/YingFengTingYu/WindEngine/blob/main/docs/%E5%B9%B3%E5%8F%B0%E5%8C%85%E4%B8%8E%E5%8F%91%E5%B8%83.md)，查 `dotnet publish` 参数、应用入口和工具链。
- [在异步回调里访问 App](https://github.com/YingFengTingYu/WindEngine/blob/main/docs/%E5%BA%94%E7%94%A8%E5%BE%AA%E7%8E%AF.md)，查 `AppLoop`、唤醒和退出规则。
- [管理资源租约](https://github.com/YingFengTingYu/WindEngine/blob/main/docs/%E5%BC%95%E6%93%8E%E4%B8%8E%E8%B5%84%E6%BA%90%E8%BE%B9%E7%95%8C.md)，查资源身份、跨包依赖、挂载和卸载。
- [代码约定](https://github.com/YingFengTingYu/WindEngine/blob/main/docs/%E4%BB%A3%E7%A0%81%E7%BA%A6%E5%AE%9A.md)记录仓库的命名和线程规则。

源码入口见 [WindEngine.slnx](https://github.com/YingFengTingYu/WindEngine/blob/main/WindEngine.slnx)。引擎包版本以 [Directory.Build.props](https://github.com/YingFengTingYu/WindEngine/blob/main/Directory.Build.props) 为准。字体、编解码器和平台库的许可证说明见 [licenses](https://github.com/YingFengTingYu/WindEngine/blob/main/licenses/README.md)。
