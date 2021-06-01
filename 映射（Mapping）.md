# 映射（Mapping）

映射是定义文档及其包含的字段的存储和索引方式的过程。
在插入数据时，需要定义源字段（source field）和目标字段(target field)。映射由一个或几个源字段组成，一个源字段可以包含一个或多个目标字段。

## 源字段(Source Field)
source field即为输入数据的字段。每个source field都有一个source field name，以及一个或多个target field

## 目标字段(target field)
target field 是建立索引后将用于使用的字段。一个目标配置字典需要以下key：
* 目标字段名（targetFieldName）
* 类型（type）
* 配置（configs）

### 目标字段名（targetFieldName）
targetFieldName是索引后使用的字段名称。

### 类型（type）
确定目标字段是哪种类型。某些类型具有必须填写的配置

| 类型      | 必须配置 | 样例映射 | 样例数据                                                                                                                                                                                                                                                                                    |
|------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----| 
| [text](###Text)       | lang, [index](####Index)| {    "targetFieldName": "text_bm25",    "type": "text",    "configs": [      {        "key": "index",        "value": "bm25"      },      {        "key": "lang",        "value": "en"      },      {        "key": "chunk_mode",        "value": {"lang":"en","size":4,"stride":2}      }    ]  } | "Joseph Robinette Biden Jr. is an American politician serving as the 46th president of the United States."| 
| [term_score](###Term_score) | [encoder_id](####encoder_ids)       | {    "targetFieldName": "tss",    "type": "term_score",    "configs": [      {        "key": "encoder_id",        "value": "bert-base-uncase-ti-log-max-320head-snm"      }    ]  }                                                                                                                | {"term1":1, "term2":2,...}|
| vector     | num_dim          | {    "targetFieldName": "v1",    "type": "vector",    "configs": [      {        "key": "num_dim",        "value": 300      }    ]  }                                                                                                                                                              | [1,2,31,2,3] |
| keyword    |        -          | {    "targetFieldName": "x",    "type": "keyword" }                                                                                                                                                                                                                                                                                                   | "Pittsburgh"
| int        |        -          |  {    "targetFieldName": "x",    "type": "int" }                                                                                                                                                                                                                                                                                                  | 1 |
| float      |        -          |  {    "targetFieldName": "x",    "type": "float" }                                                                                                                                                                                                                                                                                                  | 1.0 |
| date       |        -          |  {    "targetFieldName": "x",    "type": "date" }                                                                                                                                                                                                                                                                                                  | - |

### 配置（configs）
除了每种类型的必需配置。您还可以添加自定义配置。有关自定义配置的更多信息将在稍后推出。
目标字段类型(target field types)
目标字段类型可以是以下类型中的任意一个 {"keyword", "text", "term_score", "vector", "datetime", "int", "float"}.、

### 关键字 （keyword）
“关键字”用于存储字符串数据类型。

### 文本（Text）
“文本”同样用于存储字符串数据类型。文本数据类型和关键字数据类型之间的主要区别是在文本类型在索引时仅分析文本字段，而不分析关键字字段。这就是说，在索引时，文本字段被分解成它们各自的term，以允许部分匹配，而关键字字段则按原样索引.例如，如果文本字段中包含“公鸡每天打鸣”的值，则将为其所有单独的构成编制索引为：“公鸡”，“打鸣”和“每天”；对这些term的任何一项的查询都将返回这个字符串，然而如果对同一个字符串用关键词类型来索引，则不会对这个字符串进行拆分，只有查询完全匹配的“公鸡每天打鸣”才会返回这个字符串。

由于文本字段是通过这种方式进行分析的，所以它们无法按字母顺序排序。而关键字字段则可以按按典型的字母顺序进行排序。
根据不同的情况，这两种数x据类型都非常有优势。
### Term Score
'term_score'是字典数据类型，他的key是term，值则是int或float。 'term_score'经常与sparse encoders或plugin一起使用


### 编码器id （encoder_ids）：
中文文本编码器：“ bert-base-zh-mean-tokens”
中文文本编码器（Distilled）：“ bert-base-zh-distill”
英文文本-sparta：“ bert-base-uncase-ti-log-max-320head-snm”
英文视觉编码器：“ visualsparta-mscoco-68.2”

Term Score的例子：
```json
        {
          "targetFieldName": "tss",
          "type": "term_score",
          "configs": [
            {
              "key": "encoder_id",
              "value": "visualsparta-mscoco-68.2"
            }
          ]
        }
```


