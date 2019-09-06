MESH SDK 开发说明

该SDK支持手机APP和遥控器控制，可以用在灯，风扇，插座等应用。 <br />
工程结构如下：<br />
Mesh <br />
&emsp; --startup <br />
&emsp;&emsp; --STARTUP.A51   启动文件 <br />
&emsp; --main <br />
&emsp;&emsp; --main.c        工程入口函数 <br />
&emsp; --dev <br />
&emsp;&emsp; --delay.c       延时文件 <br />
&emsp;&emsp; --spi.c         SPI操作 <br />
&emsp;&emsp; --flash.c       flash操作 <br />
&emsp;&emsp; --system.c      系统文件 <br />
&emsp;&emsp; --uart.c        串口文件 <br />
&emsp; --app <br />
&emsp;&emsp; --netstack_app_light.c 应用层文件   （灯） <br />
&emsp;&emsp; --netstack_app_plug.c 应用层文件   （插座） <br />
&emsp;&emsp; --netstack_app_fan.c 应用层文件   （风扇） <br />
&emsp;&emsp; --netstack_app_light_infrared.c 应用层文件   （灯带红外） <br />
&emsp;&emsp; --netstack_app_templet.c 应用层文件   （模板） <br />
&emsp; --lib <br />
&emsp;&emsp; --mesh.LIB      库文件 <br />
   
应用层的实现可参考 [[app_templet]]

应用层的配置可参考 [[project_config]]
