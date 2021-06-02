您可以通过index → Home 进入索引界面来创建及管理索引
* [创建新索引](#创建新索引)
* [重新索引（Reindex）](#重新索引（Reindex）)
* [查看单个索引状态](#查看单个索引状态)
* [查看索引历史](#查看索引历史)
* [测试索引](#测试索引)

## 创建新索引
在创建索引前，您必须先创建[映射信息](#https://github.com/soco-ai/soco-search-tutorial/wiki/%E4%BB%AA%E8%A1%A8%E7%9B%98%E6%98%A0%E5%B0%84%EF%BC%88Dashboard-Mapping%EF%BC%89), 在index→ Home界面下，点击“New Index”按钮创建一个新的索引
![](https://github.com/soco-ai/soco-search-tutorial/blob/main/Tutorial%20Images/Dashboard%20Index%20New%20Index.png)

* 索引ID（Index Id）：创建索引后无法更改。它必须是小写字符或数字的组合。
* 映射设置(Mapping Settings)：在下拉列表中选择现有映射之一，您可以在下方预览和修改您的映射。

## 重新索引（Reindex）
创建完索引之后，您需要进行Reindex以建立索引信息，您可以通过首页的Renindex Now按钮跳转到Reindex界面，或者直接点击Reindex菜单跳转。您需要选择Mapping对应的数据集名称以进行Reindex的操作，您可以在下拉菜单中选择数据集，并且在下方预览映射设置及数据集的数据节选。当您满意于您的选择之后，您可以点击Reindex按钮进行索引的操作。

## 查看单个索引状态
当您完成Reindex操作后，系统将在后台处理数据，您可以在Overview界面上查看索引的状态
如图所示，您可以查看上一次index操作的信息，目前正在处理的reindex状态，以及处理好的索引数据文件的范例(哪怕索引没有完全完成，您也可以查看已经处理好的索引部分的链接）
![](https://github.com/soco-ai/soco-search-tutorial/blob/main/Tutorial%20Images/Dashboard%20Index%20Individual%20Status.png)

## 查看索引历史
您可以在History页面查看索引的历史
您可以依次查看索引的数据及名称，索引开始时间及结束事件，以及处理索引所花的时间

## 测试索引
在索引完全完成后，您可以对索引进行测试。 我们提供了所有的API以供选择，您可以在左侧点击您想要应用的API信息，并且使用编辑界面修改要发的API请求，点击Send之后，在结果界面会显示API返回的结果