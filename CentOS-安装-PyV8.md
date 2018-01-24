## CentOS 安装 PyV8

### 配置依赖环境

    yum install scons boost-devel boost-python python-devel

### 下载PyV8的二进制安装文件

    curl -R -O https://github.com/emmetio/pyv8-binaries/raw/master/pyv8-linux64.zip

### 解压文件并复制到python第三方包的文件夹

    unzip pyv8-linux64.zip
    mv PyV8.py /usr/lib/python2.7/site-packages
    mv _PyV8.so /usr/lib/python2.7/site-packages

### 进入python交互命令行测试

    import PyV8

    text = PyV8.JSContext()
    text.enter()
    func = ctxt.eval("""
            (function(){ # JS代码
                function hello(){
                    return "hello alas"}
                return hello();})""")
    print func()

    hello alas