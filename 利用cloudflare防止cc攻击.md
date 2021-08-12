经过大量研究和自己被cc攻击的经验，这帮人手里大部分ip都是国外的，而你的网站针对的是国内人群，所以只需要屏蔽国外ip就可以达到很好的拦截cc攻击效果。



1，首先你得有http://cloudflare.com的账户，添加域名，按提示把域名dns服务器修改。
![](https://pic2.zhimg.com/80/v2-9524d20c34df8cc298e4ebc44e2ab221_720w.jpg)

2，点击顶部菜单 【防火墙】，选择进入 创建防火墙规则

![](https://pic1.zhimg.com/80/v2-76a1ae1e462daa11703bf2e5cb08c8d8_720w.jpg)
![](https://pic2.zhimg.com/80/v2-9f82fea3c632f96ac2377a0d41c5b88d_720w.jpg)

3，填写相关内容，名称随意 按照国家来筛选拦截即可。

这里演示除了 中国大陆，香港，台湾意外 全部 进入JS质询（或阻止）。表达式是
(ip.geoip.country ne "CN" and ip.geoip.country ne "HK" and ip.geoip.country ne "TW")

![](https://pic4.zhimg.com/80/v2-96530cd83a9cf847d7deb006077ad507_720w.jpg)

发布于 5 分钟前