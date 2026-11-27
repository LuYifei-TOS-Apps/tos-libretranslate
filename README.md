# LibreTranslate for TOS

LibreTranslate translates text on your NAS. This package loads the English and Spanish language pair to limit model storage and startup memory.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. The first start can take longer if the models need to download.
2. Open LibreTranslate from the TOS desktop or visit `http://<NAS IP>:18885` from a trusted network. Enter text and choose the source and target languages.
3. API clients can call the same service at `/translate`. This package starts without API keys. Restrict access to intended clients.

The Docker volume named `models` in the Compose project stores downloaded models. Preserve it to reuse the same model files after replacing the container.

## TOS 使用说明

LibreTranslate 在 NAS 上翻译文本。此安装包载入英语与西班牙语模型，以减少模型占用的空间和启动内存。

1. 在安装了 Docker Engine 的 TOS 7 上选择适合 NAS 架构的安装包。首次启动若需下载模型，等待时间会较长。
2. 从 TOS 桌面打开 LibreTranslate，或在可信网络内访问 `http://<NAS IP>:18885`。输入文本，选择源语言和目标语言。
3. API 客户端可向同一服务的 `/translate` 发送请求。此包启动时不要求 API 密钥，请限制为指定客户端访问。

Compose 项目中名为 `models` 的 Docker 卷存放下载的模型。保留该卷，重建容器后便可继续使用同一份模型文件。

[隐私政策 / Privacy policy](PRIVACY.md) · [上游项目 / Upstream](https://github.com/LibreTranslate/LibreTranslate) · [API 文档 / API documentation](https://docs.libretranslate.com/api/)
