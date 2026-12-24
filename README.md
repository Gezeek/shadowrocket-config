# Shadowrocket 国内外分流配置

国内走直连，国外走代理，并加入 AWAvenue 秋风广告拦截。

## 导入

在 Shadowrocket「配置」页用下面的链接添加配置文件，选中它（带 ✔️），全局路由选「配置」：

```
https://raw.githubusercontent.com/Gezeek/shadowrocket-config/main/shadowrocket.conf
```

节点不在本仓库里，继续在首页添加订阅/节点；国外流量走首页当前选中的节点（`PROXY`）。

## 服务分组版（可选）

从 LOWERTOP `lazy_group.conf` 提取了服务分组（AI/YouTube/Netflix/Disney+/Max/Spotify/Telegram/Twitter/Facebook/TikTok/PayPal/Amazon/苹果/谷歌/微软/哔哩哔哩/游戏平台）和地区自动测速分组（香港/台湾/日本/新加坡/韩国/美国/德国，地区筛选已加入 HKC、sea、usf1、Latax、dero 线路名），规则集换成 SynlenceRule 并同样带广告拦截。想按服务切地区节点时导入这一版：

```
https://raw.githubusercontent.com/Gezeek/shadowrocket-config/main/shadowrocket-group.conf
```

两版二选一，不要同时启用。两版都带 `update-url` 指向本仓库，更新配置时自动拉取最新版。

## 规则顺序

1. 广告拦截：AWAvenue 规则集 → `REJECT`
2. 局域网：`Lan.list` + 私有 IP → `DIRECT`
3. 国外需代理域名：`Proxy.list` → `PROXY`
4. 国内域名：`China.list` → `DIRECT`
5. `GEOIP,CN` → `DIRECT`
6. `FINAL,PROXY`：其余全部走代理

## 来源

- 配置写法：[LOWERTOP/Shadowrocket](https://github.com/LOWERTOP/Shadowrocket) 使用手册及 `lazy.conf`
- 分流规则集：[SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule)
- 去广告规则：[TG-Twilight/AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)

去广告在配置内以 `RULE-SET` 引用 AWAvenue 的 RULE-SET 版规则（与 Shadowrocket 模块版同源同内容），不要再同时启用模块版，避免重复拦截。

## 更新

规则集均为远程引用，Shadowrocket 编译/更新配置时自动拉取最新版；本仓库只维护配置本身。
