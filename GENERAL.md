# 通用排错笔记｜构建、网络、媒体和文档

[返回症状索引](README.md) · 整理：2026-12-30。版本只对应标明的实验或记录。示例均使用虚构数据。

## G01 Zstandard

**解压不报错，后半段记录却消失了。**

> 对照复测：2026-12-30 · Node.js v24.10.0（内置 Zstd 1.5.7）· Zstandard CLI v1.4.5

先分清楚：是一个帧里有多条记录，还是多个独立压缩的帧首尾拼接？这次丢的是第二个**帧**，不是文本的第二行。用下面的最小样本就能排除原文件损坏、编码和换行问题：

```js
const z = require('node:zlib');
const { execFileSync } = require('node:child_process');
const input = Buffer.concat(['one\n', 'two\n'].map(s => z.zstdCompressSync(s)));
const a = z.zstdDecompressSync(input).toString();
const b = execFileSync('zstd', ['-dc'], { input, encoding: 'utf8' });
console.log(JSON.stringify([a, b]));
```

实测两路分别得到 `"one\n"` 与 `"one\ntwo\n"`。第二路要求 `zstd` 在 PATH 中。换版本后请重跑，不据此断言所有 Node 解码接口都一样。

**处理**：保留原件。对拼接帧用已验证能读全的解码器，另存结果，核对条数和最后一条已知记录。大文件不要照搬这个全量读入内存的测试。对照：[RFC 8878 §3](https://www.rfc-editor.org/rfc/rfc8878.html#section-3)。

## G02 AAPT2

**目录明明存在，资源编译却报 `failed to open directory`。**

> 构建记录：2026-12-11 · Windows · Android SDK Build-Tools 34.0.0 · 构建脚本所指工具于 2026-12-30 核版：aapt 2.19-10229193、JDK 17.0.20

失败时传入的绝对路径含中文。保持资源不变，先切换到项目根目录，再把 `res`、清单和中间产物作为相对路径传给工具。原项目无需改名，资源编译和链接都完成了。

**逐步验**：先确认 `res` 可读，选一个未占用的输出名，再在根目录运行 `aapt2 compile --dir res -o probe-res.zip`。检查退出码和压缩包条目，再将这个包传给 `aapt2 link`。如果仍失败，区分目录缺失、访问权限和资源 XML 错误。只改引号不能排除路径编码问题。

这是一种绕开特定路径问题的办法，不表示所有中文路径都失败。参考：[AAPT2 编译与链接](https://developer.android.com/tools/aapt2)。

## G03 python-docx

**表格宽度已经写了，XML 中却有两份宽度和布局。**

> 原记录：2026-10-21 · 内存复测：2026-12-30 · Python 3.8.3 / python-docx 1.1.2；Python 3.12.14 / python-docx 1.2.0

按 `w:tblPr` 下的直接子元素计数。两个环境的结果相同：

| 操作 | `w:tblW` | `w:tblLayout` |
| --- | ---: | ---: |
| 新建一张表 | 1 | 0 |
| 设置 `table.autofit = False` | 1 | 1 |
| 再手工追加两个同名元素 | 2 | 2 |
| 去掉本次多加的元素、修改已有值、保存再打开 | 1 | 1 |

**处理**：先用公开属性设置布局。必须写 XML 时先查找，已存在就更新，不存在才按规范顺序插入。遇到旧文档里互相冲突的两份值，先确认要保留哪份，不要批量删除。另存后逐表检查，再渲染看跨页、列宽和溢出。节点唯一不代表列宽一定合适。参考：[表格属性分析](https://python-docx.readthedocs.io/en/latest/dev/analysis/features/table/table-props.html)。

## G04 Git

**浏览器能打开公开仓库，Git 却连接本机端口失败。**

> 操作记录：2026-12-29 · Git for Windows 2.51.2.windows.1

本例是已停用的本地代理仍被 Git 选中。同一公开仓库，单次排除旧配置后可以获取提交。先查配置的来源和作用域，不要先重置全局配置或换密钥。

```sh
git config --show-origin --show-scope --name-only --get-regexp '^http(\..*)?\.proxy$'
```

在本机检查通用项、URL 专属项和代理环境变量。输出可能含个人路径或内部地址，不要原样贴出。只在允许直连且确认旧代理失效时，用下列只读操作与普通 `git ls-remote` 对照：

```sh
git -c http.proxy= -c 'http.https://github.com.proxy=' ls-remote https://github.com/git/git.git HEAD
```

命令退出即恢复。示例只清空这两个匹配项；更具体的配置仍可能生效。若错误变成认证失败，应分开排查。参考：[Git URL 配置匹配](https://git-scm.com/docs/git-config#Documentation/git-config.txt-httplturlgt)。

## G05 Schannel

**HTTPS 在一个客户端报 `SEC_E_NO_CREDENTIALS`，另一个正常。**

> 记录：2026-09-24、2026-10-08 · Windows / Schannel、Node.js · 当时客户端小版本未留存

历史样本中 curl 和 .NET 请求失败，Node.js 能取回内容。这里的错误名不能单独证明网站账号有问题，也不能据此确定是证书、代理还是进程运行环境造成的。

**对照**：在同一用户和网络环境下选一个允许访问、无需登录的公开地址。用 `curl.exe -V` 确认 TLS 后端，再比较两个客户端的 GET 状态、最终地址、代理来源、证书信任来源及是否要求客户端证书。区分「TLS 握手失败」和「收到了 HTTP 401」。

若离开受限环境才成功，把差异交给环境维护者核对。保持证书验证开启；一次对照成功不是安全配置的修复。参考：[curl 证书验证](https://curl.se/docs/sslcerts.html)。

## G06 JPEG vs PNG

**链接以 `.jpg` 结尾，按 JPEG 校验却大批失败。**

> 下载记录：2026-10-08 · HTTP 图片响应 · 服务端版本未知

一次 15 张图片的样本中，实际是 13 张 PNG、2 张 JPEG。仅凭地址后缀拒绝响应，会把完整的 PNG 也记成下载失败。

**判断**：检查状态和响应类型，再看文件头。PNG 的前八字节是 `89 50 4E 47 0D 0A 1A 0A`，JPEG 常见开头是 `FF D8 FF`。文件头只用于初筛，仍要让解码器验证内容；登录页、错误页和截断文件不能直接改名当图片。

先保留原字节，按确认的格式另存。需要 JPEG 时再显式转码并检查透明区域。改扩展名不会转码。参考：[PNG 文件签名](https://www.w3.org/TR/png-3/#5PNG-file-signature)。

## G07 GIF vs WebP

**上传的文件名仍是 GIF，收到的图却不动。**

> 原记录：2026-12-25 · 样本复核：2026-12-30 · Pillow 10.4.0 · 传输端版本未知

两份图均为 500 × 816。原件解码为 GIF、175 帧；接收副本解码为 WebP、1 帧。只看尺寸和文件名完全分不出来。WebP 也能存动画，关键是这份副本只有一帧。

```python
from PIL import Image
with Image.open('sample.gif') as im:
    print(im.format, im.size, getattr(im, 'n_frames', 1))
```

两端各查一次。接收端若只剩一帧，换播放器无法找回其余帧。改用原文件传输或压缩包，解包后比对文件摘要、帧数和帧时长。不能据此锁定是哪一环做了转换。参考：[Pillow 帧数](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.n_frames)。

## G08 APNG

**水杉输入法：动图文件不大，挂件仍可能只显示静态图。**

> 样本：2026-12-28 · 复核：2026-12-30 · 水杉输入法 Windows v0.16.0 / v2 皮肤 · 文档限制与样本估算，未做超限实机对照

按 [v0.16.0 动图说明](https://github.com/metasequoiaime/msime-windows/blob/v0.16.0/examples/skin-examples/schema/README.md#L163-L168)，单张超过 1024 帧或解码后超过 64 MB 可能只显示首帧；全部动图还共享 64 MB 显存预算。系统动画关闭、文件不合规也要分别排除。

用完整 RGBA 画布粗估：`宽 × 高 × 4 × 帧数`。样本文件仅 14,083,605 字节，`224 × 216 × 4 × 320 = 61,931,520` 字节，已接近文档预算。这不是实际显存测量值。

**处理**：先用一个小动图单独验证，再逐个加回。优先裁掉整段都空白的边缘、缩小画布；抽帧要合并时长。只提高压缩率通常不改变上述估算。用副本测试，保留原图。

## G09 MinGW

**源码存在，`mingw32-make` 却报 `No rule to make target`。**

> 构建记录：2026-10-30 · CMake 3.27.4 / MinGW Makefiles · 原工具目录于 2026-12-30 核版：GNU Make 4.2.1、GCC 8.1.0

构建 libwebp 时，报错指向已有的 `alpha_enc.c`。原路径有中文。使用纯 ASCII 的源码副本和全新构建目录，重新生成 Makefile 后产出了静态库。路径和缓存同时改变，不能断言只有编码问题。

**区分**：先核对报错中的文件确实存在、源码与依赖完整。保持源码和生成器不变，在原路径另建干净构建目录；再换 ASCII 源码副本和新构建目录对照。不要把旧的 CMake 缓存复制过去。若两边都失败，查缺失依赖和生成规则。参考：[CMake MinGW Makefiles](https://cmake.org/cmake/help/v3.27/generator/MinGW%20Makefiles.html)。

## G10 Word

**长网址前的几个中文字被拉满一整行。**

> 排版记录：2026-10-19 · Word / DOCX · 当时 Word 构建号未记录

本例只在带长 URL 的两端对齐段落中出现。网址挪到下一行后，上一行可供分配的文字很少。只把问题段改成左对齐，字距恢复正常，其他正文仍保持原样。

**验证**：复制问题段，分别试原对齐、左对齐、短显示文本加超链接。比较同一版心下的打印预览和导出 PDF，检查链接目标没变。若仍异常，再打开格式标记，检查手动换行、分散对齐和字符间距。不要为了断行往真实链接中插空格。
