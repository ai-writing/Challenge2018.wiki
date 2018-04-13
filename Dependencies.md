1. Stanford Parser

  - 确认已经安装 JDK 8.0 或以上版本。[链接](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  - 下载 Stanford Parser 3.8.0。[链接](https://nlp.stanford.edu/software/stanford-parser-full-2017-06-09.zip)
  - 把其中的 `stanford-parser-3.8.0-models.jar` 添加到 `papersmith/editor/grammar/articleCheck/src/Parser_lib/` 下

2. nltk

  - 在 python 虚拟环境中，`pip install nltk`
  - 运行 python，输入以下命令安装所需的包：
  ```
    import nltk
    nltk.download('punkt')
    nltk.download('averaged_perceptron_tagger')
  ```