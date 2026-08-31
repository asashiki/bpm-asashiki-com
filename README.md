# 死了没？

**打开一个网页，就能看最近的心率、睡眠和设备在线状态。**

这是一个只读的个人健康仪表盘，不修改任何健康数据，也没有复杂的管理后台。

**[打开在线页面 →](https://bpm.asashiki.com)**

## 页面里有什么

- 最近 24 小时与 7 天的健康摘要
- 最新心率记录与睡眠记录
- 当前设备状态

数据直接读取自 `https://link.asashiki.com`：

- `/api/devices/health/summary?hours=24`
- `/api/devices/health/summary?hours=168`
- `/api/devices/health/records?type=heart_rate&hours=24&limit=8`
- `/api/devices/health/records?type=sleep&hours=168&limit=4`
- `/api/devices/current`

本地预览：

```bash
python3 -m http.server 4173 -d /home/asashiki/bpm-asashiki-com
```

Cloudflare Pages 发布：

```bash
cd /home/asashiki/bpm-asashiki-com
npm run deploy
```
