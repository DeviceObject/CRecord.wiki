### IPv4地址组成
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IPv4使用32位（4字节）和点分十进制来表示，IPv4地址分为两部分**网络地址**与**主机地址**
### 网络地址  
### 主机地址  
### 主机字节序  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;多字节整数在不同硬件结构上字节序是不同的。字节序是指存储大于1字节以上的整数，其每个字节在机器内存中的存储顺序。这就是主机字节序，主机字节序一般有两种：  
大尾数法（big endian）  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;内存地址从小到大，先存储多字节整数的最高有效位，称之为大尾数法。如存储整数`0x12345678`在内存中的顺序是`0x12 0x34 0x56 0x78`  
小尾数法（little endian）  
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
### 检查字节序  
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