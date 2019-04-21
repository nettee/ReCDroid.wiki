# Part-of-speech (POS) tagging

```Python
import spacy

nlp = spacy.load('en_core_web_sm')
doc = nlp(u'Click easy level')

for token in doc:
    print(token.text, token.pos_, token.tag_, token.dep_)
```

Output:

```plain
Click VERB VB ROOT
easy ADJ JJ amod
level NOUN NN dobj
```

各个标签的含义：

+ Text：原本的单词
+ POS: part-of-speech tag
+ Tag: detailed part-of-speech tag
+ Dep: Syntactic dependency (即 token 之间的依赖关系)

参考资料：

+ [spaCy doc - Linguistic features](https://spacy.io/usage/linguistic-features)
+ [NLP dependency labels list](https://github.com/clir/clearnlp-guidelines/blob/master/md/specifications/dependency_labels.md)