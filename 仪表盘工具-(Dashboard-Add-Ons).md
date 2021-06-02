你可以点击目录下方的Add-Ons按钮进入到仪表盘工具界面，可用的工具主要分为插件和编码器，插件允许您在建立索引时添加任何其他元信息。您可以在“插件页面”上创建和修改您的插件。而编码器是本产品内置的编码器，您可以在编码器页面查看每个编码器的状态。 更多关于插件的内容，请参考[插件](https://github.com/soco-ai/soco-search-tutorial/wiki/%E6%8F%92%E4%BB%B6)及[插件API](https://github.com/soco-ai/soco-search-tutorial/wiki/%E6%8F%92%E4%BB%B6-API)
![](https://github.com/soco-ai/soco-search-tutorial/blob/main/Tutorial%20Images/Dashboard%20AddOn%20Selection.png)

### 插件
* [创建新插件](#创建新插件)
* [测试插件](#测试插件)

### 编码器
* [编码器状态](#编码器状态)


## 创建新插件
要创建新插件，您只需单击“创建新插件”按钮，然后输入插件id。 ID必须仅包含小写字母，数字或下划线。

创建插件后，您将被定向到插件详细信息页面。然后，您可以添加有关此插件的信息。退出输入部分后，您输入的所有信息将自动保存，您也可以点击保存按钮手动进行保存
![](https://github.com/soco-ai/soco-search-tutorial/blob/main/Tutorial%20Images/Dashboard%20AddOn%20Plugin%20Overview.png)

### 插件信息描述
`Description`   您可以为您的插件创建描述，以帮助您了解此插件的用途。

 `Url` API 端点 Url

`Method`  我们目前支持“POST”和“GRPC”

`Type`  插件的输出数据类型

`Header` API的Header（如果适用）

`Example Input`  用于测试 API 是否有效的示例输入


## 测试插件
您可以在测试界面上测试您的插件。只需在插件的界面下切换到测试界面即可进行测试。输入的例子请参考您在创建插件时所设的示例样式。
![](https://github.com/soco-ai/soco-search-tutorial/blob/main/Tutorial%20Images/Dashboard%20AddOn%20Plugin%20Test.png)


## 编码器状态
您可以通过Add-Ons目录的二级菜单下的Encoder按钮进入到编码器界面，如图所示。
您可以在此查看编码器的名称和可用状态。
![Encoder](https://github.com/soco-ai/soco-search-tutorial/blob/main/Tutorial%20Images/Dashboard%20AddOn%20Encoder.png)