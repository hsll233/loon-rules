# loon-rules

Loon rules and plugins.

## 小红书插件

### 1. 阻止上滑视频

允许从首页或搜索结果进入视频，但阻止视频详情页继续获取下一条视频。

**Raw 订阅链接**

```text
https://raw.githubusercontent.com/hsll233/loon-rules/main/XHS_Stop_Video_Swipe.plugin
```

**Loon 一键导入**

```text
loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fhsll233%2Floon-rules%2Fmain%2FXHS_Stop_Video_Swipe.plugin
```

### 2. 首页 / 推荐去视频

过滤 `/api/sns/v*/homefeed` 和 `/api/sns/v*/trending` 返回中的视频项目，让首页/推荐流不再显示视频。

**Raw 订阅链接**

```text
https://raw.githubusercontent.com/hsll233/loon-rules/main/XHS_Filter_Home_Videos.plugin
```

**Loon 一键导入**

```text
loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fhsll233%2Floon-rules%2Fmain%2FXHS_Filter_Home_Videos.plugin
```

## 使用要求

- Loon 已开启 MITM / HTTPS 解密。
- Loon CA 证书已安装，并在 iOS 的“证书信任设置”中开启完全信任。
- 更新插件后建议彻底关闭小红书后台，再重新打开测试。

两个插件可以独立订阅，也可以同时启用。

## G1 ACQ（Google One · Loon 非官方适配）

当前上游版本：`v7.14.0`（[GitLab 发布说明](https://gitlab.com/crhywun/g1-acq/-/releases/v7.14.0)）。原项目已迁移至 [GitLab](https://gitlab.com/crhywun/g1-acq)。本插件使用上游推荐的管理版响应及报告脚本，均固定引用 `v7.14.0`，报告请求开启正文读取以支持 POST 表单；保留既有 Loon 匹配范围和 MITM，不包含全局 UDP 443 阻断。

**Raw 订阅地址（旧文件名保留，原订阅可直接更新）**

```text
https://raw.githubusercontent.com/hsll233/loon-rules/main/G1-ACQ-Loon-v7.5.0.plugin
```

**Loon 一键导入**

```text
loon://import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Fhsll233%2Floon-rules%2Fmain%2FG1-ACQ-Loon-v7.5.0.plugin
```

升级后在 Loon 刷新原订阅与脚本，确保只启用一个 G1 ACQ 插件。保持既有 MITM 和证书信任配置，重新连接后用 Safari 打开 `https://one.google.com/g1-sku-report`，核对页面版本 `v7.14.0`，使用本机管理页查看映射和运行记录。新版提供五套预制模板、手动映射及 JSON 导出；默认映射与已有配置的行为见上游发布说明。旧安装版本 `v7.5.0` 已由用户实机验证加载和采集，新版 Loon 配置尚未在实机验证。替换次数和模板候选不等同于 App Store 实际可购买的商品或优惠资格。
