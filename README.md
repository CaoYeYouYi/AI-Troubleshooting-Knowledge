# 排错经验库 · AI Troubleshooting Knowledge

记录亲手遇到、查过资料、动手验证的问题。人可以照着排查，AI 也可以沿着来源复核。重点是写清楚**什么条件下有效，什么条件下不能照搬**。

**2026-12-30 更新**：新增 [10 条通用经验](GENERAL.md)、[14 条宜搭经验](YIDA.md) 和 [4 条待验证问题](PENDING.md)。加上已有的工具栏案例，共 29 条。日期区分实测、记录和最迟收录；未能核实的版本不以当前版本代替。

## 按症状查找

| 症状 | 适用环境 | 验证状态 |
| --- | --- | --- |
| [悬浮工具栏右侧空了一大截，按钮却都挨在左边](MSIME-001-toolbar-width.md) | 水杉输入法 Windows v0.16.0 · 图片模式 · 横向自动排列 | 本机实测 · 2026-12-29 |

### 通用经验

| 症状 | 关键词 | 证据与日期 |
| --- | --- | --- |
| [G01 解压成功却缺了后半段](GENERAL.md#g01-zstandard) | Node.js v24.10.0 · Zstd 拼接帧 | 对照复测 2026-12-30 |
| [G02 资源目录存在却打不开](GENERAL.md#g02-aapt2) | AAPT2 · Build-Tools 34.0.0 | 构建记录 2026-12-11 |
| [G03 表格宽度和布局各出现两份](GENERAL.md#g03-python-docx) | python-docx 1.1.2、1.2.0 | 两版复测 2026-12-30 |
| [G04 网页能开，Git 却连本机端口失败](GENERAL.md#g04-git) | Git for Windows 2.51.2.windows.1 · 代理 | 操作记录 2026-12-29 |
| [G05 HTTPS 只在部分客户端失败](GENERAL.md#g05-schannel) | Schannel · SEC_E_NO_CREDENTIALS | 客户端对照 2026-09-24、2026-10-08 |
| [G06 地址写着 JPG，内容却是 PNG](GENERAL.md#g06-jpeg-vs-png) | 文件头 · 解码 | 样本记录 2026-10-08 |
| [G07 发送 GIF，收到单帧 WebP](GENERAL.md#g07-gif-vs-webp) | Pillow 10.4.0 · 帧数 | 样本复核 2026-12-30 |
| [G08 动图明明不大，挂件却可能不动](GENERAL.md#g08-apng) | 水杉 Windows v0.16.0 · 解码预算 | 文档与估算 2026-12-30 |
| [G09 源文件存在却找不到构建目标](GENERAL.md#g09-mingw) | CMake 3.27.4 · MinGW Makefiles | 构建记录 2026-10-30 |
| [G10 长网址前的汉字被拉满一行](GENERAL.md#g10-word) | Word · 两端对齐 | 排版记录 2026-10-19 |

### 宜搭经验

| 症状 | 先查哪里 | 证据与日期 |
| --- | --- | --- |
| [Y11 日志是数字，严格比较为假](YIDA.md#y11-number) | 单条查询与脚本实际类型 | 临时流对照 2026-12-14 |
| [Y12 自动创建后没有下游事件或默认值](YIDA.md#y12-form-events) | 创建入口、级联开关、显式赋值 | 入口对照 2026-09 |
| [Y13 传 null 没清空日期](YIDA.md#y13-clearing-dates) | updateFormDataJson | 最迟收录 2026-10-08 |
| [Y14 追加子表后旧行消失](YIDA.md#y14-subtables) | 数组替换与并发写入 | 最迟收录 2026-10-08 |
| [Y15 连接器外层成功、下游 JSON 解析失败](YIDA.md#y15-content-type) | Content-Type · 动作请求头 | 查询对照 2026-12-09 |
| [Y16 报表 alias: null 或单图空白](YIDA.md#y16-filters) | filterKey · relate | 最迟收录 2026-10-08 |
| [Y17 新增显隐规则后老联动消失](YIDA.md#y17-onchange) | openyida · onChange 与 didMount | 最迟收录 2026-10-08 |
| [Y18 提交后成员值变回当前用户](YIDA.md#y18-formula) | USER() · valueType | 最迟收录 2026-10-21 |
| [Y19 流程失败，前面的记录却仍在](YIDA.md#y19-retry) | 写后回读与幂等 | 最迟收录 2026-10-08 |
| [Y20 日期查询成功却返回空列表](YIDA.md#y20-date-ranges) | searchFieldJson · 毫秒边界 | 单表对照 2026-12-02 |
| [Y21 脚本报 Expected ) but found ;](YIDA.md#y21-script-parser) | 循环头与花括号 | 节点记录 2026-09 |
| [Y22 已经加载完，页面还在转圈](YIDA.md#y22-rendering) | Date.now() · 刷新信号 | 最迟收录 2026-10-08 |
| [Y23 外部 CSS 一断页面就发白](YIDA.md#y23-css) | openyida · injectTailwindFallback | 最迟收录 2026-10-08 |
| [Y24 工厂测试成功，自动化却失败或读空](YIDA.md#y24-connector-binding) | 动作参数与输出层级 | 单条回读 2026-12-10 |

### 待验证问题

以下只有复现线索或局部验证，不能当作已解决的故障。

| 现象 | 仍需验证 | 记录日期 |
| --- | --- | --- |
| [P25 搜狗跨屏候选文字错位](PENDING.md#p25-dpi) | 缩放、皮肤与宿主差异 | 2026-11-06、2026-12-25 |
| [P26 只右键 ZIP 就弹安全警告](PENDING.md#p26-zip) | 资源管理器的触发环节 | 2026-12-16 |
| [P27 路径与文件 URI 的区域输出不同](PENDING.md#p27-zone-mapping) | 返回码、路径表示和完整性标签 | 2026-12-16 |
| [P28 滚动下拉框内部就关闭](PENDING.md#p28-scroll) | 捕获阶段与实际交互 | 2026-09-29 |

## 怎样使用和补充

- **查问题**：先按症状或配置项搜索，再对照版本、复现条件和例外。数值示例不等于默认配置。
- **补充验证**：在 Issues 写上案例编号、版本、关键差异和结果：照做有效 / 调整后有效 / 无效。不同结果同样有价值。
- **记录新问题**：按[案例模板](TEMPLATE.md)填写。上游已有好答案时，链接原文，只补充缺失的条件和验证结果。

验证状态：**本机实测**表示在文中环境观察到了结果；**仅推算**表示依据文档、代码或计算，未实机确认；**待复现**表示条件尚不稳定。AI 可辅助检索和整理，不能代替实测。

只分享必要的配置片段。不要提交真实输入内容、凭据、个人路径、单位内部资料或未经许可的素材。
