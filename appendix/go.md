# Go 附录

核心原则见 `patterns/`。本附录只写 Go 特有的落地方式。

## 环境注入（对应 P16）

不直接调用 `os.Getenv` / `os.ReadFile` / `exec.Command`，通过 `Env` 结构体注入：

```go
type Env struct {
    ReadFile func(string) ([]byte, error)
    LookPath func(string) (string, error)
    Exec     func(args ...string) ([]byte, error)
    Getenv   func(string) string
    // ...
}
```

收益：测试全部离线、毫秒级，不需要真实凭据 / 表 / 服务。

## 单二进制与无运行时依赖

- 优先单二进制发布，目标机器无 Go 运行时也能跑。
- 依赖用 `go.mod` + `vendor` 锁版本。

## 依赖升级（对应 P19）

- 升级要有对照：能导出旧版源码编译、拿真实数据逐行比对、造大样本压边界。
- 换源用 `goproxy.cn`（国内可达性）。
- 跨版本升级前，用 `go doc` 或直接试编译，花两分钟查证「API 是否变更」，别凭猜测。
- 「有没有收益」要实测：造大样本跑一遍，别凭感觉下结论。
- 注意 map 遍历顺序随机性——新旧版本逐行比对前，先让旧版自己跑三次确认基线稳定，否则会把既有随机性问题算到这次升级头上。

## 分层目录约定（对应 P1）

```
main.go        子命令路由
cmd 层         参数解析、人机交互、退出码
internal/
  适配层       只认「能不能读/写」，不含业务判断
  规则/业务    决策逻辑
  编排         顺序约束
  输出         报告落盘
```
