# 应用层模板
用户开发新的应用时在app文件加下添加响应的.c文件
该.c文件要实现3个必要的接口:
* u8 app_init(void);
* u8 app_input(NET_PDU *net_pdu);
* void app_process(void);

app_init函数是应用层的初始化函数

app_input函数由库调用用来处理应用层的指令

app_process函数是一个应用层进程，程序会循环执行该函数

还有一个可选接口：
u8 app_output(NET_PDU *net_pdu);
用来输出无线信号,目前没有用到

在工程目录app文件加下有一个模板netstack_app_templet.c
可以参考该文件实现具体应用

