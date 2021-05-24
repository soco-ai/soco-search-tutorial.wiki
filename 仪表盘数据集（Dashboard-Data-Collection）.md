您可以在“数据收集页面”中查看和管理数据。目前，我们仅支持通过API添加数据，将来我们将支持直接从仪表板添加数据。
* [数据主页](https://github.com/soco-ai/soco-search/wiki/%E4%BB%AA%E8%A1%A8%E7%9B%98%E6%95%B0%E6%8D%AE%E9%9B%86%EF%BC%88Dashboard-Data-Collection%EF%BC%89#%E6%95%B0%E6%8D%AE%E4%B8%BB%E9%A1%B5)
* [创建数据集](https://github.com/soco-ai/soco-search/wiki/%E4%BB%AA%E8%A1%A8%E7%9B%98%E6%95%B0%E6%8D%AE%E9%9B%86%EF%BC%88Dashboard-Data-Collection%EF%BC%89#%E5%88%9B%E5%BB%BA%E6%95%B0%E6%8D%AE%E9%9B%86)
* [查看数据集详情](https://github.com/soco-ai/soco-search/wiki/%E4%BB%AA%E8%A1%A8%E7%9B%98%E6%95%B0%E6%8D%AE%E9%9B%86%EF%BC%88Dashboard-Data-Collection%EF%BC%89#%E6%95%B0%E6%8D%AE%E6%94%B6%E9%9B%86%E8%AF%A6%E7%BB%86%E4%BF%A1%E6%81%AF)
* [查看与本数据集相关的索引](https://github.com/soco-ai/soco-search/wiki/%E4%BB%AA%E8%A1%A8%E7%9B%98%E6%95%B0%E6%8D%AE%E9%9B%86%EF%BC%88Dashboard-Data-Collection%EF%BC%89#%E6%9F%A5%E7%9C%8B%E4%B8%8E%E6%9C%AC%E6%95%B0%E6%8D%AE%E9%9B%86%E7%9B%B8%E5%85%B3%E7%9A%84%E7%B4%A2%E5%BC%95)


## 数据主页
数据收集列表将显示在数据主页上，您可以查看收集名称，上次更新时间以及每个数据收集内的数据编号。
![Data Collection](https://github.com/soco-ai/soco-search/blob/main/WikiResource/Data%20Page/Data%20Page%20Home.png)

## 创建数据集
若您选择手动添加数据的方法，你需要在JSON Data处输入或复制json数据
![](https://github.com/soco-ai/soco-search/blob/main/WikiResource/Data%20Page/create%20by%20files.png)
若您选择通过json文件中创建，则需要点击或拖拽您的文件，在上传后创建数据集。
![](https://github.com/soco-ai/soco-search/blob/main/WikiResource/Data%20Page/create%20by%20files.png)

无论哪种方式，您都需要为您的数据集命名，并且名字不可与其他数据集重复。


在创建完数据集后，请稍等一段时间，SOCO会在后台处理这些文件，您可以刷新以查看您刚创建的数据集。

## 数据收集详细信息
单击数据收集名称以查看此数据收集的详细信息。详细页面分为两部分，左边的部分在列表视图中显示此集合的所有数据ID，右边的部分告诉您每个数据的内容。您可以点击数据id以阅览数据详情。我们支持从仪表板上删除数据（未来我们会支持在仪表盘上编辑数据）。您可以使用该复选框同时删除多个或所有数据。

同时，您也可以点击“Download Sample Dataset”按钮来下载本数据集的样本数据
![Data Detailed Page](https://github.com/soco-ai/soco-search/blob/main/WikiResource/Data%20Page/Data%20Detailed%20Page.png)

## 查看与本数据集相关的索引
您可以在indexes界面下方查看所有使用本数据集的索引
![Data Index Page](https://github.com/soco-ai/soco-search/blob/main/WikiResource/Data%20Page/Data%20Index%20Page.png)