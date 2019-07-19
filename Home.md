MESH SDK 开发说明

该SDK支持手机APP和遥控器控制，可以用在灯，风扇，插座等应用。

工程结构如下：
Mesh
  --startup
    --STARTUP.A51   启动文件
  --main
    --main.c        工程入口函数
  --dev
    --delay.c       延时文件
    --spi.c         SPI操作
    --flash.c       flash操作
    --system.c      系统文件
  --app
    --netstack_app.c 应用层文件   （用户开发文件）
  --lib
    --mesh.LIB      库文件
   
