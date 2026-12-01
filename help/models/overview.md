---
title: 模型概述
description: 了解如何在Marketing Campaign Analytics中构建、训练、评分和管理机器学习模型，以衡量和预测营销结果。
feature: Models
exl-id: c43d9bc9-4429-45c2-9247-bd24510a24be
autotag-review: '2026-05-01T08:59:10.903Z'
TQID: 'https://experienceleague.adobe.com/T37YTKQlT1mUIfGkJwQkLLGkP0WfTs6jUbZpskPUHgo'
product_v2:
  - id: b88c80e3-31df-4609-989d-d4dac0e6d973
    internal-label: Marketing Campaign Analytics
feature_v2:
  - id: a234aebd-3855-4376-a64d-29b38411e0c5
    internal-label: Marketing mix modeling
  - id: a567f0f7-0057-4079-8ded-5b24cc25af15
    internal-label: Harmonized data
  - id: f40f1683-8300-4054-aab8-77da06ad63ff
    internal-label: Models
  - id: fe1c9ae8-a908-4ae1-a0b6-fcf35177b134
    internal-label: Marketing touch attribution
subfeature_v2:
  - id: a9505d76-24a1-4ffe-bd01-6ac32d5af453
    internal-label: Model insights
  - id: c89e26b6-808d-4500-8b01-450a63466999
    internal-label: Build model
  - id: cb40363e-1205-4921-971c-9ee6bdb18329
    internal-label: Scoring data
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 1bd2c11ec0744af06004969d95344e421b7884bc
workflow-type: tm+mt
source-wordcount: '1345'
ht-degree: 0%
---
# 模型概述

{{mm-mca-rebranding}}

Marketing Campaign Analytics中的模型功能允许您配置、训练特定于业务目标的模型并对模型进行评分。 训练和评分支持在多触点归因和营销组合建模之间进行AI驱动的转移学习。

这些模型基于您在应用程序工作流程中创建的统一数据。

Marketing Campaign Analytics中的模型是一种机器学习模型，用于根据营销投资测量和预测指定的结果。 营销接触点和摘要级别的数据可用作输入。 Marketing Campaign Analytics允许您根据不同的变量集、维度和结果（如收入、销量和商机）创建模型的变体。

模型需要：

* 一次转换。
* 一个或多个营销接触点（渠道）由摘要级别的数据、营销接触点数据（事件数据）或两者组成。
* 可配置的回顾时间范围。
* 可配置的培训窗口。

模型可以选择包括：

* 外部因素。
* 内部因素。
* 预先了解来自其他来源的营销贡献，例如以往的利益相关者经验、增量测试、其他模型。
* 支出份额，在营销数据稀疏时使用相对支出份额作为代理。

首次创建模型时，创建操作会立即启动训练和评分过程。 在初始培训和评分运行完成后，模型见解可供审阅。 随后重新训练模型。 此外，当数据添加到模型时，需要手动重新核心模型。 随着新的发现和信息的出现，以及需要作出调整才能获得最适合您业务目标的模型，重新培训和重新搜索是一个反复进行的过程。

## 完整funnel建模

{{release-limited-testing-section}}

全面funnel建模允许您为其funnel的实际阶段建模。 例如，从新闻稿注册到购买。 完整funnel建模显示了营销如何通过该funnel移动客户。 完整funnel建模为上funnel渠道提供这些渠道影响下游的转化的点数，并对结果进行协调，以使贡献总计正确，且没有重复计数。

您可以使用完整funnel建模对一个较高的funnel KPI和一个较低的funnel KPI进行建模。

* 高级funnel KPI的示例包括新闻稿注册和其他品牌知名度指标。
* funnel较低量度的示例是典型的转化量度，如收入和订单。

在注重转化的MMM模型中，上层funnel策略往往信用较低。 完整funnel建模可帮助您了解：

* 哪些媒体和营销策略帮助实现了funnel的上层目标。
* 哪些媒体和营销策略对转化目标产生了间接影响。 funnel模型上方的权重作为下方funnel模型的输入，以赋予相关的媒体和营销策略更高的权重。

在[构建模型](#build-models)时配置完整的funnel建模。

## 构建模型

要构建模型，请使用选择&#x200B;**[!UICONTROL Open model canvas]**&#x200B;时可用的Marketing Campaign Analytics分步引导式模型配置流程。 有关更多详细信息，请参阅[构建模型](build.md)。

## 管理模型

要查看当前模型的表格，请在Marketing Campaign Analytics界面中执行以下操作：

1. 左边栏中的Select ![FileDataS2](/help/assets/icons2/FileData.svg) **[!UICONTROL Models]**。

1. 您会看到当前模型的表。

   表列指定有关模型的详细信息。

   | 列名 | 详细信息 |
   |---|---|
   | **[!UICONTROL Name]** | 模型的名称。 如果为模型启用了完整funnel建模，您将看到[!BADGE 完整funnel]{type=Informative}标记。 |
   | **[!UICONTROL Description]** | 模型的描述。 |
   | **[!UICONTROL Conversion event]** | 您为模型选择的转换。 |
   | **[!UICONTROL Run frequency]** | 训练模型的运行频率。 |
   | **[!UICONTROL Last run]** | 模型上次训练的日期和时间。 |
   | **[!UICONTROL Status]** | 模型的状态。 |

   要按升序![ArrowMoveUpS2](/help/assets/icons2/ArrowMoveUp.svg)或降序![ArrowMoveDownS2](/help/assets/icons2/ArrowMoveDown.svg)对任意列的表进行排序，请选择列的标题。

   要对&#x200B;**[!UICONTROL Name]**&#x200B;列进行排序或调整其大小，请选择&#x200B;**[!UICONTROL Name]** ![V形向下](/help/assets/icons/ChevronDown.svg)。 从上下文菜单中选择&#x200B;**[!UICONTROL Sort ascending]**、**[!UICONTROL Sort descending]**&#x200B;或&#x200B;**[!UICONTROL Resize column]**。 要调整&#x200B;**[!UICONTROL Name]**&#x200B;列的大小，请将鼠标悬停在列分隔符上。

   模型的报告状态取决于模型在其生命周期中的位置。 例如，模型是否创建、（重新）训练成功与否或（重新）评分成功与否。

   在下表中：

   * ![复选标记](/help/assets/icons/Checkmark.svg) — 表示在模型生命周期中成功执行了某个步骤。
   * ![时钟](/help/assets/icons/Clock.svg) — 表示模型生命周期中某个步骤的当前正在执行。
   * ![Close](/help/assets/icons/Close.svg) — 表示模型生命周期中的步骤执行失败。

   | 状态 | [生成](/help/models/build.md) | [培训](/help/models/train-score.md#train) | [得分](/help/models/train-score.md#score) | [重新培训](/help/models/train-score.md#train) | [Recore](/help/models/train-score.md#score) |
   |---|:---:|:---:|:---:|:---:|:---:|
   | 进行中 | ![复选标记](/help/assets/icons/Checkmark.svg) | | | | |
   | 进行中 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![时钟](/help/assets/icons/Clock.svg) | | | |
   | 进行中 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![时钟](/help/assets/icons/Clock.svg) | | |
   | 进行中 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![时钟](/help/assets/icons/Clock.svg) | |
   | 进行中 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![时钟](/help/assets/icons/Clock.svg) |
   | 训练失败 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![关闭](/help/assets/icons/Close.svg) | | | |
   | 训练失败 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![关闭](/help/assets/icons/Close.svg) | |
   | 培训成功 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | | | |
   | 培训成功 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | |
   | 评分失败 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![关闭](/help/assets/icons/Close.svg) | | |
   | 评分失败 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![关闭](/help/assets/icons/Close.svg) |
   | 评分成功 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | | |
   | 评分成功 | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) | ![复选标记](/help/assets/icons/Checkmark.svg) |

   {style="table-layout:fixed"}

1. 若要更改为列表显示的列，请选择![列设置](/help/assets/icons/ColumnSetting.svg)并打开![检查](/help/assets/icons/Checkmark.svg)或关闭列。

您可以对特定模型执行以下操作。

### 模型洞察

模型洞察功能仅适用于已成功训练和评分的模型。

要查看模型的见解，请执行以下操作：

1. 左边栏中的Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]**。
1. Select模型名称。

您被重定向到[模型分析](insights.md)。

### 查看详细信息

要查看模型的更多详细信息，请执行以下操作：

1. 左边栏中的Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]**。

1. 用于显示弹出窗口的模型的Select ![信息](/help/assets/icons/Info.svg)，详细信息包括&#x200B;**[!UICONTROL Description]**、**[!UICONTROL Run frequency]**、**[!UICONTROL Last run status]**、**[!UICONTROL Spend share]**&#x200B;等。




### 复制

您可以快速复制模型。

1. 左边栏中的Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]**。

1. 模型的Select ![更多](/help/assets/icons/More.svg)，并从上下文菜单中选择&#x200B;**[!UICONTROL Duplicate]**。

您将被重定向到创建新模型的步骤，其中提议的名称由附加了&#x200B;**[!UICONTROL (Copy)] (_n_)**&#x200B;的原始模型名称组成。

### Edit

您可以编辑模型的名称、描述以及训练和评分计划。

1. 左边栏中的Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]**。

1. 模型的Select ![更多](/help/assets/icons/More.svg)，并从上下文菜单中选择&#x200B;**[!UICONTROL Edit]**。

   在&#x200B;**[!UICONTROL Edit model]**&#x200B;对话框中：

   ![编辑模型](../assets/model-edit.png)

   * 输入新的&#x200B;**[!UICONTROL Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**。

   * 要启用计划，请启用&#x200B;**[!UICONTROL Enable schedule model training and scoring]**。 您只能为经过训练和评分的模型启用计划。

     1. Select a **[!UICONTROL Scoring frequency]**：

        * **[!UICONTROL Daily]**：输入有效的时间（例如`10:00 am`）或使用![时钟](/help/assets/icons/Clock.svg)定义时间。
        * **[!UICONTROL Weekly]**： Select每周一天并输入有效时间（例如`10:00 am`）或使用![时钟](/help/assets/icons/Clock.svg)定义时间。
        * **[!UICONTROL Monthly]**：从“在每次运行时运行”下拉菜单中Select每月日期，并输入有效时间（例如`10:00 am`）或使用![时钟](/help/assets/icons/Clock.svg)定义时间。

     1. 从下拉菜单&#x200B;**[!UICONTROL Monthly]**、**[!UICONTROL Quarterly]**、**[!UICONTROL Yearly]**&#x200B;或&#x200B;**[!UICONTROL None]** Select a **[!UICONTROL Training frequency]**。

   * 如果启用了完整funnel模型，则会禁用选项&#x200B;**[!UICONTROL Enable full funnel attribution]**。 在模型上启用该选项后，就无法关闭完整的funnel建模。

   * 要[使得分数据可用于Customer Journey Analytics](build.md#customer-journey-analytics)，请选择&#x200B;**[!UICONTROL Enable scores for Customer Journey Analytics]**。

     为Customer Journey Analytics启用得分后，除非删除模型，否则无法禁用此设置。

   * 要更新[粒度分析报告字段](/help/models/build.md#granular-insights-reporting-fields)，请在&#x200B;**[!UICONTROL Granular Insights Reporting Fields]**&#x200B;部分中：
     1. Select **[!UICONTROL Includes]**&#x200B;下&#x200B;**[!UICONTROL _Select协调字段_]**&#x200B;中的一个或多个协调字段。 将选定的协调字段添加到该小组中。
     1. Select **[!UICONTROL *协调字段&#x200B;*]**![CrossSize100](/help/assets/icons/CrossSize100.svg)，用于从包含选定协调字段的容器中删除协调字段。
     1. Select **[!UICONTROL Clear all]**&#x200B;以删除所有选定的协调字段。

     >[!IMPORTANT]
     >应复制任何具有2026年1月12日之前创建的MTA的模型，以启用精细的模型洞察。<br/>
     >任何现有模型都需要进行重定向，才能在得分数据中反映更新的粒度维度。
     >

1. 选择 **[!UICONTROL Save]**。

### 训练

当您想要包含新的增量营销和因子数据时，请重新训练模型。 有关详细信息，请参阅[训练和评分模型](train-score.md#train)。

### 得分

您可以根据新的营销数据对模型递增计分，或针对特定日期范围对模型重新计分。 有关详细信息，请参阅[训练和评分模型](train-score.md#score)。

### 删除模型

要删除模型，请执行以下操作：

1. 左边栏中的Select ![FileData](/help/assets/icons/FileData.svg) **[!UICONTROL Models]**。
1. 模型的Select ![更多](/help/assets/icons/More.svg)，并从上下文菜单中选择&#x200B;**[!UICONTROL Delete]**。 或者，从蓝色操作栏中选择![删除](/help/assets/icons/Delete.svg) **[!UICONTROL Delete]**。
1. 在&#x200B;**[!UICONTROL Delete model]**&#x200B;确认对话框中Select **[!UICONTROL Delete]**&#x200B;删除模型。 取消Select **[!UICONTROL Cancel]**。

要删除多个模型，请执行以下操作：

1. Select多个模型。
1. 从蓝色操作栏中，选择![删除](/help/assets/icons/Delete.svg) **[!UICONTROL Delete]**&#x200B;以删除模型。
1. 在&#x200B;**[!UICONTROL Delete *x *模型]**&#x200B;确认对话框中，单击Select **[!UICONTROL Delete]**&#x200B;删除模型。 取消Select **[!UICONTROL Cancel]**。

