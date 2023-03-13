# 组成
   寄存器模型主要功能分为4部分，分别是
   寄存器模型ral文件
   env中寄存器模式的例化已经工作模式设置
   寄存器模型的时序的组件，eg，AHB_seq 或者Cbus等时序总线
   寄存器模型的调用
   
## 1.    寄存器模型ral文件
该文件一般是由脚本生成
## 2.    env中寄存器模式的例化已经工作模式设置
   声明:
~~~
reg_model  rm;
~~~

build_phase中设置
~~~
   rm = reg_model::type_id::create("rm", this);
   rm.configure(null, "");
   rm.build();
   rm.lock_model();
   rm.reset();
   reg_sqr_adapter = new("reg_sqr_adapter");
   env.p_rm = this.rm;
~~~

connecet_phase中设置
~~~
function void base_test::connect_phase(uvm_phase phase);
   super.connect_phase(phase);
   v_sqr.p_my_sqr = env.i_agt.sqr;
   v_sqr.p_bus_sqr = env.bus_agt.sqr;
   v_sqr.p_rm = this.rm;
   rm.default_map.set_sequencer(env.bus_agt.sqr, reg_sqr_adapter);
   rm.default_map.set_auto_predict(1);
endfunction
~~~

## 3.    寄存器模型的时序的组件
## 4.    寄存器模型的调用
## 5.    常用的方法