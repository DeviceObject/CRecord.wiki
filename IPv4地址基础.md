### IPv4地址组成
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IPv4地址在内存中使用32位（4字节）表示，通常IPv4地址由4个8位字段组成，用点号分隔每个十进制格式的字段，IPv4地址分为两部分**网络地址**与**主机地址**，使用**子网掩码**获取**网络**与**主机**地址  
```c
//以点分隔的十进制格式地址
192.168.1.140
//转换成十六进制后的地址
0xC0 0xA8, 0x01, 0x8C
//转换成二进制后的地址
11000000 10101000 00000001 10001100
```  
### 网络地址  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;将IPv4地址与子网掩码全称转换成二进制形式，然后两者按位与的结果就是**网络地址**  
```c
IPv4地址十进制：192.168.1.140
IPv4地址二进制：11000000 10101000 00000001 10001100
子网掩码十进制：255.255.255.0
子网掩码二进制：11111111 11111111 11111111 00000000
网络地址 = IP地址 & 子网掩码
网络地址二进制：11000000 10101000 00000001 00000000
网络地址十进制：192.168.1.0
```
### 主机地址  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;将IPv4地址与子网掩码全称转换成二进制形式，然后两者按位与子网掩码取反的结果就是**主机地址**  
```c
IPv4地址十进制：192.168.1.140
IPv4地址二进制：11000000 10101000 00000001 10001100
子网掩码十进制：255.255.255.0
子网掩码二进制：11111111 11111111 11111111 00000000
取反后的子网掩码十进制：0.0.0.255
取反后的子网掩码二进制：00000000 00000000 00000000 11111111
主机地址 = IP地址 & (取反后的子网掩码)
主机地址二进制：00000000 00000000 00000000 10001100
主机地址十进制：0.0.0.140
```
### 主机字节序  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;多字节整数在不同硬件结构上字节序是不同的。字节序是指存储大于1字节以上的整数，其每个字节在机器内存中的存储顺序。这就是主机字节序，主机字节序一般有两种：  
**大尾数法（big endian）**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;内存地址从小到大，先存储多字节整数的最高有效位，称之为大尾数法。如存储整数`0x12345678`在内存中的顺序是`0x12 0x34 0x56 0x78`  
**小尾数法（little endian）**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;内存地址从小到大，先存储多字节整数的最低有效位，称之为小尾数法。如存储整数`0x12345678`在内存中的顺序是`0x78 0x56 0x34 0x12`  

### 网络字节序 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在信息传输时因不同硬件结构上的字节序的差异，TCP/IP协议规定，所有在网络上传输的多字节整数都以大尾数法编码，所以大尾数法（big endian）就是网络字节序
### 字节序转换  
```c
//Windows Platform
#include <winsock.h>
#pragma comment(lib, "Ws2_32.lib")

//host to net long
u_long htonl(u_long hostlong);
//host to net short
u_short htons(u_short hostshort);

//net to host long
u_long ntohl(u_long netlong);
//net to host short
u_short ntohs(u_short netshort);

//Linux Platform
#include <arpa/inet.h>

//host to net long
uint32_t htonl(uint32_t hostlong);
//host to net short
uint16_t htons(uint16_t hostshort);

//net to host long
uint32_t ntohl(uint32_t netlong);
//net to host short
uint16_t ntohs(uint16_t netshort);
```
### 获取字节序  
```c
typedef enum _ENDIAN_TYPE
{
	UnknowEndian,
	BigEndian,
	LittleEndian
} ENDIAN_TYPE, *PENDIAN_TYPE;

typedef union _BYTE_ENDIAN 
{
	int nInteger4;
	char Character1[4];
} BYTE_ENDIAN, *PBYTE_ENDIAN;

int GetHostEndian()
{
	int nHostEndian;
	BYTE_ENDIAN ByteEndian;
	
	nHostEndian = UnknowEndian;
	ByteEndian.nInteger4 = 0x12345678;
	
	if (ByteEndian.Character1[0] == 0x12)
	{
		//printf("Big Endian\n");
		nHostEndian = BigEndian;
	}
	else if (ByteEndian.Character1[0] == 0x78)
	{
		//printf("Little Endian\n");
		nHostEndian = LittleEndian;
	}
	else
	{
		//printf("Unknow Endian\n");
	}
	return nHostEndian;
}
```