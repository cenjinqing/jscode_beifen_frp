# 备份备注

> 本文件由备份流程添加，仅记录来源、用途与当前审计状态，不代表安全审计结论。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/fatedier/frp |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_frp |
| 关系 | fork，默认分支 dev |
| 许可证 | Apache-2.0 |
| 星标 | 111,116（2026-12-09 查询） |
| 仓库体积 | 约 32.5 MB |

## 审计状态

**尚未进行后门 / 恶意代码审查**，当前仅为原样备份。使用前建议先做一次静态审查，重点看依赖、外发域名、启动钩子与遥测上报。

## 用途与要点

- 内网穿透反向代理：frps 部署在有公网 IP 的服务器，frpc 跑在内网机器，支持 TCP/UDP/HTTP/HTTPS 与 P2P 模式。
- 需自备公网服务器；注意 frpc 配置中的 token 与端口范围

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/fatedier/frp.git
git fetch upstream && git merge upstream/dev
```
