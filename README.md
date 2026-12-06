# pboot-validator-core

`pboot-validator-core` 是 pboot 校验层的 Rust 内核，以编译扩展的形式提供
`pboot.validator.core`：schema 构造、校验器、序列化器与错误对象都在 Rust 侧完成，
Python 侧的 `pboot-validator` 负责模型构建、schema 生成与序列化管线。

编译产物是 `pboot.validator._core`，绑定的 Python 包是 `python/pboot`。

## 直接使用

*一般不需要直接用它：用 `pboot.validator` 即可，它内部调用这里。*

```py
from pboot.validator.core import SchemaValidator, ValidationError

v = SchemaValidator(
    {
        'type': 'typed-dict',
        'fields': {
            'name': {
                'type': 'typed-dict-field',
                'schema': {
                    'type': 'str',
                },
            },
            'age': {
                'type': 'typed-dict-field',
                'schema': {
                    'type': 'int',
                    'ge': 18,
                },
            },
            'is_developer': {
                'type': 'typed-dict-field',
                'schema': {
                    'type': 'default',
                    'schema': {'type': 'bool'},
                    'default': True,
                },
            },
        },
    }
)

r1 = v.validate_python({'name': 'Samuel', 'age': 35})
assert r1 == {'name': 'Samuel', 'age': 35, 'is_developer': True}

# 也可以直接校验 JSON
r2 = v.validate_json('{"name": "Samuel", "age": 35}')
assert r1 == r2

try:
    v.validate_python({'name': 'Samuel', 'age': 11})
except ValidationError as e:
    print(e)
    """
    1 validation error for model
    age
      Input should be greater than or equal to 18
      [type=greater_than_equal, context={ge: 18}, input_value=11, input_type=int]
    """
```

## 开发环境

需要：

1. **[Rust](https://rustup.rs/)** — stable（覆盖率统计用 nightly）
2. **[uv](https://docs.astral.sh/uv/getting-started/installation/)** — Python 包管理
3. **[git](https://git-scm.com/)**
4. **[make](https://www.gnu.org/software/make/)** — 开发命令入口（Windows 用 `nmake`）

### 起步

```bash
git clone git@gitee.com:pboot-org/pboot-validator-core.git
cd pboot-validator-core

# 安装依赖、装 pre-commit、构建开发版本
make install
```

验证安装：

```bash
make
```

`make` 会跑完整开发循环：格式化、构建、lint、测试。

### 常用命令

`make help` 列出全部命令，常用的：

```bash
make build-dev    # 开发期构建
make build-prod   # 优化过的构建，用于压测
make test         # 跑测试
make testcov      # 跑测试并生成覆盖率报告
make lint         # 跑 linter
make format       # 格式化 Python 与 Rust 代码
make all          # build-dev + format + lint + test
```

### 位置

* [`python/pboot/_pboot/`](./python/pboot/_pboot/) — Python 侧类型桩
* [`python/pboot/core_schema.py`](./python/pboot/core_schema.py) — core schema 定义
* [`tests/`](./tests) — 用法示例即测试

## 性能剖析

用 [`flamegraph`](https://github.com/flamegraph-rs/flamegraph)（Linux 上验证过），
`cargo install flamegraph` 安装。

`make build-profiling` 构建带调试符号的 release 版本。

```bash
flamegraph -- pytest tests/benchmarks/test_micro_benchmarks.py -k test_list_of_ints_core_py --benchmark-enable
```

`flamegraph` 会生成 `flamegraph.svg`。

## 发布

随 pboot-validator 一起发版。