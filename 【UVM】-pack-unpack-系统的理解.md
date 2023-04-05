### 基础概念
#### 1. pack_bytes/unpack_bytes  
* pack_bytes函数用于将所有的字段打包成byte流\
   ![image](https://user-images.githubusercontent.com/55919713/230077669-4e5ed6f8-8f52-4d34-b05b-ed0f75ca10c3.png)

* unpack_bytes函数用于将一个byte流逐一恢复到某个类的实例中\
![image](https://user-images.githubusercontent.com/55919713/230077723-fddcec63-be78-4564-9617-3b44f39820f7.png)

#### 2.pack/unpack    
* pack函数用于将所有的字段打包成bit流 \
![image](https://user-images.githubusercontent.com/55919713/230077770-39a6bb74-4985-4f89-b816-e3965819b829.png)

* unpack函数用于将一个bit流逐一恢复到某个类的实例中\
![image](https://user-images.githubusercontent.com/55919713/230077795-ac885ea2-fe4e-4d70-b0de-99356085c3c7.png)

####  3. pack_ints/unpack_ints
* pack_ints函数用于将所有的字段打包成int（ 4个byte， 或者dword） 流\
![image](https://user-images.githubusercontent.com/55919713/230077847-e8a160c6-6ba4-43bf-afee-b6fe24e879c1.png)

* unpack_ints函数用于将一个int流逐一恢复到某个类的实例中\
![image](https://user-images.githubusercontent.com/55919713/230077890-d85f66bd-5006-4efb-b1e8-e5c532d7407e.png)


### 注意事项