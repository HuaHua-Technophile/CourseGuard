# 课镖客 · CourseGuard

[![课镖客 CourseGuard，微信课程表](docs/showcase/courseguard-banner.webp)](https://huahua-technophile.github.io/CourseGuard/)

课镖客是一款微信课程表小程序。打开首页就能看一周的课程，也能按自己的作息设置每节课的时间。课太多时，可以把教师、教室和周末先藏起来。遇到两套排课，换一张课表就好。

[看项目介绍和界面预览](https://huahua-technophile.github.io/CourseGuard/) · [在本机调试](#在本机调试)

## 课表怎么用

- **看一周的课**。首页按星期和课段排列课程，在「课表设置」中可以单独显示周六和周日，也可以选择是否显示教师和教室。
- **调整排课**。从「选课编辑」进入课表编辑，勾选课时后可编辑或删除。在「上课时段」里可以为上午、下午和晚上的各节课设置起止时间。
- **留几张课表**。在「切换课表」中可以新建、选用或删除课表。课表保存在你为小程序配置的微信云数据库中。

## 界面预览

这三张图来自[原 README](https://github.com/HuaHua-Technophile/CourseGuard/blob/6ea48e334491a5dabcbb0b587fdaa59f324962b7/README.md)，依次为周课表、课表设置和上课时段。图中的课程、教师和地点来自源码内置的测试数据。点击缩略图可查看原尺寸。

<p>
  <a href="docs/showcase/timetable.webp"><img width="180" src="docs/showcase/timetable.webp" alt="按星期分列的本地测试周课表"></a>
  <a href="docs/showcase/display-settings.webp"><img width="180" src="docs/showcase/display-settings.webp" alt="周末、教师和地点显示选项"></a>
  <a href="docs/showcase/class-times.webp"><img width="180" src="docs/showcase/class-times.webp" alt="上午、下午和晚上各节课的时间设置"></a>
</p>

## 在本机调试

1. 安装[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)。登录有权限的微信小程序开发账号，准备自己的 AppID 和测试用的微信云开发环境。
2. 克隆仓库，在开发者工具中导入仓库根目录，选择自己的 AppID。原生小程序源码在 `miniprogram/`，当前 `package.json` 没有 npm 依赖项。
3. 在你的云开发环境中创建 `Curriculum` 集合。测试时让访问权限限于相应的测试用户和他们自己的记录。若要显式指定环境，在本地的 [`miniprogram/app.js`](miniprogram/app.js) 中为 `wx.cloud.init` 设置自己的 `env`，再编译。
4. 在小程序中打开「切换课表」，用「添加新课表」创建测试课表，然后回到首页调整排课。`Curriculum` 由小程序客户端直接读写，这份仓库未包含需要另行部署的云函数源码。

云查询失败或没有返回对应课表时，首页会尝试显示源码内置的测试课表。可以据此查看界面，测试编辑、保存和切换时仍需配置云数据库。上面的项目介绍是静态网页，小程序通过微信开发者工具调试。

## 源码导航

- [`miniprogram/pages/index/`](miniprogram/pages/index/) 绘制周课表与编辑操作。
- [`miniprogram/pages/changeCurriculum/`](miniprogram/pages/changeCurriculum/) 管理和切换课表。
- [`miniprogram/pages/timeSetting/`](miniprogram/pages/timeSetting/) 设置各节课的起止时间。
- [`miniprogram/pages/classSetting/`](miniprogram/pages/classSetting/) 设置课时数量与显示选项。
