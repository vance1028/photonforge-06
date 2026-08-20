# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

某芯片批次的测量任务已经正常完成，但 completed_cycles 一直没有增加，测试计划看板持续显示缺少校准次数。请修复跨表状态同步，使任务完成、批次计数和审计在同一事务内提交，遇到容量或版本冲突时整体回滚。测试代码不能改，也不能跳过用例或改弱断言。

## 含 Bug 版本

- 仓库：vance1028/photonforge-06
- 仓库地址：https://github.com/vance1028/photonforge-06.git
- parent SHA：4b01d81772ebb5e20b0b7ab89967c4c2f5838535

## 复现步骤

```bash
git clone -- https://github.com/vance1028/photonforge-06.git bug-repro
cd bug-repro
git checkout --detach 4b01d81772ebb5e20b0b7ab89967c4c2f5838535
go test ./internal/integration -run "^TestHTTPWorkflowCoversPublicBackendRoutes$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestHTTPWorkflowCoversPublicBackendRoutes$" -count=1 -v
=== RUN   TestHTTPWorkflowCoversPublicBackendRoutes
    http_workflow_test.go:159: chip_lot completed_cycles=0 want=2
--- FAIL: TestHTTPWorkflowCoversPublicBackendRoutes (1.31s)
FAIL
FAIL	photonforge-calibration/internal/integration	1.319s
FAIL

```

stderr：

```text
warning: internal/integration/http_workflow_test.go has type 100755, expected 100644
warning: internal/integration/http_workflow_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestHTTPWorkflowCoversPublicBackendRoutes$" -count=1 -v
=== RUN   TestHTTPWorkflowCoversPublicBackendRoutes
    http_workflow_test.go:159: chip_lot completed_cycles=0 want=2
--- FAIL: TestHTTPWorkflowCoversPublicBackendRoutes (0.55s)
FAIL
FAIL	photonforge-calibration/internal/integration	0.699s
FAIL

```

stderr：

```text
warning: internal/integration/http_workflow_test.go has type 100755, expected 100644
warning: internal/integration/http_workflow_test.go has type 100755, expected 100644

```

## 通过条件

修复后，题面中的测量业务不变量必须成立，失败请求不得留下部分状态；同一定向命令在含 Bug 基线上失败、在 gold 修复后通过，相关包与全量回归均通过。不得删除或跳过测试、降低断言强度，或绕开目标逻辑使验证转绿。
相关包 ./internal/integration、全量 go test ./... -count=1、go vet ./... 和 go build ./... 均通过。
