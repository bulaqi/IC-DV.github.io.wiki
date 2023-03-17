# 1. 预知识
    interface的信号可以不连接到DUT上，可以利用该信号实现 接收N个数据后，才结束平台

# 2.思路
  思路，在用例fork一个线程，该线程检测初始是否是有N次

# 3. 实例

- 1. interface(声明信号，信号复位逻辑，只维持1拍)
~~~
logic nxt_xx_done;
...
always@(posedge  sys_clk) begin
	if(nxt_xx_done == 1'b1) begin
		nxt_xx_dones <=1'b1
	end else begin
		nxt_xx_done <=1'b0
	end
end
~~~

- 2. out_monitor( 置位计数信号信号)
~~~
...
task xx::rcv_wait_done(axi_transcaion tr)
    if(tr.addr) 
	xx_vif.nxt_xx_done << 1;
endtask
...
~~~

- 3. basic_tc(信号的逻辑处理)
~~~
task xx_basic_tc::wait_done
	@(posedge top_vif.axi_clk iff(top_vif.nxt_xx_done ==1'b1));
endtask
~~~

- 4. 用例中xx_test.sv
~~~
fork
	repeat(N) begin
		`uvm_do_with(my_transacion)
	end
	
	repeat(N) begin
		wait_mo_rcv_done();
	end	
join
~~~