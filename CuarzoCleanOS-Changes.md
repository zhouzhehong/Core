# Cuarzo Clean OS 0.1.2 — Core 修改源码说明

> 本仓库为上游 `CuarzoSoftware/Core` 的 fork。本分支在保留完整上游 git 历史与原 `LICENSE`（**GNU LGPL v2.1**）的前提下应用了以下修改，原修改文件版权头保持不变。

- **修改日期**：`2027-01-01`
- **修改主题**：中文日期时间格式修复（r3，含于 r4）

## 两套代码基线说明（重要）

1. **上游最新 `main` 合并版（当前 `main` 分支 HEAD 中的源码文件）**：
   - 上游基线提交：`b9f28415bf981e7502b692d52199dedee3d39967`
   - 通过 `git merge-file` 将本次全部修改三方合并到上游最新代码之上（保留上游 2026-12-31 的新增重构，无冲突、未覆盖上游新逻辑）。
   - 一键直接应用的 patch：`latest-main-patches` 目录中的 `Core-latest-main.patch`（或下方提交里的 `patches-cuarzo-clean-os/Core-latest-main.patch`）。
2. **真机发行二进制编译基线（对应 Release `v0.1.2` 预编译 `.run` 安装包）**：
   - 基线提交：`fd54950cb09b6dd039de75ac41bb004603bb668f`（与发行版当前 `libcz-louvre3` ABI 对齐）
   - 对应标准 patch：见发行版仓库 `release/v0.1.2` 分支的 `source-patches/` 目录。

## 修改内容明细

- `src/CZ/Core/CZDate.cpp`：中文 locale 下输出 `星期X M月D日 HH:MM`，修复 glibc 裸缩写缺少“星期/日”的问题。

## 修改文件清单（合并到上游最新 main 后）

- `src/CZ/Core/CZDate.cpp`（SHA-256：`ca8a74ccb32366030b99209e5bd46d9cd5f4db16e517edad1eaa29f4bf3906ef`）

## 查看精确差异与许可证

```bash
git diff b9f28415bf981e7502b692d52199dedee3d39967..HEAD
```

- 许可证：GNU LGPL v2.1（见根目录 `LICENSE`）
- 预编译安装包与完整发行版更新日志：https://github.com/zhouzhehong/cuarzo-clean-os/releases/tag/v0.1.2
