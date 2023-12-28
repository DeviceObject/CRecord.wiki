**linux** 下使用 **netfilter** 框架进行网络过滤，需要使用 **nf_register_hook** 函数向内核注册过滤回调，**nf_register_hook** 函数定义如下:  
```c
int nf_register_hook(struct nf_hook_ops *reg)
```
**nf_register_hook** 函数主要是通过填充 **nf_hook_ops** 结构体向内核注册过滤函数，**nf_hook_ops** 结构体定义如下：  
```c
struct nf_hook_ops
{
    struct list_head list;
    /* User fills in from here down. */
    nf_hookfn *hook; //用户注册的回调函数，这里有需要的所有信息
    struct module *owner; //拥有者
    int pf; //协议类型
    int hooknum; //回调函数接收数据包的时机类型
    /* Hooks are ordered in ascending priority. */
    int priority; //优先级
};
```
**hooknum** 是 **nf_inet_hooks** 枚举类型，标识要在什么时机处理网络数据包，以下是 **nf_inet_hooks** 的定义与值的意义：  
```c
enum nf_inet_hooks {
    NF_INET_PRE_ROUTING, //刚刚进入网络层的数据包
    NF_INET_LOCAL_IN, //发往到本机的数据包
    NF_INET_FORWARD, //转发的数据包，NF_INET_POST_ROUTING之前
    NF_INET_LOCAL_OUT, //本机进程发出的数据包
    NF_INET_POST_ROUTING, //将要离开本本机的数据包
    NF_INET_NUMHOOKS
};
```
使用 **nf_unregister_hook** 从内核中卸载过滤函数，**nf_unregister_hook** 的使用也比较简单传入注册时的 **nf_hook_ops** 结构及可，函数定义如下：
```c
void nf_unregister_hook(struct nf_hook_ops *reg)
```
重点看以下回调函数中参数，以及可以拿到的相关信息，回调函数如下：  
```c
typedef usigned int nf_hookfn(unsigned int hooknum,
            struct sk_buff *skb,
            const struct net_device *in,
            const struct net_device *out,
            int (*okfn)(struct sk_buff *));
```
参数1 **hooknum** 对应接收到数据包的时机  
参数2 **sk_buff** 中存在一个协议头的联合体，它里面有各个协议的详细信息，如下： 
```c 
union {
    struct tcphdr   *th;
    struct udphdr   *uh;
    struct icmphdr  *icmph;
    struct igmphdr  *igmph;
    struct iphdr    *ipiph;
    struct ipv6hdr  *ipv6h;
    unsigned char   *raw;
} h;
```
在 **tcphdr** 中存在源，目的端口号，**iphdr** 中存在源与目的地址  
```c
ipiph->protocol //协议类型
ipiph->saddr //数据包的源IP地址
ipiph->daddr //数据包的目的IP地址
th->source //表示该数据包的源端口号
th->dest //表示该数据包的目的端口号
```
下面的代码编写一个内核驱动模块，并向内核中注册一个网络数据包过滤函数  
```c
static struct nf_hook_ops nfho = {
    .hook = net_flt_call_back,
    .pf = PF_INET,
    .hooknum = NF_INET_LOCAL_IN,
    .priority = 0,
    .owner = THIS_MODULE,
};
static int __init net_flt_init(void)
{
    if (nf_register_hook(&nfho))
    {
        printk(KERN_ERR"nf_register_hook() failed\n");
        return -1;
    }
    return 0;
}
static void __exit net_flt_exit(void)
{
    nf_unregister_hook(&nfho);
}
unsigned int net_flt_call_back(unsigned int hooknum, 
    struct sk_buff *skb, 
    const struct net_device *in, 
    const struct net_device *out, 
    int (*okfn)(struct sk_buff *))
{
    struct iphdr *iph = ip_hdr(skb);
    if (likely(iph->protocol == IPPROTO_TCP))
    {
        struct tcphdr *tcph; = tcp_hdr(skb);
        printk("src add %d, dst addr %d\r\n", iphdr->saddr, iphdr->daddr);
        printk("src port %d, dst port %d\r\n", tcph->source, tcph->dest);
        if (iphdr->saddr == 0x12345678)
        {
            return NF_DROP;
        }
    }
    return NF_ACCEPT;
}
module_init(net_flt_init);
module_exit(net_flt_exit);
MODULE_AUTHOR("NetFlt");
MODULE_LICENSE("GPL");
```
关于过滤回调函数的返回值：  

**NF_DROP** //丢弃该数据包,一般可用作过滤手段
**NF_ACCEPT** //接受该数据包  
**NF_QUEUE** //用户队列中排队,将内核的数据包发送给用户态时会用到  
**NF_REPEAT** //重新调用该Hook函数  
**makefile**  
```make
ifneq ($(KERNELRELEASE),)
    obj-m += net_flt_init.o
else
    PWD := $(shell pwd)
    KVER := $(shell uname -r)
    KDIR := /lib/modules/$(KVER)/build
default:    
    $(MAKE) -C $(KDIR)  M=$(PWD) modules
all:
    make -C $(KDIR) M=$(PWD) modules 
clean:
    rm -rf *.o *.mod.c *.ko *.symvers *.order *.makers
 endif
```