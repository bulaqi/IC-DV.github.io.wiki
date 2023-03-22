运行
~~~
vcs tb.v -full64 -sverilog -R +ntb_random_seed=auto
~~~

代码
~~~
module hello_world;
	inital beign
		int q_rand;
		std::randmize(q_rand);
		$display("q_rand=%0d",q_rand);// 真随机，调用系统函数，
		$display("random_data=%0d",$random);//伪随机
	end
endmodule
~~~