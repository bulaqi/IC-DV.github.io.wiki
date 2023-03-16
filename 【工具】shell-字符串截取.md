![image](https://user-images.githubusercontent.com/55919713/225523927-0f6d07c2-c3d7-4892-9aec-b77c4e102a68.png)
~~~
#!/bin/bash

str1="foodforthought.jpg"
echo ${str1##*fo}  #结果： rthought.jpg
echo ${str1#*fo}   #结果： odforthought.jpg

str2="chickensouo.tar.gz"
echo ${str2%%.*}   #结果：chickensouo
echo ${str2%.*}    #结果：chickensouo.tar
~~~