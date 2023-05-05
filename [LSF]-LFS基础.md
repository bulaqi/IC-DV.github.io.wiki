#### 一、LSF 基本介绍
LSF（Load Sharing Facility）是IBM旗下的一款分布式集群管理系统软件，负责计算资源的管理和批处理作业的调度。它给用户提供统一的集群资源访问接口，让用户透明地访问整个集群资源。\
LSF的功能和命令非常多，这里主要介绍普通用户常用命令，更详细的命令文档参见 \
https://www.ibm.com/docs/en/spectrum-lsf/10.1.0?topic=reference-command
#### 二、提交作业
与PBS不同，大部分情况下，可以不需要写作业脚本，直接一行命令就可以提交作业：
~~~
bsub -J blast -n 10 -R span[hosts=1] -o %J.out -e %J.err -q normal "blastn -query ./ZS97_cds.fa -out ZS97_cds -db ./MH63_cds -outfmt 6 -evalue 1e-5 -num_threads \$LSB_DJOB_NUMPROC"
~~~
##### 1.LSF作业脚本1-串行作业（单节点）
LSF中用户运行作业的主要方式为，编写LSF作业脚本，使用bsub命令提交作业脚本。如下所示为使用LSF脚本blastn.lsf
~~~
#BSUB -J blast
#BSUB -n 10
#BSUB -R span[hosts=1]
#BSUB -o %J.out
#BSUB -e %J.err
#BSUB -q normal
time blastn -query ./ZS97_cds.fa -out ZS97_cds -db ./MH63_cds -outfmt 6 -evalue 1e-5 -num_threads $LSB_DJOB_NUMPROC
~~~
或者可以提交作业blastn.lsf
##### 2.LSF作业脚本2-并行作业（多节点）
#### 三、LSF批量提交作业及注意事项
#### 四、LSF提交批量流程作业
#### 五、LSF交互作业
#### 六、查询作业
#### 七、修改排队作业运行参数
#### 八、挂起/恢复作业
#### 九、调整排队作业顺序
#### 十、查询输出文件
#### 十一、终止作业
#### 十二、资源查看