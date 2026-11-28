# jd for TerraMaster TOS

在终端运行 jd，比较 JSON 数据结构，并生成或应用 JSON 补丁。上游开发者为 Joseph Burnett，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-jd/releases)

```sh
jd -f patch old.json new.json > changes.json || test "$?" -eq 1
jd -p -f patch changes.json old.json > result.json
```

示例从两个配置版本生成 RFC 6902 补丁，再把它应用到旧版本。有差异时生成补丁的命令返回 1。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/josephburnett/jd/releases/tag/v2.5.0) · [对应版本源码](https://github.com/josephburnett/jd/tree/v2.5.0)
