# TVBox / 影视仓 在线点播源

不依赖本地包的点播配置，直接在播放器里填地址即可。生成日期：2026-12-10。

## 地址

| 版本 | 条目 | 说明 |
|---|---:|---|
| `tvbox-lite.json` | 214 | 精简版，只收本机实测「可用/可达」的源，加载快 |
| `tvbox-full.json` | 950 | 完整版，含大量需在播放器内运行的 jar 蜘蛛源，覆盖更全 |

推荐线路（任选其一，二选一即可，别同时加两份）：

```
https://raw.githubusercontent.com/tianxieXZ/tvbox-config/main/tvbox-lite.json
```

```
https://cdn.jsdelivr.net/gh/tianxieXZ/tvbox-config@main/tvbox-lite.json
```

国内网络访问 raw 不畅时用加速：

```
https://ghproxy.net/https://raw.githubusercontent.com/tianxieXZ/tvbox-config/main/tvbox-lite.json
```

完整版把文件名换成 `tvbox-full.json` 即可。

## 用法

可视TV / 影视仓 首页 →「配置」（或仓库地址）→ 粘贴上面的地址 → 确定。

## 说明

- 配置内已去除全部本地依赖（`127.0.0.1`、`clan://`、`file://`），骨架 spider 指向公网 `danmu.jar`。
- 依赖本地 json 的单站源（MaooXB2 / xBPQ / Bilibili 等）无法上线，这部分继续用本地包版本。
- 数据来源为 2024 年 6 月的本地包，部分远程接口可能已失效，播放失败先换同名源或换解析。
