### - 背景
用例dut_cfg完成后，才运行rm 读取dut的配置组件

### - 说明
- 1.在单文件内，可以之间定义event 变量，然后->  @ 触发和等待事件
- 2.跨组件事件同步，必须利用env_poll，实现全局变量，具体用法见参考

### - 参考
[uvm_event的使用总结](https://blog.csdn.net/zyj0oo0/article/details/120264318)
