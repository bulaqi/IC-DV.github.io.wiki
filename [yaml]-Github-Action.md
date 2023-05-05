#### 1. Github Action 是什么？
是 Github 推出的持续集成工具
#### 2. 持续集成是什么？
简单说就是自动化的打包程序——如果是前端程序员，这样解释比较顺畅：
每次提交代码到 Github 的仓库后，Github 都会自动创建一个虚拟机（Mac / Windows / Linux 任我们选），来执行一段或多段指令（由我们定），例如：
~~~
npm install
npm run build
~~~
#### 3.Yaml 是什么？
我们集成 Github Action 的做法，就是在我们仓库的根目录下，创建一个 .github 文件夹，里面放一个 *.yaml 文件——这个 Yaml 文件就是我们配置 Github Action 所用的文件。
它是一个非常容易地脚本语言，如果我们不会的话，也没啥大事继续往下看就成了。
参考文档：[五分钟学习 YAML](https://link.zhihu.com/?target=https%3A//www.codeproject.com/Articles/1214409/Learn-YAML-in-five-minutes)
#### 4.Github Action 的使用限制
- 每个 Workflow 中的 job 最多可以执行 6 个小时
- 每个 Workflow 最多可以执行 72 小时
- 每个 Workflow 中的 job 最多可以排队 24 小时
- 在一个存储库的所有 Action 中，一个小时最多可以执行 1000 个 API 请求
- 并发工作数：Linux：20，Mac：5（专业版可以最多提高到 180 / 50）
#### 5.什么是 Workflow？
Workflow 是由一个或多个 job 组成的可配置的自动化过程。我们通过创建 YAML 文件来创建 Workflow 配置。
#### 5.1 如何定义 Workflow 的名字？
~~~
name
~~~
Workflow 的名称，Github 在存储库的 Action 页面上显示 Workflow 的名称。
如果我们省略 name，则 Github 会将其设置为相对于存储库根目录的工作流文件路径。
~~~
name: Greeting from Mona
on: push
~~~
#### 5.2 如何定义 Workflow 的触发器？
#### 5.3 Workflow 的 job 是什么？
##### 5.3.1 如何定义一个 job？
##### 5.3.2 如何定义 job 的名称？
##### 5.3.3 如何定义 job 的依赖？job 是否可以依赖于别的 job 的输出结果？
##### 5.3.4 如何定义 job 的运行环境？
##### 5.3.5 如何给 job 定义环境变量？
##### 5.3.6 如何使用 job 的条件控制语句？
#### 5.4 Step 属性是什么？
#### 5.5 Action 是什么？
#### 5.5.1 我们应该如何使用 Action？
#### 5.5.2 上面我们为什么要用：@v2 和 @v2-beta 呢？
#### 5.5.3 上面的 with 参数是什么意思？
#### 5.6 我们如何运行命令行命令？
##### 5.6.1 如何运行多行命令？
##### 5.6.2 如何指定 command 运行的位置？
##### 5.6.3 如何指定 shell 的类型？（使用 cmd or powershell or python？？）
#### 5.7 什么是矩阵？




