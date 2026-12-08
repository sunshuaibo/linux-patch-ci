# f_uac2 补丁编译验证

用 GitHub Actions 验证内核补丁能否编译。

- `patches/0001-f_uac2-error-paths.patch` — 补丁
- `.github/workflows/build.yml` — 浅克隆 linux + apply + 只编 `f_uac2.o`