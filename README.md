# OhMyClash

> 越是常用越要细分，不常用只保证可用。

## 配置文件

使用方法：复制链接，导入或上传到代理客户端

```txt
https://raw.githubusercontent.com/Mugzx/oh-my-clash/main/config.yaml
```

<details>
<summary>国内加速链接</summary>

```txt
https://cdn.jsdmirror.com/gh/Mugzx/oh-my-clash@main/config.yaml
```

</details>

### 备注

> [!WARNING]
> - DNS配置和路由规则是配套的，非必要不要破坏正常分流
> - 规则为 `rule-set` 模式，使用 `domain` 与 `ipcidr` 格式，不引用 Geodata（避免臃肿）

## 介绍

### 内置策略组

- `默认代理`
- `自动选择`
- `负载均衡`
- `AI`
- `Games`
- `GitHub`
- `Google`
- `Microsoft`
- `Telegram`
- `X`
- `YouTube`
- `手动选择`
- `本地直连`
- `广告拦截`
- `漏网之鱼`

### 内置节点组

> _所有组均为手动选择 (select)，内部包含对应的「自动选择」策略组和「负载均衡」策略组_

- `香港`
- `日本`
- `新加坡`
- `美利坚`

> _自动排除非国家或地区的信息节点_

- `低倍率节点`
- `高倍率节点`

> 自动识别节点倍率，并分别归类为独立节点组：
> - 低倍率节点（倍率 ≤0.9）
> - 高倍率节点（倍率 >1）

- `其它节点`

> _一般未匹配到地区组的节点节点将归类至 「其他节点」，最后回退到 REJECT_

## 致谢

感谢以下项目以及所有上游项目

- [YiXuanZX/rules](https://github.com/YiXuanZX/rules)
- [appshubcc/bett-rules](https://github.com/appshubcc/bett-rules)
- [217heidai/adblockfilters](https://github.com/217heidai/adblockfilters)
- [aaANDkk/Qure_Style_SVG](https://github.com/aaANDkk/Qure_Style_SVG)
- [AIsouler/MyClash](https://github.com/AIsouler/MyClash)
- [jsdmirror/JSDMirror](https://github.com/jsdmirror/JSDMirror)
