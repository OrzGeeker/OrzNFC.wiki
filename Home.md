Welcome to the OrzNFC wiki!

# MacOS 平台

1. homebrew安装`brew install pcsc-lite libusb`
2. 配置bash环境变量: `brew info pcsc-lite`, 按提示在shell中把环境变量执行一次
3. 安装ACR122U-A9硬件驱动程序：`./configure && make && make install`
4.