### 关键模块说明  
#### 0patchInstallerHelper  
1，创建注册表配置项HKEY_LOCAL_MACHINE\SOFTWARE\0patch，并将客户端配置信息写入注册表  
2，安装客户端服务  
3，安装并加载驱动程序  

#### 0patchConsole  
客户端界面展示模块

#### 0patchScanner  
1，HKLM\\Software\\0patch\\Statistics\\PatchableModules  

#### 0patchLoader  
0patchLoader与0patchLoaderX64注入到进程的Dll模块  

#### 0patchService  
32位与64位客户端常驻服务进程，处理各种事件，数据拉取等  

#### 0patchDriver
0patchDriver32与0patchDriver64驱动模块注册进程创建回调，并解析驱动自身注册表路径 “HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\0patchDriver” 下键名为 DLL 001 和 DLL 002 中存储的 Dll 注入信息，并将提供的 Dll 文件按照配置注入到系统所有进程中。

#### 0patch数据存储位置  
##### 应用程序配置信息  
存储在 "HKLM\\Software\\0Patch" 健，以下为健：  

0patchHost：[dist.0patch.com](http://dist.0patch.com/) 云中心主机  

AgentKey: RExU7ahW8CMDPVchBm8ubt3q8rzpCUuu 主机唯一标识  

AutoScan: 1 自动扫描标志  

Enabled: 1 修补是否开启  

ExcludeModules： 排除模块数  

InstallPath：C:\Program Files (x86)\0patch\ 安装路径  

LegacySslSettings：0 是否使用SSL  

LicensePubkey：授权解密公钥  

AIAHHGhF26pz1thhEzBG6dpdskXBK6KafLITky2JbXxtKJXyfXxCGn0n7pgNyQAZ8s0jEj3cR8Mpf8Fs9Zar0y7Fp3LMuTCHUD8Q29EmjtoXtIaUDSdfvgMyyugX8C6E5dgJIjVOpOENipi6pG9YPKN+eTNA75v8FxnM9w9AMm/N/wCBAI4Zx4QWrWNTIv+opSKZLwYqhJRCPyL9O4QbRYc3wpfb6QTjL8HwnRoPft/M95imSS2o8O07M09Ae1NW5CGvMI7NlBLPchdKsLa8SSz+cF3BBl20fZZe6RfxRtdg3z8ybzzx+DrToNJJ9B5YP2jp4c1RogYJD7ZwfNR+D3s5SK33ABUAsbifn5k5XE48y38ADHoCRaPO/qkAgQBiylnGmTpNYUh8jTnvcln8NTrP3YE4hYYe3j9VXOA/jesXmxhNk3YCcMYAiNVqADnnZujwNUzsfc86P0XKTeCrN0WYPIzSnwwGRPZowZkAY75PUKaFNWxfplo8Ba3T7hOlfJlL8HRqQd4PatZleQGXYyveiJcpmsZq0GC3GvIiIg==  



PatchPubkey：修补解密公钥  

AIAccu/VbUNzY8ujSvLJd/+OMyWSuOTP17RLGK9rziMA3EvuQuUcanCTsshiutdCTCS4A3QpQ7V2gryVF1zH9uAki5nMdtz7fc8AT++5NTT4F1UI7JgpwMW9lXN3uEo4y82BMsbs6nB0ANl3sxF2LVYcVwF9hvDskTI6xVG353VK8ACBAMH4iA9TyhYvLlDGP7zYcnf5rcMUJJZ8B87Sv/iRcCTbscDZYuLeCf3BWR2OYBieIWHAWZ/r8PSogAaneuQupHpkBEsVdgLR1yN9eaxD3Qc0CBIjf5C4sLjNzvJuyj5UNLhdpCvQ6nsUXku4KRzWGhHq22WGlDLt5cDR7g5dXwGjABUAzIA2SF5+VoFQTmLq6EuEG1Dv2ucAgQCKZlcoKwnv/SoUvvuaHyzHObA9wsxtERjklyB/mXq0lBkxYNpp3pbut9GIDyD6mQO7VvvzR6hm9dDwReWztT3WiHXhM7NZr/VGVDjwDp8zl1sIEM9bBZTV7CFVlsTNbPb4YRzYuTujL5kgicw0YOEIBulX2QDejM/t/527VD8TZg==  



Username：[test@gmail.com](mailto:deviceobject@gmail.com) 连接云中心的账户名  

以下为子健：

CallbackKeys：存放一些事件

Events： 一般用来存放修补后，被调用后的漏洞事件

ExcludedApplications：存放排除的应用程序

HashCache：系统中运行或加载过的可执行文件或动态链接库

Licenses：存放授权信息，

Patches：存放存在漏洞的模块名称，在模块名称子健下会有存在漏洞的模块哈希值子健，在该子健下存放着具体的修补信息，如下图：



Statistics: 与界面显示相关的一些数据

Vulnerabilities: 存放漏洞相关的一些描述信息，会有CVE-ID 与漏洞描述



#### 注入的动态链接库信息  
存储在注册表路径 "HKLM\\SYSTEM\\CurrentControlSet\\Services\\0patchDriver" 的 DLL 001 和 DLL 002健值中，DLL 001 存放 x86 进程的注入模块信息和排除注入的进程名称，DLL 002 存放 x64 进程的注入模块信息和排除注入的进程名称  

### 注入dll模块执行流程  
#### 1，检测注册表健  
以打开方式检测：  

"HKLM\\Software\\0Patch",  

"HKLM\\Software\\0Patch\\Statistics\\PatchableModules",  

"HKLM\\Software\\0PatchSoftware\\0Patch\\UnprotectedSettings"  

键或子健是否存在，不存在(打开失败)，则退出。  

#### 2，检测模块是否为排除模块   
获取模块路径与模块名称，查询以下健：   

"HKLM\\Software\\0Patch\\Statistics\\PatchableModules\\DebugExcludeModules"，  

枚举查询到的数据中是否存在此模块，如果存在直接退出  

#### 3，获取解密公钥  
分别从以下健：  

"HKLM\\Software\\0Patch\\PatchPubKey"，  

"HKLM\\Software\\0Patch\\LicensePubKey"  

获取补丁与授权信息解密公钥，并存储在全局结构中  

#### 4，获取授权信息  
枚举并获取 License 信息  

#### 5，检测开启标记   
查询以下注册表健：  

"HKLM\\Software\\0Patch\\Enabled"，  

"HKLM\\Software\\0Patch\\ExcludedApplications"  

Enabled键值为是否开启标记，ExcludedApplications 子健内容为要排除应用的哈希值，如果存在当前进程主模块的hash键，则设置排除标记，不进行修补  

#### 6，获取已加载模块   
使用Ntdll.dll动态链接库中函数LdrLockLoaderLock 对模块加载进行锁定之后，从 TEB->PEB->LDR->InMemoryOrderModuleList 枚举进程中已加载的模块，完成后使用 Ntdll.dll动态链接库中函数LdrUnlockLoaderLock 解除模块加载锁定  

#### 7，获取修补模块信息  
打开 "HKLM\\Software\\0Patch\\Patches" 注册表健，循环遍历全局模块补丁结构体，并使用模块名打开该键下的子健，如果打开成功，则存在可修补模块，使用模块哈希值打开子健，枚举子健下的 ”PatchId”，打开并查询子健 Status 键值，获取当前修补状态，获取子健 PatchBlob 的内容，解析并填充相关修补小补丁结构体  

#### 8，修补补丁授权检测
对修补补丁包结构体进行授权验证，返回 ”准许修补” 或需要 “购买授权” 标志

#### 9，对漏洞地址进行修补
对漏洞地址进行内联挂钩，在挂钩代理函数中会统计修补地址后被调用情况，打开 "HKLM\\Software\\0Patch\\Vulnerabilities\\PatchOffset" 健，查询子健 CVE-ID 与 Description 内容，输出相关日志："Exploit blocked in application %s by patch %d (CVE-ID: %s)"

打开 "HKLM\\Software\\0Patch\\Events" 健，构造以下格式的事件 ：

"{\"time\":%d,\"type\":1,\"p1\":\"%d\",\"p2\":\"%s\"}" ，

追加至 Events 子健中，打开 "HKLM\\SOFTWARE\\0Patch\\CallbackKeys\\NewEvents" 健，对子健 Counter 值进行自加 1，并发送相关信息至 "\\\\.\\pipe\\0patchPopupPipe" 管道

#### 10，进入下一个修补
分别枚举模块补丁信息，枚举补丁信息，枚举小补丁信息，进行修补，这是一个三层嵌套的结构体。

### PatchBlob 健值数据格式
#### PatchBlob的原始数据
"2.375.5172.taskcomp.dll.3b94519c09e9634ecf7c8382bc7d95298fb4a630.2.1.93509.48c78424380100000000000031c9e8d1ffffff.48.20.rpcrt4.dll!RpcImpersonateClient.2.2.137979.b800000000.e8.5.."  

以上是对 taskcomp.dll 模块进行修补的格式数据，其中包含两条修补信息，解析完成以后的格式化如下:  

#### 第一条修补信息
PatchFormatVersion == 2  
PatchId == 375  
VulnerabilityId == 5172  
ModuleName == "taskcomp.dll"  
ModuleHash == "3b94519c09e9634ecf7c8382bc7d95298fb4a630"  
PatchletFormatVersion == 2  
PatchletId == 1  
PatchOffset == 93509  
NewPatchletBuffer == "48c78424380100000000000031c9e8d1ffffff"  
UnPatchBuffer == "48"  
PatchletImportsLength == "20"  
PatchletImports == "rpcrt4.dll!RpcImpersonateClient"  
![PatchBlob](https://github.com/DeviceObject/CRecord/blob/develop/0patch/PatchBlob1.png)  
#### 第二条修补信息
PatchletFormatVersion == 2  
PatchletId == 2  
PatchOffset == 137979  
NewPatchletBuffer == "b800000000"  
UnPatchBuffer == "e8"  
PatchletImportsLength == "5"  
![PatchBlob2](https://github.com/DeviceObject/CRecord/blob/develop/0patch/PatchBlob2.png)  
#### 在内存中的展现形式  
//MODULE_PATCH_INFO  
+0x00 ModuleFullPatch[260(0x104)]  
+0x208 ModuleHashValue[52(0x2C)]  
+0x260 ModuleBaseAddress  
+0x268 SizeOfImage  
+0x270 PPATCH_INFO pPatchInfo;  
+0x278 Next   

//PATCH_INFO  
+0x00 nPatchId  
+0x04 License //1 == patch, 2 == ?, 3 == purchase  
+0x08 nVulnerabilityId  

//PATCHLET_INFO  
+0x10 pPatchlet(0xC8)  
> +0x00 PatchletId  
> +0x08 PatchOffset  
> +0x10 nUnPatchCodeLength  
> +0x14 UnPatchCode[100(0x64)]  
> +0x78 Unknow  
> +0x80 nPatchletImportsLength  
> +0x84 nNewPatchletBufferLength  
> +0x88 pNewPatchletBuffer->(这里会申请一个更大的内存做Hook中转)  
> +0x90 pJmpProxyCode(新的要执行的机器码)  
> +0x98 init == 0  
> +0xA0 PatchAddress->()  
> +0xA8 Type  
> +0xAC ulProxyInstructionLength  
> +0xB0 bPatched //1 == patch, 0 == no patch  
> +0xB8 pPatchletImports ("rpcrt4.dll!RpcImpersonateClient")  
> +0xC0 NextPatchlet  
+0x18 Next;  

//以下是内存中 MODULE_PATCH_INFO 的数据  
![MODULE_PATCH_INFO](https://github.com/DeviceObject/CRecord/blob/develop/0patch/MODULE_PATCH_INFO.png)  
//以下是内存中 PATCH_INFO 的数据  
![PATCH_INFO](https://github.com/DeviceObject/CRecord/blob/develop/0patch/PATCH_INFO.png)  
//以下是内存中 PATCHLET_INFO 的数据  
![PATCHLET_INFO](https://github.com/DeviceObject/CRecord/blob/develop/0patch/PATCHLET_INFO.png)  
//以下是内存中 PATCHLET_INFO 的数据  
![PATCHLET_INFO](https://github.com/DeviceObject/CRecord/blob/develop/0patch/PATCHLET_INFO2.png)  
```c
//转换成C代码后的数据结构
typedef struct _MODULE_PATCH_INFO
{
    WCHAR FullPatch[260];
    WCHAR Hash[52];
    PVOID pBaseAddress;
    ULONG64 ulSizeOfImage;
    PPATCH_INFO pPatchInfo;
    struct _MODULE_PATCH_INFO* pNext;
} MODULE_PATCH_INFO, *PMODULE_PATCH_INFO;
 
typedef struct _PATCH_INFO
{
    int nPatchId;
    int nType; //1 == patch, 2 == ?, 3 == purchase
    int nVulnerabilityId;
    PPATCHLET_INFO pPatchletInfo;
    struct _PATCH_INFO* pNext;
} PATCH_INFO, *PPATCH_INFO;
 
 
typedef struct _PATCHLET_INFO
{
    ULONG64 PatchletId;
    ULONG64 PatchOffset;
    int nUnPatchCodeLength;
    BYTE UnPatchCode[100];
    BYTE PatchedCode[8] //存放修补以后的机器码
    int nPatchletImportsLength;
    int nNewPatchletBufferLength;
    PUCHAR pNewPatchletBuffer;
    PUCHAR pJmpProxyCode;
    ULONG64 Init;
    PUCHAR pPatchAddr;
    int JmpNums; //存放 pNewPatchletBuffer 里有几个跳转，一个跳转占用 14 个字节
    int nProxyInstructionLength;
    ULONG64 Patched;
    PUCHAR pPatchletImports;
    struct _PATCHLET_INFO* pNext;
} PATCHLET_INFO, *PPATCHLET_INFO;
```
#### 第一条修补分析  
原始代码  
![origal_code](https://github.com/DeviceObject/CRecord/blob/develop/0patch/origal_code.png)  
挂钩以后  
![hooked_code](https://github.com/DeviceObject/CRecord/blob/develop/0patch/hooked_code.png)  
跳转代码  
![InlineHook2](https://github.com/DeviceObject/CRecord/blob/develop/0patch/InlineHook2.png)  
![InlineHook3](https://github.com/DeviceObject/CRecord/blob/develop/0patch/InlineHook3.png) 
#### 第二条修补分析  
原始代码  
![pre_hook](https://github.com/DeviceObject/CRecord/blob/develop/0patch/pre_hook.png)  
挂钩以后  
![post_hook](https://github.com/DeviceObject/CRecord/blob/develop/0patch/post_hook.png)  
跳转代码  
![jmp_code](https://github.com/DeviceObject/CRecord/blob/develop/0patch/jmp_code.png)  
#### 内联挂钩实现  
  0patch使用了自修改的MHOOK 库对修补地址进行内联挂钩，  

待续