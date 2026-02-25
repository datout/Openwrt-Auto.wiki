# 常见问题（FAQ）

## 1) “仓库里有包，但 SSH 进去看不到/菜单里选不到”
常见原因：
- feeds 只是拉下来了（`feeds/<name>`），但没有 install 到 `package/feeds/<name>`
建议在源码目录执行：
```bash
./scripts/feeds update -a
./scripts/feeds install -a -f

## 2) 只改了 seed/diy 但编译结果没变化

可能被缓存命中了旧产物

或你改了 build/<源码>/seed/... 但运行工作流时没选择对应 CONFIG_FILE
解决：

先确认 workflow 输入选的是你改的配置

关闭/清理缓存后再编译一次

## 3) Go 版本报错（例如 go.mod 要求 go>=1.25）

这不是编译脚本问题，是上游包要求变更。
处理思路：

换用带新 Go 的分支/源码（例如 Immortalwrt master 常更新更快）

或在 feeds 中升级 golang（你自己的 openwrt-package/overlay）

或降级目标包版本（不推荐）

## 4) menuconfig 里出现“依赖缺失 WARNING”

这是“某些包声明依赖，但你当前 feeds 没提供那个依赖”的提示：

不选这些包通常不影响出固件

如果要选它，就必须补齐依赖（引入对应包/修正包名）