# cxg

个人规则资源仓库，供 Surge / Quantumult X 引用。

## 目录

- `Surge/` — Surge 规则集
- `QuantumultX/` — Quantumult X 资源（暂空）

## Surge/AWAvenue-Ads-Rule-Surge-RULE-SET-Only.Ads.list

广告拦截规则集，来源为上游项目 [TG-Twilight/AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) 的 Surge RULE-SET Only.Ads 版本。

- 通过 GitHub Actions 每天自动同步上游最新版（北京时间 06:00，有变化才提交）
- 同步时做一处修改：将行首的 `DOMAIN,` 全部改写为 `DOMAIN-SUFFIX,`，以覆盖子域名；其余内容与上游一致，文件头保留上游的标题、版本与主页信息

引用链接：

```
https://raw.githubusercontent.com/wabccb/cxg/main/Surge/AWAvenue-Ads-Rule-Surge-RULE-SET-Only.Ads.list
```

Surge 配置示例：

```
RULE-SET,https://raw.githubusercontent.com/wabccb/cxg/main/Surge/AWAvenue-Ads-Rule-Surge-RULE-SET-Only.Ads.list,REJECT-NO-DROP,pre-matching,extended-matching
```

## 许可

上游 AWAvenue Ads Rule 以 GNU General Public License v3.0 发布，本仓库中的同步副本及上述修改同样遵循 GPL-3.0，许可全文见 [LICENSE](LICENSE)。
