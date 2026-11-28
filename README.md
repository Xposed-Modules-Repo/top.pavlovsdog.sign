<div align="center">

[![pavlovsdog：把位置，交给你定义。](img/hero.svg)](https://reg.pavlovsdog.top/repo/)

**[功能介绍](https://reg.pavlovsdog.top/repo/) · [申请内测](https://reg.pavlovsdog.top/beta) · [下载专属 App](https://reg.pavlovsdog.top/download) · [反馈工单](https://reg.pavlovsdog.top/tickets)**

定位、卫星、Wi-Fi、基站，搭配蓝牙与 SIM 模拟。  
无需修改目标应用，也无需自行申请地图 Key。

</div>

## 从坐标到环境，保持一致。

<table>
  <tr>
    <td width="50%"><img src="img/location-card.svg" alt="系统级定位：地图搜索、单点与路线，在系统侧统一处理定位信息。" /></td>
    <td width="50%"><img src="img/satellite-card.svg" alt="卫星与 NMEA：同步卫星状态与定位语句，让不同的位置线索相互对应。" /></td>
  </tr>
  <tr>
    <td><img src="img/wifi-card.svg" alt="Wi-Fi 预设：管理无线网络预设，按获批范围用于指定应用。" /></td>
    <td><img src="img/cell-card.svg" alt="基站配置：扫描、添加、提交审核，在一个地方管理环境配置。" /></td>
  </tr>
  <tr>
    <td><img src="img/camera-card.svg" alt="相机遮影：使用已审批的图片或视频，需要勾选目标应用作用域。" /></td>
    <td><img src="img/bluetooth-card.svg" alt="蓝牙模拟：配置本机身份与附近设备，向所选应用呈现扫描结果。" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="img/sim-card.svg" width="50%" alt="SIM 模拟：配置运营商、国家与双卡信息，在所选应用中使用，不改变真实通信。" /></td>
  </tr>
</table>

![一份配置，多个应用。](img/multi-app.svg)

位置、Wi-Fi、基站和遮影申请支持选择多个目标应用，共用一份配置提交审核，通过后按批准范围使用。

蓝牙支持本机名称、地址和附近设备列表预设；SIM 支持一到两张卡的运营商、国家、卡槽和订阅信息。两项功能在对应页面选择目标应用后启用，需有效许可，单次最多 30 分钟。蓝牙呈现身份与扫描结果，不建立真实配对或连接；SIM 不改变真实通信，也不会额外开放 Android 限制的信息读取权限。

## 熟悉的界面，直观的操作。

以下为官网展示图，使用展示数据；点击图片可查看大图。

<table>
  <tr><th>定位工作台</th><th>Wi-Fi 预设</th><th>基站配置</th></tr>
  <tr>
    <td width="33%"><a href="img/location.webp"><img src="img/location.webp" alt="定位工作台：地图选点、位置与路线" /></a></td>
    <td width="33%"><a href="img/wifi.webp"><img src="img/wifi.webp" alt="Wi-Fi 预设与审核状态" /></a></td>
    <td width="33%"><a href="img/cell.webp"><img src="img/cell.webp" alt="基站扫描、添加与审核状态" /></a></td>
  </tr>
</table>

<table>
  <tr><th>相机遮影</th><th>蓝牙模拟</th><th>SIM 模拟</th></tr>
  <tr>
    <td width="33%"><a href="img/shadow.webp"><img src="img/shadow.webp" alt="相机遮影的图片和视频管理" /></a></td>
    <td width="33%"><a href="img/bluetooth.webp"><img src="img/bluetooth.webp" alt="蓝牙模拟：虚构的本机身份、客厅音箱、书房耳机与门口信标预设" /></a></td>
    <td width="33%"><a href="img/sim.webp"><img src="img/sim.webp" alt="SIM 模拟：虚构的目标应用及移动、联通双卡配置" /></a></td>
  </tr>
</table>

[查看完整功能介绍 →](https://reg.pavlovsdog.top/repo/)

## 开始使用

1. 准备已 Root 的 Android 手机和可用的 Xposed / LSPosed 环境。
2. 前往[内测入口](https://reg.pavlovsdog.top/beta)注册账号，按页面提示完成设备绑定、检测与审核。
3. 获得下载资格后，下载账号对应的[专属 App](https://reg.pavlovsdog.top/download)，按提示启用模块并手动重启手机。
4. 选择目标应用和所需配置，提交审核；通过后选择使用。相机遮影还需在框架中勾选目标应用，并重新打开目标应用。
5. 蓝牙和 SIM 在各自页面选择目标应用和预设后启用。SIM 需在框架中勾选目标应用，蓝牙按 App 提示启用所需系统服务作用域。

目前处于内测阶段，报名、下载资格及可用功能以官网和账号授权为准。暂时没有 Xposed 环境，也可以先注册账号保留报名，准备好环境后再继续绑定。许可另行发放或兑换。

## 反馈

通过[反馈工单](https://reg.pavlovsdog.top/tickets)提交设备型号、Android 版本、框架版本及复现步骤。
