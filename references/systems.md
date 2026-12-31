# 16 套设计系统与组件库

选材来自设计师易风在 2022 年发表的 [《收藏丨16个大厂设计组件库UI设计规范》](https://zhuanlan.zhihu.com/p/556256375)。沿用原文顺序，补充了平台、版本和官方入口。下文的场景、操作建议和搭配是本库的整理，具体实现以项目锁定版本为准。官方文档需联网访问，各条目内的设计建议和[品牌索引](styles.md)可离线阅读。

| 正在做的事 | 建议从这里开始 |
| --- | --- |
| 查询、审批、数据维护 | 01 Ant Design、04 Arco、05 Semi、09 Element、16 Carbon |
| 手机、平板、小程序 | 02 Apple、03 TDesign、06 Taro UI、07 Material、13 Mand Mobile |
| 订单、库存、商品编辑 | 08 Zan、11 Polaris |
| 桌面工具、客户关系、团队协作 | 10 Fluent、12 Lightning、14 Clarity、15 Atlassian |

已有组件库时先按包名和版本定位。跨框架借鉴时只取操作流程和信息组织，交互控件沿用本地实现。下面的配对是可选起点。

## 01 · Ant Design

[蚂蚁集团 · 设计体系](https://ant.design/index-cn/) · [Table 表格](https://ant.design/components/table-cn/)

适合多条件筛选、复杂表单和批量审批。React 项目先看 `antd` 的版本。把高频条件放在列表上方，列头排序要能看出当前方向。行选择要区分当前页和所有筛选结果。提交后保留查询条件，避免用户从第一页重新找起。可搭配 [IBM](../design-md/ibm/DESIGN.md) 的中性灰分层。

## 02 · Apple Human Interface Guidelines

[Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) · [导航与搜索](https://developer.apple.com/design/human-interface-guidelines/navigation-and-search) · [设计资源](https://developer.apple.com/design/resources/)

设计 Apple 平台应用时，先确定目标设备和系统控件。列表到详情要保留返回路径、搜索内容和滚动位置。测试字号放大、横竖屏和键盘遮挡。只有产品宣传页才优先参考 [Apple 官网](../design-md/apple/DESIGN.md) 的整屏摄影与留白。

## 03 · TDesign

[腾讯 · TDesign](https://tdesign.tencent.com/) · [微信小程序组件](https://github.com/Tencent/tdesign-miniprogram)

适合 PC 管理端与微信小程序共用一套业务语义。两个端统一状态名称、操作结果和错误文案。桌面按列比较，手机按任务展示摘要和明细。选用对应平台的组件包，明确授权被拒或中途退出后如何继续。

## 04 · Arco Design

[字节跳动 · Arco Design](https://arco.design/) · [Vue 表格](https://arco.design/vue/component/table)

适合已有 Arco 依赖的运营工作台。先区分 React 和 Vue 文档。高频筛选、常用视图和导出操作放在列表上下文里。使用抽屉查看明细时，关闭后回到来源行。可搭配 [SAP](../design-md/sap/DESIGN.md) 的分层导航，让用户知道所在模块。

## 05 · Semi Design

[抖音 · Semi Design](https://semi.design/zh-CN/)

适合 React 编辑器、内容平台和多主题产品。先定义文本、背景、边框和操作的语义变量，再检查浮层、禁用项、选中行在不同主题下是否可辨。需要暗色时可借用 [Linear](../design-md/linear.app/DESIGN.md) 的表面层次，保留本地控件的反馈。

## 06 · Taro UI

[京东凹凸实验室 · Taro UI](https://taro-ui.jd.com/) · [项目与版本](https://github.com/jd-opensource/taro-ui)

原文的 AOTU 指团队，链接指向 Taro UI 组件库。Taro 项目先查框架版本、目标端和组件支持情况。表单在 H5 和小程序分别验证弹层、键盘、安全区和返回行为。多端共用字段规则，允许日期选择等控件采用各端适合的形式。

## 07 · Material Design

[Google · Material 3](https://m3.material.io/)

适合 Android 和适配多种窗口宽度的应用。小屏按列表到详情推进，宽屏可同时呈现列表和已选详情。窗口改变时保留所选对象和导航位置。把颜色按用途映射，单独测试浅色和深色下的文本、选中态与错误态。

## 08 · Zan Design

[有赞 · Zan Design](https://design.youzan.com/)

适合中文商家后台。订单号、履约状态、时限和下一步操作优先，营销标签降级。区分“还没有订单”和“没有符合条件的订单”，两者分别引导建立业务和清除条件。前台商品浏览可参考 [Airbnb](../design-md/airbnb/DESIGN.md) 的图片层级，后台以核对效率为先。

## 09 · Element UI / Element Plus

[饿了么 · Element UI](https://github.com/ElemeFE/element) · [Element Plus](https://element-plus.org/zh-CN/)

原文的 `element-ui` 面向 Vue 2，Vue 3 项目另查 `element-plus`。先核对包名，再查表单校验、表格选择与弹窗接口。编辑失败时保留已填字段，错误提示贴近具体输入。不要把升级组件库作为美化界面的前提。

## 10 · Fluent

[Microsoft · Fluent 2](https://fluent2.microsoft.design/) · [对话框](https://fluent2.microsoft.design/components/web/react/core/dialog/usage)

适合键盘操作频繁的桌面工具。把常用指令放进工具栏，低频指令收进更多菜单。区分随时可关闭的详情面板和必须先作决定的对话框。测试键盘进入、取消、关闭后的焦点恢复，以及原触发控件已消失时的替代位置。

## 11 · Polaris

[Shopify · App Home 组件](https://shopify.dev/docs/api/app-home/latest/web-components)

适合 Shopify 管理端与商家应用。先确认页面处在 App Home、扩展界面还是独立站。商品编辑要表达未保存、保存中、保存失败和已保存。核对版本与运行环境后再选组件。面向消费者的 [Shopify 官网](../design-md/shopify/DESIGN.md) 可供营销展示参考。

## 12 · Lightning Design System

[Salesforce · SLDS](https://www.lightningdesignsystem.com/)

适合客户、商机、工单等围绕业务记录的页面。详情顶部先呈现标识、负责人、当前阶段和下一步动作。历史活动与关联记录分区。编辑权限按字段和记录区分，切换记录时注意未提交内容。

## 13 · Mand Mobile

[滴滴 · 组件文档](https://didi.github.io/mand-mobile/) · [Vue 2 项目说明](https://github.com/didi/mand-mobile)

适合参考移动端金额输入与核对流程。原库基于 Vue 2。金额、币种、费用和最终合计各自有明确标签。区分输入中、等待确认、请求处理中和结果待查。请求结果未知时提供查询入口，避免引导用户重复提交。

## 14 · Clarity Design

[Teambition · 协作产品设计语言](https://design.teambition.com/doc/clean)

这里指 Teambition 的协作设计资料，与其他同名库分开查阅。用于参考成员选择、任务分组和协作文案。卡片要能辨认任务、负责人、截止时间及阻塞原因。拖动换列也提供菜单或键盘替代方式。可参考 [monday.com](../design-md/monday/DESIGN.md) 的状态分色，同时保留文字。

## 15 · Atlassian Design System

[Atlassian · 设计系统](https://atlassian.design/) · [行内编辑](https://atlassian.design/components/inline-edit/)

适合任务跟踪、知识协作与行内修改。短字段就地编辑，长内容给足编辑空间。明确保存与取消，写入失败时保留草稿，协作冲突时给出对比或重新加载的入口。可借用 [GitBook](../design-md/gitbook/DESIGN.md) 的文档留白。

## 16 · Carbon Design System

[IBM · Carbon](https://carbondesignsystem.com/) · [数据表格](https://carbondesignsystem.com/components/data-table/usage/) · [文本输入](https://carbondesignsystem.com/components/text-input/usage/)

适合设备资产、工业监控和大规模记录管理。按比较任务确定列顺序和密度。展开行显示补充内容，勾选后显式进入批量模式。把部分成功和完全失败分开，允许用户只重试失败项。与 [IBM 官网](../design-md/ibm/DESIGN.md) 的直角、细线、蓝色操作搭配时，表格行为优先参照 Carbon。
