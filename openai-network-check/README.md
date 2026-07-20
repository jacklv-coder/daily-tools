# OpenAI 网络体检

一个无需 API Key、直接运行在浏览器中的 OpenAI / Codex 网络质量检测页面。

## 能力

- 检测 ChatGPT、OpenAI API、认证服务与官网资源的基础连通性
- 连续采样 10 / 20 / 30 次，计算成功率、平均延迟、P50、P95、最大值与抖动
- 根据连通性、延迟和稳定性生成 0–100 分综合评分
- 获取当前公网出口 IP、地区和网络服务商
- 按代理路线名称保存最近 20 次结果，方便对比 Shadowrocket 节点
- 复制文本报告、导出 JSON
- 纯静态页面，数据只保存在浏览器 localStorage

## 在线使用

GitHub Pages：

`https://jacklv-coder.github.io/daily-tools/openai-network-check/`

## 局限

浏览器受到 CORS 和 Resource Timing 安全限制，本工具只能测量端到端总耗时，无法读取真实 HTTP 状态码，也不能拆分 DNS、TCP、TLS、TTFB 或运行 `codex exec`。这些指标需要配合本地检测服务实现。

## 本地运行

直接打开 `index.html`，或使用任意静态服务器：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080/openai-network-check/`。
