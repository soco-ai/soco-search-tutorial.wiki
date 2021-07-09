您可以使用我们所提供的API来更新mappings，下面为更新mappings的API格式：
```
POST http://{{soco-search-server}}/v1/index/update_mappings
BODY:
{
  "mappings": "{{soco-search-mappings}}",
  "index_id": "{{index_id}}"
}
```
## 示例
在本例中，我们希望能更新某个model_id的图片索引的mappings，从原本的`"bert-base-chinese"`， 更新到`"bert-base-chinese-zh_v4-10K-ab_to_abab"`

首先，我们需要使用获取mappings的API来获取当前的mappings，如下所示

```
GET http://{{soco-search-server}}/v1/index/get_mappings/image_index
```
通过上面的代码，我们可以获得以下结果

```
{
  "index_id": "image_index",
  "mappings": {
    "coco_url": [
      {
        "targetFieldName": "tss",
        "type": "term_score",
        "configs": [
          {
            "key": "save_raw",
            "value": false
          },
          {
            "key": "q_processor",
            "value": "tf_tokenize"
          },
          {
            "key": "model_id",
            "value": "bert-base-chinese"
          },
          {
            "key": "encoder_id",
            "value": "visualsparta-zh-mscoco-58"
          }
        ]
      },
      {
        "targetFieldName": "url",
        "type": "keyword",
        "configs": [
          {
            "key": "save_raw",
            "value": false
          }
        ]
      }
    ]
  }
}
```

您可以复制获得的结果，然后粘贴到更新mappings的API中，并将model_id 从 `"bert-base-chinese"` 更改为 `"bert-base-chinese-zh_v4-10K-ab_to_abab"`

下面是完整的API示例：

```
POST http://{{soco-search-server}}/v1/index/update_mappings
BODY
{
  "index_id": "image_index",
  "mappings": {
    "coco_url": [
      {
        "targetFieldName": "tss",
        "type": "term_score",
        "configs": [
          {
            "key": "save_raw",
            "value": false
          },
          {
            "key": "q_processor",
            "value": "tf_tokenize"
          },
          {
            "key": "model_id",
            "value": "bert-base-chinese-zh_v4-10K-ab_to_abab"
          },
          {
            "key": "encoder_id",
            "value": "visualsparta-zh-mscoco-58"
          }
        ]
      },
      {
        "targetFieldName": "url",
        "type": "keyword",
        "configs": [
          {
            "key": "save_raw",
            "value": false
          }
        ]
      }
    ]
  }
}
```

请注意，我们不能够直接更改类型（比如更新“keyword”类型到“term-score”类型）因为这意味着要重新进行索引的操作。
