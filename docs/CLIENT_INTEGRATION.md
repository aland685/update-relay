# Python 客户端接入指南

## 1. 接入思路

当客户端直接请求 `https://api.github.com/repos/{owner}/{repo}/releases/latest` 或从 GitHub Releases 下载安装包时，国内网络环境容易出现连接超时或下载缓慢。

接入 **Update Relay** 后，可实现：
- **优先直连 GitHub**（`timeout=5` 秒快速探测）；
- **5 秒超时或请求失败时自动切换到自建中转站**（例如 `https://relay.example.com`）：
  - 版本检查接口：`https://relay.example.com/repos/{owner}/{repo}/releases/latest`（返回与 GitHub 完全兼容的 JSON，且 `assets[*].browser_download_url` 已自动改写为中转站直链）；
  - 文件下载：`browser_download_url` 若已是中转站链接则直接流式下载；若直连阶段拿到了 GitHub 原生链接但下载失败，也可自动回退到 `{relay_base_url}/dl/{owner}/{repo}/{tag}/{filename}`。

## 2. 配置项示例

```python
DEFAULT_UPDATER_CONFIG: dict[str, str] = {
    "github_repo": "octocat/hello-world",
    "relay_base_url": "https://relay.example.com",
    "mirror_prefix": "",
    "app_asset_name": "app-update.zip",
    "installer_prefix": "App-Setup-v",
}
```

## 3. 完整接入示例

可直接参考 [updater_relay_patch.py](../examples/updater_relay_patch.py) 中的 `fetch_latest_release_with_relay` 与 `download_asset_with_relay` 实现，将其集成到客户端更新模块中即可。
