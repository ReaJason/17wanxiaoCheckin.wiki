> **只有需要自动化脚本和本机 app 共存的小伙伴才需要此教程抓取本机 device_id，一般而言绝大多数情况下支付宝小程序足以满足日常使用，无需抓取**

> 使用自动注册 device_id 程序即可获得 device_id，[点击下载](https://lingsiki.lanzouw.com/iQamDmt165i)

## 注意事项
- 抓包工具不限，只要能抓 https 即可

## 方式一
### 抓取环境
- 手机：android 10
- 抓包工具：Progress Telerik Fiddler Classic v5.0.20211.51073
- 完美校园版本： 3.6.3
### 抓包步骤
1. 按正常方式登录手机完美校园
2. 配置抓包环境（fiddle 此时能正常抓取手机 https 的包）
3. 手机杀掉完美校园后台，打开 fiddle 抓包，重新打开完美校园等待抓包
4. 找到请求地址为 https://vmcard.59wanmei.com/tsm_iface/app_service.action 的请求体（所需内容就是**请求体**中的 imei）

![启动完美校园](https://user-images.githubusercontent.com/48389642/203896982-e05530d0-f7fa-4384-8a4b-8cfff8372d13.png)

## 方式二
> 此方式只适用于 [全部应用] 中有 [校园卡] 这一项的小伙伴

![1](https://user-images.githubusercontent.com/48389642/203898783-0e52d3bf-21c1-448a-a622-b35aa44c0c8f.jpg)

### 抓取环境
- 手机：android 10
- 抓包工具：Progress Telerik Fiddler Classic v5.0.20211.51073
- 完美校园版本： 3.6.3
### 抓包步骤
1. 按正常方式登录手机完美校园，打开全部应用
2. 打开 fiddle 抓包
3. 点击校园卡，等待抓包
4. 找到请求地址为 http://server.17wanxiao.com/YKT_Interface/xyk ，且请求体中 method 这一项为 WX_BASE_INFO 的响应体（所需内容就是**响应体**中的 deviceId）

![校园卡](https://user-images.githubusercontent.com/48389642/203898972-38434cea-1d61-4ae0-ae5b-9c0b036ab6e3.png)

## 方式三
1. 按正常方式登录手机完美校园，打开全部应用
2. 打开 fiddle 抓包
3. 点击校园卡，等待抓包
4. 找到请求地址为 http://server.17wanxiao.com/YKT_Interface/xyk ，且请求体中 method 这一项为 WX_BASE_INFO 的响应体（所需内容就是**响应体**中的 deviceId）

![校园卡](https://user-images.githubusercontent.com/48389642/203898972-38434cea-1d61-4ae0-ae5b-9c0b036ab6e3.png)

## 方式三
> 此方式只适用于设备能使用 xposed 模块

博客链接 -> [https://reajason.github.io/2021/04/18/17wanxiaoHookGetDeviceId/](https://reajason.github.io/2021/04/18/17wanxiaoHookGetDeviceId/)