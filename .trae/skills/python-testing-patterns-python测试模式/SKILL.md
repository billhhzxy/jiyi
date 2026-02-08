---
name: Python Testing Patterns  Python测试模式
description: 使用 pytest、fixture、模拟、参数化和测试驱动开发实践，在 Python 中实施健壮测试策略的全面指南。
---

# Python Testing Patterns (Python测试模式)

> 本技能定义了在 Python 项目中实施自动化测试的标准流程和代码范例。

## 核心原则
- **每个测试只验证一个行为**：确保失败原因清晰，易于定位问题。
- **AAA 模式 (Arrange, Act, Assert)**：准备数据、执行操作、验证结果。
- **测试独立性**：确保测试之间不共享状态，不依赖运行顺序。

---

## 常用 pytest 模式

### 1. 基础结构 (Basic Structure)
用于简单的逻辑验证。
```python
import pytest

def test_function():
    """基础功能验证示例"""
    result = func(2, 3)
    assert result == 5
```
### 2. Fixtures (设置与清理)
> **用于数据库连接、文件操作或昂贵资源的初始化。**
@pytest.fixture
> **

```
@pytest.fixture
def db():
    # Setup: 初始化资源（例如连接你的 MySQL demo1）
    database = Database("mysql://root:123456@localhost:3306/demo1")
    database.connect()
    yield database  # 将对象提供给测试用例
    # Teardown: 测试结束后自动清理，防止资源泄露
    database.disconnect()
```

### 3. 参数化测试 (Parameterized)
使用同一套逻辑测试多组输入输出，适合验证模型在不同参数下的表现。

```
@pytest.mark.parametrize("a, b, expected", [
    (2, 3, 5),
    (0, 0, 0),
    (-1, 1, 0)
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

### 4. Mocking (模拟外部依赖)

用于模拟网络请求或 API，避免测试依赖外部不稳定环境。

```
from unittest.mock import patch

@patch("requests.get")
def test_api_call(mock_get):
    # 配置模拟返回值
    mock_get.return_value.json.return_value = {"status": "success"}
    result = call_my_api()
    assert result["status"] == "success"
    mock_get.assert_called_once()
```

------

## 触发场景

- 当用户要求“编写单元测试”、“提高代码覆盖率”或“验证 Python 逻辑”时，自动应用此风格。
有需要修改的吗