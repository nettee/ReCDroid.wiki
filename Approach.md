Section III-A 里说： 

> Next, ReCDroid determines if a sentence describes a specific type of event. To do this, we construct a vocabulary containing words that are commonly used to describe the three types of actions (e.g., “click”, “enter”, “rotate”). This vocabulary was manually constructed by manually analyzing the corpus of 813 bug reports. The frequency distribution of the words in the vocabulary can be found in our artifacts [7]. 

所谓的 vocabulary 没有找到，似乎直接写在源码 [pythonNLP.py](https://github.com/AndroidTestBugReport/ReCDroid/blob/master/source%20code/Robotium/pythonNLP.py) 里了：

+ Click: 
  + click, choose , select , lanuch , pick, tap, open, press, go, select 
+ Cancel: 
  + cancel 
+ Create: 
  + create 
+ Rotate: 
  + rotate, orientation 
+ Input: 
  + leave, left (?) 
  + input, enter, type, insert, fill, change, write, set, put, add

## Phase 1： Analyze bug reports

> Slot filling is typically treated as a
sequence classification problem in which contiguous
sequences of words are assigned semantic class
labels. 