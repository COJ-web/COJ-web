# 一起安装的 Node.js 和 npm，用的是同一份许可证吗？

整理笔记时我用 Node.js 跑链接检查，提交文件时又用到 Git。平时装好 Node.js 就能用 npm，我起初以为两者的许可证也一样。于是我先在终端查版本，再分别找三个项目的许可文件。

| 工具 | 本机版本 | 查到的许可与依据 |
| --- | --- | --- |
| Git | 2.49.0.windows.1 | [COPYING](https://github.com/git/git/blob/master/COPYING) 写明主体采用 GPL 第 2 版，个别文件有单独说明。 |
| Node.js | v24.22.1 | [这个版本的 LICENSE](https://github.com/nodejs/node/blob/v24.22.1/LICENSE) 开头是 MIT 条款，后面另列第三方组件。 |
| npm CLI | 11.19.1 | [这个版本的 LICENSE](https://github.com/npm/cli/blob/v11.19.1/LICENSE) 将 npm 应用列为 Artistic-2.0，依赖包分别授权。 |

最容易漏掉的是 npm。要查它的许可，光看 Node.js 仓库里的 MIT 声明还不够。写 [md-path-check 的合规分析](https://github.com/COJ-web/md-path-check/blob/main/compliance-analysis.md) 时，我也先核对了仓库到底分发了哪些文件。这个工具只调用 Node.js 内置模块，使用者单独安装运行环境。

## Vue 的一次编译器修复

[Vue Core](https://github.com/vuejs/core) 主要用 TypeScript 编写，采用 MIT 许可证。2026 年 12 月 28 日观察时有 55,567 颗星。按 GitHub 返回的时间换算为北京时间，当天项目更新时间为 11:53，最近推送时间为 13:35。

Vue 允许开发者把界面拆成组件。例如，写一个按组展示笔记的列表时，可以让组件接收一组数据，描述每组怎样显示。数据发生变化，Vue 会更新对应的界面。

### 循环里外都叫 items，应该读哪一个？

在 [vuejs/core #16871](https://github.com/vuejs/core/pull/16871) 里，Farenfv 展示了一个例子。组件接收的属性叫 `items`，循环体内又从每个分组取出一个同名的局部变量。循环刚开始时，内层变量还没有生效，编译器却提前把它算了进去。

| 对比 | 编译后的循环头 |
| --- | --- |
| 预期 | `for (const group of __props.items)` |
| 出错时 | `for (const group of items)` |

少了 `__props.`，程序就可能找不到外层列表。贡献者移除了提前处理内层变量的逻辑，补充了三种循环的回归测试。edison1105 于 12 月 28 日合并了这项修改。

我读这条 PR 时，最先看懂的就是上面两行的区别。以后反馈问题时，我会先把输入缩小到能重现错误的程度，再把预期和实际结果放在一起。这次我做的是阅读和分析，代码修复归原贡献者。
