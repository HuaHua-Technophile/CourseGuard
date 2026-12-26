<div align="center">

[![课镖客 CourseGuard，微信课程表](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/CourseGuard@main/docs/showcase/courseguard-banner.webp)](https://huahua-technophile.github.io/CourseGuard/)

</div>

<h1 align="center"><a name="课镖客--courseguard"></a><a name="️-课镖客--courseguard"></a>🗓️ 课镖客 · CourseGuard</h1>

<div align="center">
  <a href="#guide-3"><img alt="微信小程序" src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F-6252ac?style=flat-square"></a>
  <a href="#guide-1"><img alt="周课表" src="https://img.shields.io/badge/%E5%91%A8%E8%AF%BE%E8%A1%A8-087c90?style=flat-square"></a>
  <a href="#guide-2"><img alt="上课时段" src="https://img.shields.io/badge/%E4%B8%8A%E8%AF%BE%E6%97%B6%E6%AE%B5-7250bd?style=flat-square"></a>
</div>

<div align="center">

课镖客是一款微信课程表小程序。打开首页就能看一周的课程，也能按自己的作息设置每节课的时间。课太多时，可以把教师、教室和周末先藏起来。遇到两套排课，换一张课表就好。

</div>

<p align="center">
  <a href="#界面预览"><strong>看三张界面</strong></a> · <a href="#拿一张测试课表核对行为">亲手排一节</a><br>
  <a href="#在本机调试">本机调试</a> · <a href="https://huahua-technophile.github.io/CourseGuard/">项目网站</a>
</p>

<a name="界面预览"></a>

<a name="guide-1"></a>

## 📱 界面预览

这三张图来自[原 README](https://github.com/HuaHua-Technophile/CourseGuard/blob/6ea48e334491a5dabcbb0b587fdaa59f324962b7/README.md)，依次为周课表、课表设置和上课时段。周课表里的课程、教师和地点来自源码内置的测试数据。点击缩略图可查看原尺寸。

<div align="center">

[![从左到右是每周课表、周末和教师地点的显示选项，以及上午下午晚间的起止时间，每张都来自原始界面截图。](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/CourseGuard@main/docs/showcase/timetable-in-three-views.jpg)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/CourseGuard@main/docs/showcase/timetable-in-three-views.jpg)

</div>

<div align="center">

查看原尺寸：[周课表](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/CourseGuard@main/docs/showcase/timetable.webp) · [课表设置](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/CourseGuard@main/docs/showcase/display-settings.webp) · [上课时段](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/CourseGuard@main/docs/showcase/class-times.webp)

</div>

<a name="课表怎么用"></a>

<a name="guide-2"></a>

## ✏️ 课表怎么用

「选课编辑」负责改课程。「上课时段」负责改铃点。「课表设置」决定首页显示哪些信息。

- **看一周的课**。首页按星期和课段排列课程，在「课表设置」中可以单独显示周六和周日，也可以选择是否显示教师和教室。
- **调整排课**。从「选课编辑」进入课表编辑，勾选课时后可编辑或删除。在「上课时段」里可以为上午、下午和晚上的各节课设置起止时间。
- **留几张课表**。在「切换课表」中可以新建、选用或删除课表。课表保存在你为小程序配置的微信云数据库中。

<a name="在本机调试"></a>

<a name="guide-3"></a>

## 🛠️ 在本机调试

1. 安装[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)。登录有权限的微信小程序开发账号，准备自己的 AppID 和测试用的微信云开发环境。
2. 克隆仓库，在开发者工具中导入仓库根目录，选择自己的 AppID。原生小程序源码在 `miniprogram/`，当前 `package.json` 没有 npm 依赖项。
3. 在你的云开发环境中创建 `Curriculum` 集合。用测试环境的数据库权限把读写限制在当前用户自己的记录内。课表列表从小程序端直接读取，隔离记录靠云端权限。在本地的 [`miniprogram/app.js`](miniprogram/app.js) 中为 `wx.cloud.init` 指定测试环境的 `env`，再编译。
4. 在小程序中打开「切换课表」，用「添加新课表」创建测试课表。创建成功后会返回首页，可以放入一节测试课程。`Curriculum` 由小程序客户端直接读写，这份仓库未包含需要另行部署的云函数源码。

### 确认一节课有没有存下来

保存一节测试课程后，重新启动小程序，再从「切换课表」选回刚才的课表，检查那节课是否还在。重新启动后，首页可能先显示内置示例，之前选中的课表需要手动切回。若选中后仍显示示例，再检查云环境、集合名和读写权限。

排课、节次和起止时间保存在云端的课表记录里。周末、教师和地点的显示开关保存在当前设备，换设备后可以重新设置。介绍页可以直接看示例截图，课表读写要在微信开发者工具中测试。

<a name="拿一张测试课表核对行为"></a>

## 🧪 拿一张测试课表核对行为

在授权的测试环境中新建一张独立课表，给周一第一节加一门「测试课」。这比直接改已有课表更容易检查发生了什么。

1. 在课表设置里确认上午、下午、晚上各有几节。再打开「上课时段」，填入第一节的时间。
2. 返回周视图，检查「测试课」是否出现在周一第一节。可以分别关闭和打开教师、地点的展示，确认变化只影响当前设备的显示。
3. 关闭并重新进入小程序，在「切换课表」里选回同一张课表。若测试课仍在，才说明刚才的写入已经保存。冷启动可能先显示内置样例。

<details>
<summary>🔍 展开排查</summary>

- **课表内容没写进去**　检查测试云环境、已选课表和该记录的权限。
- **课程在，但看不到地点**　检查当前设备的课表展示开关。
- **重启后又看到演示课程**　先重新选择刚建的测试课表，再检查保存结果。

</details>

<a name="源码导航"></a>

## 📂 源码导航

- [`miniprogram/pages/index/`](miniprogram/pages/index/) 绘制周课表与编辑操作。
- [`miniprogram/pages/changeCurriculum/`](miniprogram/pages/changeCurriculum/) 管理和切换课表。
- [`miniprogram/pages/timeSetting/`](miniprogram/pages/timeSetting/) 设置各节课的起止时间。
- [`miniprogram/pages/classSetting/`](miniprogram/pages/classSetting/) 设置课时数量与显示选项。
- [`miniprogram/components/AdditionalSettings/`](miniprogram/components/AdditionalSettings/) 读取和保存设备上的显示开关。
