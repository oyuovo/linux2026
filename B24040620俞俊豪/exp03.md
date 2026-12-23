# 第三次实验
## Part1 显示文本文件的内容
![](src/linuxexp3_1.png)
>用标准I/O库的fgetc逐字符读取文件并输出，读到EOF为止；make先生成view.o再链接出view，make clean删除中间文件和可执行文件

## Part2 显示当前目录下的所有文件名
![](src/linuxexp3_2.png)
>用opendir打开"."，再用readdir逐个读出目录项，输出中会带出"."和".."两个特殊目录

## Part3 改变当前进程的工作目录
![](src/linuxexp3_3.png)
>chdir只改变当前进程自己的工作目录，程序退出后shell的pwd仍是原来的目录

## makefile文件内容
![](src/linuxexp3_4.png)
>三个程序的makefile结构相同，只是目标名和源文件名不同；先编出.o再链接成可执行文件，clean同时删掉.o和可执行文件
