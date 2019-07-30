## Elasticsearch教程
全文搜索属于最常见的需求，开源的[Elasticsearch](https://www.elastic.co/cn/)是目前全文搜索引擎的首选。
Elasticsearch是Lucene的封装，为其提供了REST API的操作接口，开箱即用。
### 一、安装
--------
1. 安装需求: java 8环境
2. [安装地址](https://www.elastic.co/cn/products/elastic-stack)
3. 启动Elasticsearch
   ~~~~~
   ./bin/elasticsearch
   ~~~~~
    备注: 如果出现`"max virtual memory areas vm.maxmapcount [65530] is too low"`,需要运行下面的命令:
    ~~~~
    sudo sysctl -w vm.max_map_count=262144
    ~~~~
4. 如果安装成功，Elastic 就会在默认的9200端口运行。
    ~~~~
    $ curl localhost:9200

    {
    "name" : "atntrTf",
    "cluster_name" : "elasticsearch",
    "cluster_uuid" : "tf9250XhQ6ee4h7YI11anA",
    "version" : {
        "number" : "5.5.1",
        "build_hash" : "19c13d0",
        "build_date" : "2017-07-18T20:44:24.823Z",
        "build_snapshot" : false,
        "lucene_version" : "6.6.0"
    },
    "tagline" : "You Know, for Search"
    }
    ~~~~
5. 默认情况下，Elastic 只允许本机访问，如果需要远程访问，可以修改 Elastic 安装目录的config/elasticsearch.yml文件，去掉network.host的注释，将它的值改成0.0.0.0，然后重新启动 Elastic。
   ~~~~
   network.host: 0.0.0.0
   ~~~~
### 二、基本概念
---------
1. Node 与 Cluster \
    Elastic 本质上是一个分布式数据库，允许多台服务器协同工作，每台服务器可以运行多个 Elastic 实例。单个 Elastic 实例称为一个节点（node）。一组节点构成一个集群（cluster）。
2. Index \
   Elastic 会索引所有字段，经过处理后写入一个反向索引（Inverted Index）。查找数据的时候，直接查找该索引。\
   所以，Elastic 数据管理的顶层单位就叫做 Index（索引)。\
   下面的命令可以查看当前节点的所有 Index。
    ~~~~
    $ curl -X GET 'http://localhost:9200/_cat/indices?v'
    ~~~~
3. Document
   Index 里面单条的记录称为Document。许多条Document构成了一个Index。\
   Document使用JSON格式表示,如下:
   ~~~~
   {
    "user": "张三",
    "title": "工程师",
    "desc": "数据库管理"
    }
   ~~~~
   同一个Index里面的Document，不要求有相同的结构，但是最好保持相同，这样有利于提高搜索效率。
4. Type \
   Document 可以分组，比如weather这个Index里面，可以按城市分组，也可以按气候分组。它是虚拟的逻辑分组，**用来过滤Document。** \
   列出每个 Index 所包含的 Type.
   ~~~~
   $ curl 'localhost:9200/_mapping?pretty=true'
   ~~~~
   根据规划，Elastic 6.x 版只允许每个 Index 包含一个 Type，7.x 版将会彻底移除 Type。
### 三、中文分词设置
------------
1. 安装中文分词插件。\
    这里使用的是[ik](https://github.com/medcl/elasticsearch-analysis-ik/)，也可以考虑其他插件（比如 [smartcn](https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-smartcn.html)）
    ~~~~
    $ ./bin/elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v5.5.1/elasticsearch-analysis-ik-5.5.1.zip
    ~~~~
2. 重新启动Elasticsearch
3. 新建一个 Index，指定需要分词的字段 \
    ~~~~
    $ curl -X PUT 'localhost:9200/accounts' -d '
    {
    "mappings": {
        "person": {
        "properties": {
            "user": {
            "type": "text",
            "analyzer": "ik_max_word",
            "search_analyzer": "ik_max_word"
            },
            "title": {
            "type": "text",
            "analyzer": "ik_max_word",
            "search_analyzer": "ik_max_word"
            },
            "desc": {
            "type": "text",
            "analyzer": "ik_max_word",
            "search_analyzer": "ik_max_word"
            }
        }
        }
    }
    }'
    ~~~~
    上面代码中，首先新建一个名称为accounts的 Index，里面有一个名称为person的 Type。person有三个字段。
    ~~~~
    - user
    - title
    - account
    ~~~~
    上面代码中，analyzer是字段文本的分词器，search_analyzer是搜索词的分词器。ik_max_word分词器是插件ik提供的，可以对文本进行最大数量的分词。
### 四、分词
------------
1. 搜索引擎的核心是倒排索引，而倒排索引的基础就是分词。所谓分词可以简单理解为将一个完整的句子切割为一个个单词的过程。在 es 中单词对应英文为 term。我们简单看个例子：
ES 的倒排索引即是根据分词后的单词创建，即 我、爱、北京、天安门这4个单词。这也意味着你在搜索的时候也只能搜索这4个单词才能命中该文档。
2. es分词分为读时分词和写时分词
   - 读时分词:
      - 发生在用户查询时
      - 分词结果只存在内存中，查询结束就会消失
   - 写时分词：
      - 文档写入时
      - 对文档分词后，将结果存入倒排序索引，并以文件的形式存放在磁盘中。
      - 可以通过api查看写时分词的结果:
        ~~~~
        POST test/_analyze
        {
        "field": "msg",
        "text": "Eating an apple a day keeps doctor away"
        }
        ~~~~
        其中 test为索引名，_analyze 为查看分词结果的 endpoint，请求体中 field 为要查看的字段名，text为具体值。该 api 的作用就是请告诉我在 test 索引使用 msg 字段存储一段文本时，es 会如何分词。
        返回结果如下:
        ~~~~
        {
        "tokens": [
            {
            "token": "eating",
            "start_offset": 0,
            "end_offset": 6,
            "type": "<ALPHANUM>",
            "position": 0
            },
            {
            "token": "an",
            "start_offset": 7,
            "end_offset": 9,
            "type": "<ALPHANUM>",
            "position": 1
            },
            {
            "token": "apple",
            "start_offset": 10,
            "end_offset": 15,
            "type": "<ALPHANUM>",
            "position": 2
            },
            {
            "token": "a",
            "start_offset": 16,
            "end_offset": 17,
            "type": "<ALPHANUM>",
            "position": 3
            },
            {
            "token": "day",
            "start_offset": 18,
            "end_offset": 21,
            "type": "<ALPHANUM>",
            "position": 4
            },
            {
            "token": "keeps",
            "start_offset": 22,
            "end_offset": 27,
            "type": "<ALPHANUM>",
            "position": 5
            },
            {
            "token": "doctor",
            "start_offset": 28,
            "end_offset": 34,
            "type": "<ALPHANUM>",
            "position": 6
            },
            {
            "token": "away",
            "start_offset": 35,
            "end_offset": 39,
            "type": "<ALPHANUM>",
            "position": 7
            }
        ]
        }
        ~~~~
3. es提供的分词器
   - standard 默认
   - english
   - Whitespace
   - Keyword
4. 自定义分词器
   ~~~~
   POST _analyze
    {
    "char_filter": [], 
    "tokenizer": "standard",
    "filter": [
        "stop",
        "lowercase",
        "stemmer"
    ],
    "text": "Eating an apple a day keeps doctor away"
    }
   ~~~~
### 五、倒排序索引
--------
详见 : [Elasticsearch 倒排索引原理](https://zhuanlan.zhihu.com/p/33671444)

### 参考文档
---------
  - [全文搜索引擎 Elasticsearch 入门教程](http://www.ruanyifeng.com/blog/2017/08/elasticsearch.html)
  - [ElasticSearch 官方手册](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html)
  - [A Practical Introduction to Elasticsearch](https://www.elastic.co/cn/blog/a-practical-introduction-to-elasticsearch)
  - [掌握 analyze API，一举搞定 Elasticsearch 分词难题](https://elasticsearch.cn/article/771)
  - [Elasticsearch 倒排索引原理](https://zhuanlan.zhihu.com/p/33671444)