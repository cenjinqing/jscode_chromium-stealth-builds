# 备份备注（chromium-stealth-builds）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/CloakHQ/chromium-stealth-builds |
| 备份仓库 | https://github.com/cenjinqing/jscode_chromium-stealth-builds |
| 关系 | fork，默认分支 main |
| 许可证 | NOASSERTION（自带 `LICENSE`） |
| 星标 | 19 |
| 体积 | 4 KB（**代码几乎为空，实质在 Releases**） |

## 用途

**预编译 stealth Chromium 二进制的分发仓**，带源码级指纹补丁，提供 Linux x64 与 macOS arm64 版本，「由 cloakbrowser 使用——首次启动时自动下载」。

也就是说：`CloakBrowser` 那个 8 MB 的 Python 仓里**没有浏览器本体**，真正跑的 Chromium 是运行时从这个仓库的 Release 下载的。

## 目录结构

只有 `LICENSE`、`README.md`、`.github/workflows/release.yml`（外加 `.github/`）。**没有源码**。

## 关键事实：二进制在哪

Release `v142.0.7444.175` 的资产：

| 资产 | 大小 |
|---|---|
| `cloakbrowser-linux-x64.tar.gz` | **194.3 MB** |

即单个平台的 Chromium 构建约 194 MB，**不在 git 历史里，只能从 Release 下载**。

## 审计结论

仓库本身无代码可审（4 KB，三个文件），`release.yml` 仅用于发布产物。**真正的审计对象是那 194 MB 的 Chromium 二进制**，而这部分属于预编译产物，静态审查无法验证；其对应的自制补丁源码未在本仓公开（README 表述为自带源码级补丁的构建产物）。

## 风险与注意事项

1. **供应链关键点**：CloakBrowser 首次启动会**自动下载**这个 194 MB 二进制并执行。这是整条链上权限最大的动作——执行一个非本机编译的浏览器内核。若你所在环境不允许运行时拉取可执行文件，需要预先下载并改配置，或改用官方 Release 校验和逐项核对。
2. **许可与代码分离**：本仓 `LICENSE` 与 CloakBrowser 的 `BINARY-LICENSE.md` 相关，二进制使用条款与 MIT 代码不同。
3. **备份局限**：本备份**只含 4 KB 代码**，不含 194 MB 二进制。要完整离线备份，需另存 Release 资产（`gh release download` 或网页下载）。

## 与上游同步

```bash
git remote add upstream https://github.com/CloakHQ/chromium-stealth-builds.git
git fetch upstream && git merge upstream/main
```
