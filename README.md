# TVBox 学习类视频源仓库

本仓库基于 TVBox 影视源收集流程，独立维护**指定内容方向**（学习类）的视频源配置。

## 使用方式

在 OK影视 / EasyBox / 影视仓等 TVBox 系播放器中，配置地址填写：

```
https://cdn.jsdelivr.net/gh/swxchat/tvbox-learning@main/tvbox_config.json
```

## 配置说明

- 格式：标准 TVBox JSON 对象（`{"sites": [...]}`）
- 每个源验证标准：API 实际请求返回 JSON 且 `total > 0`
- 只收录经过验证的可用源，拒绝失效源

## 更新频率

每两周（每月 1 日、15 日 09:00）自动执行：
1. 多渠道搜索新源（GitHub、Gitee、社区文章、网页搜索）
2. 逐个验证 API 可用性
3. 去重合并到配置文件
4. 上传 GitHub 并通过 CDN 验证
5. 邮件通知（suweixin2023@outlook.com）

## 目录结构

- `tvbox_config.json` — 主配置文件（播放器直接使用）
- `sources.json` — 全部候选源数据（含失效源，仅供参考）
- `README.md` — 本文件

> AI生成
