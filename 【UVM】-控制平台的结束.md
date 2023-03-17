# 1. 预知识
    interface的信号可以不连接到DUT上，可以利用该信号实现 接收N个数据后，才结束平台

# 2.思路
  思路，在用例fork一个线程，该线程检测初始是否是有N次

# 3. 实例

#interface
~~~

logic nxt_xx_done;
always@(posedge  sys_clk) begin
	if(nxt_xx_dones == 1'b1) begin
		nxt_xx_dones <=1'b1
	end else begin
		nxt_xx_dones <=1'b0
	end
end
~~~

#out_monitor
~~~

req
task

~~~


用例中xx_test.sv
~~~

~~~