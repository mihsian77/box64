# box64 fork 说明

面向 Winlator 的 box64 移植，基于 [ptitSeb/box64](https://github.com/ptitSeb/box64)。上游代码保持原样，改动只有 Android bionic 与 WOW64 两条线的移植补丁。

## 基线

- 上游：`ptitSeb/box64` main
- bionic 最后一次合入：`1c0a5df42`
- wow64 基线：`1c0a5df42`
- 上游 head 与本地基线的差距记在 `ci/upstream-baseline.json`，巡检 workflow 会更新它

## 分支

| 分支 | 用途 |
|---|---|
| `main` | 默认分支，只放 CI 与说明 |
| `bionic` | Android bionic 移植，NDK 交叉编译 |
| `wow64` | WOW64 支，产出 wowbox64.dll |
| `patches` | 补丁记录 |

## 补丁

bionic 与 wow64 的移植补丁按 commit 逐笔导出，原件在 `patches/bionic/`、`patches/wow64/`，可直接 `git apply`。

覆盖三类：

- ARM64 dynarec：CMP 小立即数折进 SUBS、32 位 CVTSI2SD 跳过舍入模式切换、自异或零化改用 MOVI
- Android wrapper：SDL2 / gcrypt / aaudio / fluidsynth 等无版本号库映射，libandroid 的 android_res_* 解析接口
- bionic 兼容：guest errno 跨 dynarec 块保真、剥掉 host 侧 PROT_EXEC、epoll 系列 maxevents 校验、x87 FPREM/FPREM1 状态位与部分余数

## 构建

bionic（NDK，aarch64）：

```
cmake -DANDROID=1 -DARM_DYNAREC=ON -DBAD_SIGNAL=1 \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=<ndk>/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android30-clang
```

`BAD_SIGNAL` 必须显式传。CMakeLists 里 `option(BAD_SIGNAL)` 排在 `if(ANDROID) set(BAD_SIGNAL ON CACHE ...)` 之前，后者对已存在的 cache 条目是 no-op，不传就落成 OFF。

wow64（llvm-mingw，aarch64）：

```
cmake -DWOW64=1 -DARM_DYNAREC=ON -DNOBOX64=1 -DCMAKE_BUILD_TYPE=Release
cmake --build build --target wowbox64
```

## CI

- `build-bionic`：push `bionic` 或手动 dispatch，产物上传 artifact
- `build-wow64`：push `wow64` 或手动 dispatch
- `release`：tag `box64-bionic-*` / `wowbox64-*` 触发，打包并创建 release
- `upstream-watch`：每天比对上游 main 的 SHA，前进时开 issue

## 产物

- `box64`：Android 可执行文件，ELF aarch64
- `wowbox64.dll`：PE32+ Aarch64

## 已知限制

- 未在真机验证，构建通过不代表运行通过
- 上游 2026-12-07 那批 arm64 dynarec 重构（37 笔）尚未合入。上游已把 `sse_setround` 整段删除，合入时需要手工恢复五参定义与声明，否则本树的 CVTSI2SD 补丁会断
