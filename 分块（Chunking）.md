当我们向ES添加一个文件时，一个字段的大小是有限制的。因此，一个巨大的文本或字符串数据应该被分割成多个小的字段，以便不超过字段的最大长度。我们可以在Soco Search中使用分块法对文档进行分割。我们提供三种类型的分块。`"chunk_mode"`，`"smart_chunk_mode"`和 `"sentence_answer_mode"`。

## Chunk Mode（普通分块模式）
在设置语言、大小和跨度时，需要使用chunk Mode。
```
{
  "key": "chunk_mode",
  "value": {"lang":"en","size":4,"stride":2}
}
```
目前，我们使用句子级别的分块。(我们以后会提供单词级别的分块)
size=4，stride=2意味着每个分块有4个句子和2个步长（Stride）。
例如说：
```
# Original Input:
[{'text': 'Acadia University is a predominantly undergraduate university '
          'located in Wolfville, Nova Scotia, Canada with some graduate '
          "programs at the master's level and one at the doctoral level. The "
          'enabling legislation consists of Acadia University Act and the '
          'Amended Acadia University Act 2000. The Wolfville Campus houses '
          'Acadia University Archives and the Acadia University Art Gallery. '
          'Acadia offers over 200 degree combinations in the Faculties of '
          'Arts, Pure and Applied Science, Professional Studies, and Theology. '
          'The student-faculty ratio is 15:1 and the average class size is 28. '
          'Open Acadia offers correspondence and distance education courses. '
          'Acadia began as an extension of Horton Academy (1828), which was '
          'founded in Horton, Nova Scotia, by Baptists from Nova Scotia and '
          "Queen's College (1838). The College was later named Acadia College. "
          'Acadia University, established at Wolfville, Nova Scotia in 1838 '
          'has a strong Baptist religious affiliation. It was designed to '
          'prepar'}]
```
在用size=4和stride=2进行分块后，文件列表变得比原来大4倍。
```
[{'text': 'Acadia University is a predominantly undergraduate university '
          'located in Wolfville, Nova Scotia, Canada with some graduate '
          "programs at the master's level and one at the doctoral level. The "
          'enabling legislation consists of Acadia University Act and the '
          'Amended Acadia University Act 2000. The Wolfville Campus houses '
          'Acadia University Archives and the Acadia University Art Gallery. '
          'Acadia offers over 200 degree combinations in the Faculties of '
          'Arts, Pure and Applied Science, Professional Studies, and '
          'Theology.'},
 {'text': 'The Wolfville Campus houses Acadia University Archives and the '
          'Acadia University Art Gallery. Acadia offers over 200 degree '
          'combinations in the Faculties of Arts, Pure and Applied Science, '
          'Professional Studies, and Theology. The student-faculty ratio is '
          '15:1 and the average class size is 28. Open Acadia offers '
          'correspondence and distance education courses.'},
 {'text': 'The student-faculty ratio is 15:1 and the average class size is 28. '
          'Open Acadia offers correspondence and distance education courses. '
          'Acadia began as an extension of Horton Academy (1828), which was '
          'founded in Horton, Nova Scotia, by Baptists from Nova Scotia and '
          "Queen's College (1838). The College was later named Acadia "
          'College.'},
 {'text': 'Acadia began as an extension of Horton Academy (1828), which was '
          'founded in Horton, Nova Scotia, by Baptists from Nova Scotia and '
          "Queen's College (1838). The College was later named Acadia College. "
          'Acadia University, established at Wolfville, Nova Scotia in 1838 '
          'has a strong Baptist religious affiliation. It was designed to '
          'prepar'}]

```
下面是另一个例子（size=4，stride=2）。当我们有10个句子['0 1 2 3 4 5 6 7 8 9']时，它将被分割成如下形式
['0 1 2 3', '2 3 4 5', '4 5 6 7', '6 7 8 9']

## Smart chunk mode（智能分块模式）
```
{
  "key": "smart_chunk_mode",
  "value": {"lang":"en"} // optional "max_length'
}
```
智能分块模式只需要设置语言。文件将根据其最大长度被自动分块。如果输入文档的长度小于最大长度（默认=8000），它将不会被分块。否则，分块中的句子数量将根据最大长度决定。例如，有四个句子（括号中为字符的数量）。S1（3000），S2（4000），S3（6000），S4（9000）。分块的结果将是如下：

| S1, S2 | S3 | S4_1, S4_2 

因为S1 + S2 的字符长度小于最大字符长度，但S1+S2+S3 的长度大于字符长度，所以它将在S2和S3之间被分块。此外，S4的长度大于最大字符长度，所以一个句子将被划分为S4_1和S4_2。

## Sentence answer mode(句子回答模式）
```
{
  "key": "sent_answer_mode",
  "value": {"lang":"en", "size":1} 
}
```
Sentence answer Mode需要输入lang和size。句子将被标记为`<a>`和`</a>`，有一个前句和一个后句。当size为2时，答案标签`<a>`和`</a>`之间的句子数量将是2个句子。例如，我们有四个句子：S1, S2, S3, S4。
使用如上参数处理完的结果如下：
```
- <a> S1 S2 </a>  S3 S4
- S1 <a> S2 S3 </a> S4
- S2 S2 <a> S3 S4 </a>
```