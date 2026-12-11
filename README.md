# inote-zht

INOTE / AstroDX 主站的 **繁體中文** 站点发布仓库。语言代码为 `zht`，页面的 HTML 语言标签为 `zh-Hant`。

## 仓库用途

- 站点源码、翻译、曲库处理和页面逻辑统一维护在 [AdingApkgg/adx-dl](https://github.com/AdingApkgg/adx-dl)，此仓库不是另一个源码分叉。
- 单语静态站点将通过 GitHub Actions artifact 发布到本仓库的 GitHub Pages。Git 历史只保留说明和发布配置，不提交生成的静态文件。
- 问题反馈或翻译改进请到 [主仓库 Issues](https://github.com/AdingApkgg/adx-dl/issues)。

繁中独立站：[adxdls-zht.saop.cc](https://adxdls-zht.saop.cc/)。简中入口：[adxdls.saop.cc](https://adxdls.saop.cc/)。

## 发布

- 域名决定页面语言。本站直接使用 `/`、`/guide` 和 `/charts/...`，不加语言路径前缀。
- 本仓 GitHub Pages 绑定 `adxdls-zht.saop.cc`；Cloudflare 中这条 CNAME 指向 `gh.saop.cc`，启用代理，沿用主站的 DNS 接法。
- 源仓从同一份目录快照生成九个独立产物。本仓的 **Verify or deploy inote Pages** 只读取本站产物，默认只验包；目标域名和 Pages 就绪后才显式部署。
- 在线上生效前，不把 `github.io` 的仓库子路径当作本站地址。配置与回滚见[发布手册](https://github.com/AdingApkgg/adx-dl/blob/main/scripts/ci/inote-pages/README.md)（随源仓分站构建流程落地）。
