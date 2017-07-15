至今回想起刚学apache的那段时间，仍觉可怕，怎么会处处碰壁，要不是有贺红杰师傅指导，哇...

# 一 apache简介
## 1 总览
apache模块式开发方法，一个模块通常提供一个服务的新特性或者新功能，一个模块可能实现了Web服务器的核心功能，也可能实现了一个通用的服务，还可能实现了一个较小但是较为重要的功能，甚至只是一个单一目的的应用。

Apache的HTTP服务器由一个相对较小的内核及一些模块组成，如下图所示。模块可以**静态编译**到服务器中，但是通常都把模块放在/Modules/目录或者/libexec/目录下面，服务器运行时这些模块被**动态加载**。

![图1](/uploads/8301b0ada01ed0a30abcd98f2ec184fd/Apache_HTTP_Server1.PNG)

我的学习也只是依据实现一个简单的模块来熟悉apache。

## 2 运行的两个阶段
Apache的运行分为启动阶段和运行阶段。
- 启动阶段时，Apache以特权用户root启动，进行解析配置文件、加载模块和初始化一些系统资源（例如日志文件、共享内存段、数据库连接）等操作。
- 运行阶段时，Apache放弃特权用户级别，使用非特权用户来接收和处理网络中用户的服务请求。

## 3 配置文件
刚才提到apache在启动阶段解析配置文件，Apache的主配置文件通常为httpd.conf，该文件由指令、容器和注释组成。配置文件制定了要加载的模块和一些特殊设置等

### 指令
指令是在内核或者一些模块中实现的，主要用于在配置文件中达到特定目的。

可以自己实现一条配置指令，例如实现一个MyAllowAddress，使其能配置允许访问的IP地址
### APR池
APR的主要目的是为应用提供一个可移植的、平台无关的层，它使用底层的、交叉平台的库来提供文件系统访问、网络编程、进程和线程管理以及共享内存等功能。

APR池是基础的构建块，是APR和Apache的核心，它们作为所有资源管理的基础，保证分配的内存在最恰当的时候被释放掉

池最基本的应用就是内存管理，采用如下的方式：
```
mytype* myvar = apr_palloc(pool, sizeof(mytype)) ;
```
不管在此期间发生了什么，池将自动地负责释放这个资源。第二个好处就是池的分配在很多平台上都比molloc快得多。
内存池：
```
apr_initialize()：per-process initialization

apr_pool_create(&mp, NULL)：create a memory pool

apr_pool_destroy(mp)：destroy the memory pool
```
字符串操作：
- 常用字符串函数（字符串比较、匹配、拷贝、连接）

- 输入输出

- 字符串解析:sprintf和printf家族函数，包括变参的格式化（vformatter）

- 与其他类型的转换

[apr_strings.h接口](http://www.jianshu.com/p/fac4067f4aeb)

# 二 apache模块开发
apache内容生成器是核心组件之一，可以通过扩展实现当前系统允许web服务器允许的功能


## 1 简单模块的开发
**模块数据结构**的声明：
```
module AP_MODULE_DECLARE_DATA some_module = {
    STANDARD20_MODULE_STUFF,
    some_dir_cfg,
    some_dir_merge, 
    some_svr_cfg,
    some_svr_merge,
    some_cmds,
    helloworld_register_hooks
};
```
声明完模块结构之后，需要挂钩的调用方法，编写**挂钩注册函数**:
```
static void helloworld_register_hooks(apr_pool_t *p)
{
    ap_hook_handler(helloworld_handler, NULL, NULL, APR_HOOK_MIDDLE);
}
```
实现处理函数：
```
static int helloworld_handler(request_rec *r)
{
    ...
}
在make之后的源文件里有这样一段教程，教你如何将编译DSO文件并将其加入apache的模块库里，然后再配置文件httpd.conf里编辑相应的模块容器，重启apache之后就可以动态加载模块了。
To play with this sample module first compile it into a DSO file and install it into Apache's modules directory by running:
$ apxs -c -i mod_helloworld.c

Then activate it in Apache's apache2.conf file for instance for the URL /helloworld in as follows:
```
    #   apache2.conf
    LoadModule helloworld_module modules/mod_helloworld.so
    <Location /helloworld>
    SetHandler helloworld
    </Location>
```
Then after restarting Apache via

    $ apachectl restart
```
## 2 模块结构
每个apache模块都有一个如下模块数据结构
```
module AP_MODULE_DECLARE_DATA some_module = {
    STANDARD20_MODULE_STUFF,
    some_dir_cfg, /* create per-directory config struct 创建目录配置结构*/
    some_dir_merge, /* merge per-directory config struct 合并目录配置结构*/
    some_svr_cfg, /* create per-host config struct 创建主机配置结构*/
    some_svr_merge, /* merge per-host config struct 合并主机配置结构*/
    some_cmds, /* configuration directives for this module 为模块配置指令*/
    some_hooks /* register module's hooks/etc. with the core 注册模块的钩子程序*/
```
- STANDARD20_MODULE_STUFF宏扩展以提供版本信息，确保编译后的模块只有在完全二进制兼容时加载到服务器构建中，以及文件名和保留字段。
- some_cmds是一个以NULL终止的数组，包含了模块所实现的命令
- some_hooks包含了想要实现的挂钩
## 3 挂钩
```
AP_DECLARE(void) ap_hook_post_config(ap_HOOK_post_config* pf;
                                     const char * const *aszPre,
                                     const char * const *aszSucc,
                                     int nOrder);
```
函数的第二个参数aszPre，定义了必须在调用该挂钩之前加载的模块；aszSucc定义了必须在调用该挂钩之后加载的模块。

函数的第四个参数nOrder则是该挂钩的综合排序参数，整数类型。该整数代表了这个函数与所有的其余同一阶段的其他函数相比较时候的综合位置。如果这个数值越低，则这个挂钩函数将在列表中排列越靠前，因此也越早被调用。如果两个模块为它们的模块设定相同的nOrder，而且模块之间没有依赖关系，则它们的调用顺序则不确定。针对这个参数，Apache提供了5个通用的宏：APR_HOOK_REALLY_FIRST、APR_HOOK_FIRST、APR_HOOK_MIDDLE、APR_HOOK_LAST、APR_HOOK_REALLY_LAST，其定义如下：
```
#define APR_HOOK_REALLY_FIRST    (-10)
#define APR_HOOK_FIRST            0
#define APR_HOOK_MIDDLE           10
#define APR_HOOK_LAST             20
#define APR_HOOK_REALLY_LAST      30
```
从上面可以看出，nOrder的值得范围介于-10到30之间。如果函数是在列表中是必须第一个得到的，则必须将其设置为APR_HOOK_FIRST或者APR_HOOK_REALLY_FIRST；如果是必须最后一个调用的，则将其设置为APR_HOOK_LAST或者APR_HOOK_REALLY_LAST。如果其调用次序无关紧要，则可以设置为APR_HOOK_MIDDLE。

## 4 Location
编译好的DSO文件就在配置文件httpd.conf里Location容器里加载，使用了SetHandler指令。
# 三 Apache配置指令
之前提到的模块结构体中的my_cmds字段是一个以NULL终止的数组，它包含了模块所实现的命令，这些命令通过在http_config.h文件中定义的宏进行定义：
```
static const command_rec my_cmds[] = {
    AP_INIT_TAKE1("MyFirstDirective", my_first_cmd_func, my_ptr, OR_ALL, "This is my first Directive").
    ...
    {NULL}
};
```
AP_INIT_TAKE1就是这些宏中的一个，这些宏具有相同的原型。具有下列参数：
1. 指令名称
2. 实现指令的函数
3. 数据指针（同常为NULL）
4. 指令所允许的上下文
5. 该指令的简要帮助信息

将指令和函数关联之后，编写相应的该指令的处理函数