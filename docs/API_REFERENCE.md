# douyin-mcp-server 公共接口文档

本文件汇总 `douyin-mcp-server` 项目的全部公开组件、函数与 MCP 接口，帮助使用者快速理解数据流、依赖条件及最佳实践。示例默认使用 Python 3.10+。

## 目录
- 环境与运行方式
- 核心类 `DouyinProcessor`
- MCP 工具 (`@mcp.tool`)
- MCP 资源 (`@mcp.resource`)
- MCP 预设提示 (`@mcp.prompt`)
- 命令行入口 `main`
- 常见问题与排错

## 环境与运行方式

- **运行命令**：`uvx douyin-mcp-server` 或 `python -m douyin_mcp_server`
- **最低 Python 版本**：3.10
- **关键依赖**：`mcp`、`requests`、`ffmpeg-python`、`tqdm`、`dashscope`
- **外部工具**：本地需可执行 `ffmpeg`
- **必备环境变量**：
  - `DASHSCOPE_API_KEY`（仅当调用语音转写相关接口时必需）

### MCP 集成示例

```json
{
  "mcpServers": {
    "douyin-mcp": {
      "command": "uvx",
      "args": ["douyin-mcp-server"],
      "env": {
        "DASHSCOPE_API_KEY": "your-dashscope-api-key"
      }
    }
  }
}
```

## 核心类 `DouyinProcessor`

`douyin_mcp_server.server.DouyinProcessor` 封装了抖音链接解析、媒体下载与文本转写的核心流程。MCP 工具在内部短期创建此类的实例。

### 初始化

- **签名**：`DouyinProcessor(api_key: str, model: Optional[str] = None)`
- **参数**：
  - `api_key`：阿里云百炼 API 密钥，用于语音识别；若仅需解析链接，可传入空字符串。
  - `model`：可选，默认 `paraformer-v2`。
- **副作用**：创建独立的临时目录缓存视频、音频及转写结果；生命周期结束会自动清理。

### `parse_share_url`

- **签名**：`parse_share_url(share_text: str) -> dict`
- **用途**：从包含分享链接的文本中解析出视频 ID、标题和无水印播放地址。
- **返回**：`{"url": str, "title": str, "video_id": str}`。
- **异常**：找不到有效链接或抖音页面结构变更时抛出 `ValueError`/`Exception`。
- **示例**：

```python
from douyin_mcp_server.server import DouyinProcessor

processor = DouyinProcessor(api_key="")
video_info = processor.parse_share_url("8.76 xxxxx 复制此链接打开抖音，看看@用户 的视频！")
print(video_info["url"])
```

### `download_video`

- **签名**：`async download_video(video_info: dict, ctx: Context) -> pathlib.Path`
- **用途**：按进度异步下载无水印视频至处理器临时目录。
- **参数**：
  - `video_info`：来自 `parse_share_url` 的数据。
  - `ctx`：`mcp.server.fastmcp.Context`，用于日志与进度反馈。
- **返回**：视频本地路径。
- **示例**：

```python
import asyncio
from types import SimpleNamespace
from douyin_mcp_server.server import DouyinProcessor


class DummyContext(SimpleNamespace):
    async def report_progress(self, current: int, total: int):
        pass

    def info(self, message: str):
        print(message)


async def main():
    processor = DouyinProcessor(api_key="")
    info = processor.parse_share_url("抖音分享文本…")
    path = await processor.download_video(info, ctx=DummyContext())
    print(path)


asyncio.run(main())
```

### `extract_audio`

- **签名**：`extract_audio(video_path: Path) -> Path`
- **用途**：通过 `ffmpeg` 从视频中提取 MP3 音频。
- **返回**：生成的音频文件路径。
- **异常**：`ffmpeg` 执行失败时抛出 `Exception`。

```python
from pathlib import Path

audio_path = processor.extract_audio(Path("/tmp/douyin.mp4"))
```

### `extract_text_from_video_url`

- **签名**：`extract_text_from_video_url(video_url: str) -> str`
- **用途**：调用阿里云百炼异步转写 API，直接对公网视频 URL 进行语音识别，返回首个识别文本。
- **前置条件**：实例化时需提供有效 `api_key`；环境变量 `DASHSCOPE_API_KEY` 亦会被设置。
- **返回**：识别出的完整文本，若未识别到内容则返回 "未识别到文本内容"。

```python
processor = DouyinProcessor(api_key="sk-xxx")
text = processor.extract_text_from_video_url("https://v.douyin.com/.../play" )
```

### `cleanup_files`

- **签名**：`cleanup_files(*file_paths: Path) -> None`
- **用途**：安全删除指定临时文件；不存在的路径会被忽略。

## MCP 工具 (`@mcp.tool`)

所有工具在 `douyin_mcp_server.server` 中注册，由 `FastMCP` 暴露给兼容客户端。

### `get_douyin_download_link(share_link: str) -> str`

- **功能**：解析无水印下载链接并返回 JSON 字符串。
- **使用场景**：仅需快速获取下载地址；不依赖 API 密钥。
- **响应示例**：

```json
{
  "status": "success",
  "video_id": "7345...",
  "title": "作品标题",
  "download_url": "https://v3-web.douyinvod.com/...",
  "usage_tip": "可以直接使用此链接下载无水印视频"
}
```

### `extract_douyin_text(share_link: str, model: Optional[str] = None, ctx: Context = None) -> str`

- **类型**：异步工具（由 MCP 框架管理协程）。
- **功能**：完成解析、语音转写、文本返回的全流程。
- **必要条件**：`DASHSCOPE_API_KEY` 必须配置；可选 `model` 参数覆盖默认模型。
- **客户端调用建议**：在调用前将分享链接原文粘贴到参数中，等待工具日志提示直至完成。
- **错误处理**：出现异常时会在 MCP 日志中调用 `ctx.error`，并向调用方抛出 `Exception`。

### `parse_douyin_video_info(share_link: str) -> str`

- **功能**：解析视频基本信息并返回 JSON 字符串。
- **用途**：在不触发下载或转写的情况下查看 `video_id` 与标题。

## MCP 资源 (`@mcp.resource`)

### `douyin://video/{video_id}`

- **入参**：`video_id`（抖音作品 ID）。
- **功能**：通过构造分享链接后复用 `parse_share_url` 获取作品标题与下载地址。
- **返回**：JSON 字符串，字段同 `parse_share_url`。
- **示例**：在客户端资源面板输入 `douyin://video/7345...` 即可获取信息。

## MCP 预设提示 (`@mcp.prompt`)

### `douyin_text_extraction_guide()`

- **目的**：向客户端提供图文指南，说明环境变量配置、工具功能及注意事项。
- **返回**：多段 Markdown 文本，可直接展示给最终用户。

## 命令行入口 `main`

- **定义位置**：`douyin_mcp_server.server.main`
- **作用**：调用 `FastMCP.run()` 启动服务器；同时在 `pyproject.toml` 中注册为控制台脚本 `douyin-mcp-server`。
- **示例**：

```bash
uvx douyin-mcp-server
# 或
python -m douyin_mcp_server
```

启动后，兼容 MCP 的客户端即可通过本地端口与工具通信。

## 常见问题与排错

- **无法解析链接**：确认分享文本包含完整的 `http`/`https` 链接；若抖音网页结构调整，可通过更新到最新版本解决。
- **语音识别报错 `未设置环境变量`**：确保在运行环境中设置 `DASHSCOPE_API_KEY`。
- **`ffmpeg` 相关错误**：检查系统是否安装 `ffmpeg` 并位于 `PATH`；或在服务器启动前通过包管理器安装。
- **转写结果为空**：阿里云百炼 API 可能未识别到语音，可重试或更换模型。
- **临时文件未清理**：一般会在 `DouyinProcessor` 析构时删除，如需强制清理可手动调用 `cleanup_files` 或关闭进程后检查临时目录。

