# 在 Cloudflare Worker 上部署 location-picker（零成本、免服务器）

不想租 VPS、不想配置证书？用 Cloudflare Worker + Workers KV 跑这个选点服务，全免费额度内、自带 HTTPS、全球加速。

> 与同目录 `server.js` 功能完全等价，只是把磁盘持久化换成 Workers KV、`http.createServer` 换成 `fetch` handler。两套方案可以并存，按需选一。

## 前置条件

- 一个 Cloudflare 账号（免费注册即可，Workers 免费额度：**10 万次请求/天**，对个人选点绰绰有余）
- 本机装 Node.js（任意较新版本，能用 npm 即可）

## 四步部署

### 1. 装 wrangler 并登录

```bash
npm install -g wrangler
wrangler login        # 浏览器弹窗授权
```

### 2. 创建 KV namespace

```bash
cd location-picker
wrangler kv:namespace create LOC
```

返回里会有一个 `"id": "xxxxxxx"`，把它复制到 `wrangler.toml` 里的：

```toml
[[kv_namespaces]]
binding = "LOC"
id = "在此填刚返回的 id"
```

（本地 `wrangler dev` 调试想用独立的 KV，可以再建一个预览空间：`wrangler kv:namespace create LOC --preview`，填到 `preview_id`。嫌麻烦不填也行，本地会自动用一次性存储。）

### 3. 设置 TOKEN 密钥

```bash
wrangler secret put TOKEN
# 回车后粘贴一段随机串，比如 openssl rand -hex 24 生成的
```

> 本地 `wrangler dev` 想用同一密钥，复制 `.dev.vars.example` 为 `.dev.vars` 把 TOKEN 填进去（已被 `.gitignore` 忽略，不会入库）。

### 4. 部署

```bash
wrangler deploy
```

成功后会输出：

```
Published ios-location-picker
  https://ios-location-picker.<你的子域>.workers.dev
```

这就成了。浏览器打开：

```
https://ios-location-picker.<你的子域>.workers.dev/?token=你的TOKEN
```

点地图选点 → 按「保存定位」即可。

## 给代理软件配置 configUrl

把模块 / 插件 `argument=` 末尾的 `configUrl` 改为：

```
&configUrl=https://ios-location-picker.<你的子域>.workers.dev/loc.json?token=你的TOKEN
```

> 不带端口、不带 https 证书路径，Worker 自动 HTTPS。其余步骤（信任 CA、关开定位刷缓存）与 VPS 方案完全一致，见 [使用教程.md](../使用教程.md)。

## Loon 用户专属补充

本项目已为 Loon 做好 `[Argument]` 表单适配——`ios-location-spoofer.lnplugin` 里用 `[Argument]` 段声明了一组参数，Loon 导入后会自动在插件页显示成可填表单，**不要再手写 `latitude=...&longitude=...` 字符串参数**。

1. Loon → 设置 → 插件 → 添加插件，贴入 [`ios-location-spoofer.lnplugin`](../ios-location-spoofer.lnplugin)（或 GitHub raw 导入），启用。HTTPS 解密 + 信任 CA 证书 + 四个拦截 hostname 与 Shadowrocket 步骤一致。
2. 点进这条插件，参数区会列出：纬度 / 经度 / 海拔 / 水平精度 / 垂直精度 / 出错放行 / 调试日志 / configUrl。
3. 走这个 Worker 选点服务时，**只要在 `configUrl` 一栏填**：
   ```
   https://ios-location-picker.<你的子域>.workers.dev/loc.json?token=你的TOKEN
   ```
   前面的纬度/经度/海拔留作兜底静态值（KV 还没数据或请求超时时代替用）。`failOpen` 建议开，`debug` 排查时再开。

> Loon 把 `$argument` 以**对象**注入脚本（`$argument.latitude` 这种取法），与 Shadowrocket 的字符串参数形态不同。`location-spoofer.js` 已做双路兼容——同一份脚本两平台通用。

闭环：浏览器开 Worker 地图页选点 → 保存 → iPhone 关定位 10 秒再开 → 打开地图/天气触发 → Loon 拦截并用 `/loc.json` 里的坐标改写回包 → 定位变更生效（可能需重试几次，因 Apple 有缓存）。

## 想换域名？

进 Cloudflare 控制台 → Workers & Pages → 你的 Worker → Settings → Triggers → Custom Domains，加一个自己的域名（如 `pick.你域名.com`），改完后把 `configUrl` 里的链接同步换掉即可。

## 常用命令速查

| 操作 | 命令 |
|------|------|
| 本地调试 | `wrangler dev` |
| 部署上线 | `wrangler deploy` |
| 看 Token 配置 | `wrangler secret list` |
| 改 TOKEN | `wrangler secret put TOKEN` 再 deploy |
| 看实时日志 | `wrangler tail` |

## 限制说明

- **Workers KV 最终一致**：单点写入后全球传播通常在 1 分钟内，对个人选点「保存一次，用很久」的场景完全够用。若你打算高频连续切点（每秒换），适合改用 Durable Object / D1，但本项目不涉及。
- **请求体大小**：`/set` 接收的是小 JSON，远低于 KV 单项 25 MiB 上限，无忧。