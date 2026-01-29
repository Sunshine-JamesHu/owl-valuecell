# 指南

## AI

1. 在本项目中使用 "中文" 做为沟通语言
2. 本项目中 AI 不能推送我的代码，所有代码均需要用户进行推送

## Python 编程

### Python 环境

* 包管理器：uv
* 虚拟环境：`./python/.venv`
* 测试命令：`uv run pytest`

### 导入

* 避免内联导入，除非需要解决循环依赖。
* 如果从单个模块导入超过三个名称，优先使用限定导入：
  * 推荐：`import pathlib; pathlib.Path, pathlib.PurePath`
  * 避免：`from pathlib import Path, PurePath, PurePosixPath, ...`
* 推迟对 `__init__` 和 `__all__` 的更改，直到 API 稳定。
* 仅在类型提示需要时使用 TYPE_CHECKING 进行导入。

```python
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from mypkg.schemas import AgentConfig
```

### 运行时检查

* 避免过度使用 `getattr`、`hasattr` 和运行时类型检查。
* 如果对象是 pydantic `BaseModel`，优先使用其验证属性和类型注解，而非在运行时探测属性。
* 依赖 pydantic 验证、模型验证器和类型提示；在适当的情况下优先使用 `TypedDict` 或 `Protocol` 进行结构化类型定义。
* 当运行时检查必要时，使其显式、最小化并有良好文档，以便清楚地说明守护的原因。

### 异步优先设计

* 为 I/O 密集型工作优先使用异步 API。
* 使用 asyncio 或 anyio；对于 HTTP，优先使用 httpx（异步客户端）。
* 确保清晰的异步边界：公共 API 和 I/O 路径应该是异步的。
* 仅在需要时提供最小的同步适配器，并记录它们。

```python
import asyncio
from loguru import logger
import httpx

async def fetch_agent_state(url: str, timeout_s: float) -> dict:
    """从远程端点获取代理状态。"""
    async with httpx.AsyncClient(timeout=timeout_s) as client:
        resp = await client.get(url)
        resp.raise_for_status()
        data = resp.json()
        logger.info("从 {url} 获取状态", url=url)
        return data

def fetch_agent_state_sync(url: str, timeout_s: float) -> dict:
    """同步适配器。优先使用异步变体。"""
    return asyncio.run(fetch_agent_state(url, timeout_s))
```

### 日志记录

* 使用 loguru；占位符必须使用 {} 而非 %。
* 在 info 级别记录关键事件；避免过度日志记录。
* 不要记录敏感数据。
* 谨慎使用 `logger.exception`：仅对真正需要堆栈跟踪进行调试的意外错误使用。对于预期或可恢复的错误，优先使用 `logger.warning` 或 `logger.error` 并附上显式上下文。
* 对于可恢复问题、降级状态或操作可以在错误后继续的情况，优先使用 `logger.warning`。

```python
from loguru import logger

def process_items(items: list[str]) -> int:
    """处理项目并返回计数。"""
    count = len(items)
    logger.info("处理 {count} 个项目", count=count)
    # ...
    logger.info("已处理 {count} 个项目", count=count)
    return count

# 良好：预期错误，使用 warning 并提供上下文
async def send_notification(msg: str) -> None:
    """发送通知；失败时记录警告（非关键）。"""
    try:
        await notify_service(msg)
    except NetworkError as exc:
        logger.warning("通知失败，继续执行：{err}", err=str(exc))

# 良好：意外错误需要调查，使用 exception
async def critical_operation() -> None:
    """执行不应失败的关键操作。"""
    try:
        await process_critical_data()
    except Exception:
        logger.exception("关键操作意外失败")
        raise
```

### 类型提示和注释

* 在公共和内部 API 上添加类型提示。
* 注释和文档字符串应使用英文，解释"为什么"而不仅仅是"是什么"。
* 在适当的地方使用 Protocol、TypedDict 或 pydantic 模型。
* 避免过度使用字面量字典访问（例如，到处使用 `obj['key']`）；优先使用类型化结构，如 `dataclass`、pydantic 模型或 `TypedDict`，以获得更清晰的契约和更好的类型安全。

### 错误处理

* 将 try-except 深度保持在最多两层。
* 捕获特定异常。必要时使用上下文重新抛出。
* 优先使用显式 None 检查和守护子句，而非广泛的异常使用。

```python
import json
from loguru import logger

def parse_payload(raw: str) -> dict:
    """解析负载；已知格式错误时返回空字典。"""
    try:
        data = json.loads(raw)
    except json.JSONDecodeError as exc:
        logger.info("无效的 JSON：{err}", err=str(exc))
        return {}
    return data
```

### 结构和大小

* 避免嵌套函数；在模块级别提取辅助函数。
* 函数保持在 200 行以下。拆分为命名良好的辅助函数。
* 避免超过 10 个参数的函数；优先将参数包装在结构体或对象中。
* 分离关注点：I/O、解析、业务逻辑和编排。

### 字符串和字面量

* 避免长字符串字面量；将行保持在 100 字符以下。
* 避免魔术数和临时字符串字面量。集中管理常量。

```python
# constants.py
DEFAULT_TIMEOUT_S: float = 10.0
MAX_RETRIES: int = 3
```

### 布尔逻辑

* 在 or 可能对 0、空或 False 有意义的地方要小心。
* 优先使用显式检查：

```python
# 推荐
value = user_value if user_value is not None else default

# 避免
value = user_value or default
```

### 模块和包布局

* 将代理核心、适配器和实用程序分组到单独的模块中。
* 保持公共表面较小。延迟 `__init__` 中的重新导出直到稳定。
* 如果出现循环依赖，将共享合约重构为精简的共享模块（例如，interfaces.py 或 contracts.py）。
