# 特斯拉开源交流：网址与步骤

> 根据 2026-12-30 的截图整理。原则：一个个安装，不要扎堆；一个安装完确认没问题，再安装下一个，方便排查原因。

## 步骤清单

1. **第一步：Root**
   - 说明：Root 地址自己丢给豆包，说“帮我部署项目”。
   - 截图中的网址：https://github.com/SZK01010101010101/tesla-rootssh
   - 核对：该仓库存在，项目说明为“特斯拉车机一键 Root + SSH 通道（Windows / macOS）”。

2. **第二插件：工具箱**
   - 说明：步骤同上。
   - 网址：https://github.com/jiahao2333/PlaidBox

3. **第三插件：CarPlay**
   - 说明：步骤同上。
   - 网址：https://github.com/XiaoMiku01/allplay-tesla

4. **第四插件：远程摄像头**
   - 说明：下面还有两个一样的，自选。
   - 网址：https://github.com/bzmaii/mcu-mods

5. **第五插件：阿童木车机 UI**
   - 网址：https://github.com/DooperJ/MCU2-Model-Manager

6. **第六插件：驾驶模式与相关补丁**
   - 说明：包含加速模式、牵引力滑块、TLSSC、自动换挡、AP 限速和 USS 十区，通过 GUI+VAPI 补丁实现。
   - 网址：https://github.com/ZZctines/tesla-infoz-drive-modes-tlssc

7. **第七插件：Intel MCU 远程摄像头**
   - 说明：在 Intel MCU 上解锁远程摄像头。
   - 网址：https://github.com/ZZctines/tesla-infoz-webcam-unlock
   - iOS 实时摄像头 IPA：
     - 截图中的网址：https://github.com/ZZctines/tesla-root-ios-live-camera-ipa
     - 核对备注：2027-01-01 核对时，上述 ZZctines 地址未找到对应公开仓库；同名公开仓库为 https://github.com/981773252/tesla-root-ios-live-camera-ipa
     - 说明：提供 Root 后在 iPhone 上打开远程实时摄像头功能栏的 IPA 安装包。

8. **第八插件：FSD 控制权限**
   - 说明：开放 FSD 控制权限（只有 UI，没法用）。
   - 网址：https://github.com/ZZctines/tesla-infoz-fsd-control

9. **第九插件：智能召唤范围**
   - 说明：把智能召唤的 1000m 范围放宽。
   - 网址：https://github.com/ZZctines/tesla-infoz-smart-summon-utils

10. **第十插件：剧场与视频**
    - 说明：包含剧场应用、所有档位都能播放视频、行驶中全屏。
    - 截图备注：群友反应刷了会频繁重启，估计和其他插件有冲突。
    - 网址：https://github.com/ZZctines/tesla-infoz-theater-video

11. **第十一：摄像头插件**
    - 网址：https://github.com/ZZctines/tesla-infoz-webcam-unlock
    - 备注：与第七插件中的摄像头解锁项目相同。

## 项目合集

- 说明：这个里面很多项目，包含上面好几个。
- ZZctines 仓库列表：https://github.com/ZZctines?tab=repositories

## 整理备注

- 保存日期：2027-01-01
- 本文件仅保存截图中的网址、顺序和说明，未下载或部署这些项目。
- 安装前应逐项核对车型、车机平台、固件版本和项目说明，并保留回退方法。
