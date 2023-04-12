代码变成可执行文件，叫做[编译](https://www.ruanyifeng.com/blog/2014/11/compiler.html)（compile）；先编译这个，还是先编译那个（即编译的安排），叫做[构建](https://en.wikipedia.org/wiki/Software_build)（build）
# 一、Make的概念
Make这个词，英语的意思是"制作"。Make命令直接用了这个意思，就是要做出某个文件。比如，要做出文件a.txt，就可以执行下面的命令。

~~~
$ make a.txt
~~~
但是，如果你真的输入这条命令，它并不会起作用。因为Make命令本身并不知道，如何做出a.txt，需要有人告诉它，如何调用其他命令完成这个目标。

比如，假设文件 a.txt 依赖于 b.txt 和 c.txt ，是后面两个文件连接（cat命令）的产物。那么，make 需要知道下面的规则。

~~~
a.txt: b.txt c.txt
    cat b.txt c.txt > a.txt
~~~
也就是说，make a.txt 这条命令的背后，实际上分成两步：第一步，确认 b.txt 和 c.txt 必须已经存在，第二步使用 cat 命令 将这个两个文件合并，输出为新文件。

像这样的规则，都写在一个叫做Makefile的文件中，Make命令依赖这个文件进行构建。Makefile文件也可以写为makefile， 或者用命令行参数指定为其他文件名。

~~~
$ make -f rules.txt
# 或者
$ make --file=rules.txt
~~~
上面代码指定make命令依据rules.txt文件中的规则，进行构建。

总之，make只是一个根据指定的Shell命令进行构建的工具。它的规则很简单，你规定要构建哪个文件、它依赖哪些源文件，当那些文件有变动时，如何重新构建它。

# 二、Makefile文件的格式
构建规则都写在Makefile文件里面，要学会如何Make命令，就必须学会如何编写Makefile文件。
## 2.1 概述
### 2.2 目标（target）
### 2.3 前置条件（prerequisites）
### 2.4 命令（commands）

# 三、Makefile文件的语法
### 3.1 注释
### 3.2 回声（echoing）
### 3.3 通配符
### 3.4 模式匹配
### 3.6 内置变量（Implicit Variables）
### 3.7 自动变量（Automatic Variables）
### 3.8 判断和循环
### 3.9 函数


# 四、Makefile 的实例
### （1）执行多个目标
### （2）编译C语言项目
