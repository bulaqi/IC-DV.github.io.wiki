为什么引入包?
在verilog中，变量、任务和函数的声明都在module..endmodule之间，声明的对象都是局部的。不能全局声明。如果一个声明在多个设计块中用到，必须在每个块中声明。

Systemverilog可以使用typedef用户自定义类型，会在多个模块中使用这个类型，verilog需要在多个模块中使用这个类型。引入了包的概念。

1.1 包的定义


可以使多个模块共享用户自定义类型。在package和endpackage之间定义。

包中可综合的结构有

①paramater和 localparam 常量定义(不能被重新定义，在包中，parameter和localparam是相同的)

②const变量定义

③typedef用户定义

④task和function定义

⑤从其他包中import语句

⑥操作符重载定义
~~~
package definitions;
    parameter VERSION = '1.1';
    typedef enum {ADD,SUB,MUL} opcodes_t;
 
    typedef struct{
        logic[31:0] a,b;
        opcodes_t opcode;
    }instruction_t;
 
    function automatic[31:0] multiplier(input [31:0] a,b);
    return a*b;
    endfunction
 
endpackage
~~~
1.2 引用包的内容

①使用作用域解析操作符 “：：”

可以通过包的名称直接引用包，选择包中特定的定义或声明