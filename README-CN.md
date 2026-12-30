# wang-base32

[English](README.md) | 简体中文

基于 `wang-bytes` 的 RFC 4648 Base32 编解码（十六进制字节窗口）。

## API

- `TryEncode(hex) -> Base32EncodeResult`（Ok/Error/Text）检查完整偶数长度、大小写十六进制输入。
- `Encode(hex) -> string` 返回规范大写带填充结果；无效输入返回空字符串，与空输入结果相同，非可信输入应使用 TryEncode。
- `Decode(text) -> Base32Result` 只接受 RFC 4648 规范大写及终端填充，未使用填充位必须为零，长度须为8的倍数；空输入合法。拒绝小写、空白、错误/中途填充及非零填充位；失败不返回部分数据。

## 依赖示例

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
Base32 = { git = "https://github.com/neko233-com/wang-base32", branch = "main" }
```

## 测试

```bash
CWANG=0 wang test tests/Base32.test.wang
CWANG=0 wang test --native tests/Base32.test.wang
```

规范导入名为 `Base32` 与 `ByteCodec`；锁定已验证依赖 e5fda831df8bcdfb8f518cdf58fb2223ad042fce。发行包身份不变，main 版本 0.2.0；旧标签未修改。实际 Mac CWANG=0 b7c9 编译器严格检查和 3/3 VM 测试通过，未新增原生或跨平台证明。
