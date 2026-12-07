---
layout: post
title: "CI 红了三次，第四次我才找到真正的原因"
date: 2026-12-07 09:30:00 +0800
categories: [engineering]
tags: [github-actions, ruff, ci, python]
---

一个只有 17 个文件的小项目，CI 连红三次。

值得写下来，因为**三次红的原因完全不同**，而且每次我都以为自己修对了。

---

## 第一次：一个没用的 import

第一次提交后，4 个 job（2 个系统 × 2 个 Python 版本）同时失败，耗时 1 分 27 秒。

原因是：

```python
from .prompts import PACKS, get_pack, render_prompt   # render_prompt 从未使用
```

`ruff check` 的 Pyflakes 规则报 **F401：导入但未使用**，一条就让命令 `exit 1`。

**耗时特征**：1 分 27 秒里，装依赖约 1 分钟，lint 2 秒就挂——
所以「测试根本没跑到」这件事，从耗时能看出来。

---

## 第二次：`license` 字段的格式换了

我把 `pyproject.toml` 里的：

```toml
license = { text = "MIT" }   # 旧写法
```

改成了：

```toml
license = "MIT"              # PEP 639 的 SPDX 字符串
```

这一版 **Install 步骤成功了**，但又挂在 Lint 上。

---

## 第三次：ruff 升级了默认规则集

这是最坑的一次。

我的 `pyproject.toml` 里写着：

```toml
dev = ["pytest>=8", "ruff>=0.5"]
```

`>=0.5` 意味着 CI 每次都会装**最新版**。而当时的 ruff 已经是 **0.17.6**，
它的默认规则集早就不是我以为的 `E4,E7,E9,F` 了，还包括：

- **B**（bugbear）
- **BLE**（blind except）
- **PYI**（类型存根风格）
- **UP**（pyupgrade）

于是报了 6 个错：

```
B008 x4   typer.Option(...) 出现在参数默认值里
PYI034    __enter__ 应返回 Self
BLE001    except Exception 太宽
```

### 怎么修的

**B008**：改成 Typer 推荐的 `Annotated` 写法，默认值也抽成模块级常量
（因为 `Path("output")` 本身也是个函数调用，照样会触发 B008）：

```python
# 改前
def gen(out: Path = typer.Option(Path("output"), help="...")):
    ...

# 改后
DEFAULT_OUTPUT_DIR = Path("output")

def gen(out: Annotated[Path, typer.Option(help="...")] = DEFAULT_OUTPUT_DIR):
    ...
```

**PYI034**：`typing.Self` 是 3.11 才有的，而项目支持 3.10。
不想为了一个注解引入 `typing_extensions` 运行时依赖，于是显式标注加 `noqa`：

```python
# `Self` needs typing_extensions on Python 3.10, which we do not want as a
# runtime dependency just for an annotation.
def __enter__(self) -> DrawThingsClient:  # noqa: PYI034
    return self
```

**BLE001**：这个 `except Exception` 是**故意的**——
批量任务里，一条坏任务不应该让整批停下来。所以保留，但把理由写在注释里：

```python
# Intentionally broad: one bad task must never abort the batch.
except Exception as exc:  # noqa: BLE001
```

然后**把 ruff 钉在次版本范围**：

```toml
dev = ["pytest>=8", "ruff>=0.17,<0.18"]
```

---

## 第四次：绿了

```
#7  success  4cc585d
#8  success  5931c56
#9  success  14204c0
```

4 个 job 全过，22 个测试全跑。

---

## 三条我后知后觉的教训

### 1. 别让 lint 工具版本浮动

`ruff>=0.5` 看起来很无害，实际上等于**把代码质量标准的决定权交给了上游**。
一次不发版的小改动，就能让你的 CI 从绿变红。

钉住次版本范围（`>=0.17,<0.18`），升级时是一个主动决策，而不是意外。

### 2. 失败信息在 job 日志里，不在结果页

结果页只有一个红叉。要点 `Show all jobs` → 选一个 job → 看**哪一步**是红的。

我这三次，第一次挂在 `Lint` 之前的 `Install`？不是——
**看步骤名就能排除一半的可能性**：

```
Set up job              success
actions/checkout        success
actions/setup-python    success
Install                 success    ← 依赖装好了
Lint                    failure    ← 问题在这
Test                    skipped
```

`Test: skipped` 说明测试根本没跑。所以「测试挂了」这个假设一开始就可以排除。

### 3. 本地跑一遍，比对着 CI 猜快十倍

CI 一次要 1.5 分钟，本地 `ruff check` 是 0.3 秒。

```bash
ruff check src tests
pytest -q
```

这两条命令我后来写在 `CONTRIBUTING.md` 第一行。

---

## 最后

顺便说一个副作用：`pytest` 在沙箱环境里会在**当前目录**建 `pytest-of-<用户名>/` 放临时文件，
我有一次把它一起提交了，26 个垃圾 png 进了仓库。

补一条 `.gitignore` 就好：

```gitignore
pytest-of-*/
.pytest_cache/
.ruff_cache/
```

**这类错误不丢人，丢人的是同一个错误犯两次。**
所以我把它们都写进了仓库的 `docs/IPAD-SETUP.md` 和这篇文里。
