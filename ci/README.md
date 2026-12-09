# ci

`upstream-baseline.json` 记录各组件当前跟到的上游点，巡检和构建脚本按它比对。

- `box64`：bionic 支已合入的上游 commit
- `wow64`：wow64 支的基点 commit
- `fex`：FEX 侧跟到的 release tag

更新时只改对应字段和 `updated`，不动其它。
