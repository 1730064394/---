# 汉语编程标准库 v1.1.0

## 库概述
这是汉语编程语言的标准库模块集合，包含22个功能模块，覆盖数据结构、文件操作、网络通信、加密解密、数据库操作等常用功能。

## 模块列表

### 核心模块
- **datastructures.rs** - 数据结构（栈、队列、链表等）
- **collections.rs** - 集合工具函数
- **itertools.rs** - 迭代器工具

### 文件与数据
- **fileio.rs** - 文件输入输出操作
- **json.rs** - JSON解析与生成
- **csv.rs** - CSV文件读写与解析
- **config.rs** - INI/TOML配置文件解析

### 网络与爬虫
- **network.rs** - 网络请求功能
- **crawler.rs** - 网络爬虫工具

### 数据处理
- **string_methods.rs** - 字符串操作方法
- **regex.rs** - 正则表达式支持
- **math.rs** - 数学函数库
- **random.rs** - 随机数生成

### 系统与时间
- **os.rs** - 操作系统接口
- **datetime.rs** - 日期时间处理

### 加密与压缩
- **crypto.rs** - MD5、SHA256、Base64等加密功能
- **compression.rs** - 数据压缩与解压

### 数据库
- **database.rs** - 数据库操作（创建表、插入、查询、更新、删除）

### 测试
- **testing.rs** - 单元测试框架

### GUI
- **gui.rs** - 图形界面基础组件
- **gui_style.rs** - GUI样式系统

### 包管理
- **package_manager.rs** - 库下载与管理

## 使用方式

### 在汉语编程中导入模块
```
导入 "stdlib/字符串方法"
导入 "stdlib/正则表达式"
```

### 使用内置函数
```
// 字符串操作
定义 文本 = "  你好世界  "
定义 清理后 = 去除空白(文本)

// 正则表达式
定义 模式 = 编译正则("\\d+")
定义 结果 = 正则匹配(模式, "abc123def")

// 文件操作
定义 内容 = 读取文件("test.txt")
写入文件("output.txt", "Hello World")

// 数据库操作
数据库创建表("用户", ["姓名", "年龄"])
数据库插入("用户", {"姓名": "张三", "年龄": 25})
定义 用户列表 = 数据库查询("用户")

// 包管理
下载_库("数据库", "./packages")
列出已安装库("./packages")
```

## 函数命名规范

所有内置函数使用中文命名，格式为：
- 动词+名词：`读取文件`、`写入文件`
- 模块名+操作：`数据库创建表`、`CSV读取`
- 功能描述：`下载_库`、`搜索库`

## 扩展开发

### 添加新模块
1. 在 `stdlib/` 目录下创建新的 `.rs` 文件
2. 实现需要的内置函数，函数签名为：
   ```rust
   pub fn builtin_函数名(参数: Vec<Value>) -> RuntimeResult<Value>
   ```
3. 在 `mod.rs` 中添加模块声明和导出
4. 在 `interpreter/mod.rs` 中注册函数

### 示例模块代码
```rust
use crate::error::{RuntimeError, RuntimeResult};
use crate::runtime::value::Value;

pub fn builtin_示例函数(参数: Vec<Value>) -> RuntimeResult<Value> {
    if 参数.is_empty() {
        return Err(RuntimeError::General("需要参数".to_string()));
    }
    
    let 输入 = match &参数[0] {
        Value::字符串 => s.clone(),
        _ => return Err(RuntimeError::TypeError("参数必须是字符串".to_string())),
    };
    
    Ok(Value::字符串(输入))
}
```

## 版本历史

### v1.1.0 (2026-03-12)
- 新增包管理器模块
- 新增数据库模块
- 新增压缩解压模块
- 新增配置文件解析模块
- 新增加密模块
- 新增测试框架
- 新增CSV处理模块
- 新增正则表达式模块
- 新增字符串方法模块

### v1.0.0
- 基础标准库模块
- 文件操作
- 网络功能
- GUI基础组件

## 许可证
MIT License

## 贡献指南
欢迎提交Issue和Pull Request来完善标准库功能。
