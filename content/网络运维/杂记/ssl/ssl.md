# ssl

## 速览

| 项 | 内容 |
|----|------|
| HTTPS | HTTP + TLS/SSL 加密层；443 端口 |
| SSL 两层 | Record Protocol（封装/压缩/加密）+ Handshake（认证/协商密钥） |
| 证书作用 | 防窃听 + 防篡改 + 防伪装 |
| 免费 CA | Let's Encrypt（推荐）；阿里云 DV |
| 自动化 | acme.sh（HTTP 或 DNS 验证） |
| nginx | `ssl_certificate` + `ssl_certificate_key`；80→443 重定向 |

## SSL证书

## HTTPS协议

- 在HTTP(超文本传输协议)基础上提出的一种安全的HTTP协议，因此可以称为安全的超文本传输协议。
- HTTP协议直接放置在TCP协议之上，而HTTPS提出在HTTP和TCP中间加上一层加密层。
  - 从发送端看，这一层负责把HTTP的内容加密后送到下层的TCP，
  - 从接收方看，这一层负责将TCP送来的数据解密还原成HTTP的内容。

## SSL，SSL(Secure Sockets Layer 安全套接层)

- 其继任者传输层安全（Transport Layer Security，TLS），由Netscape公司设计，是为网络通信提供安全及数据完整性的一种安全协议
- SSL协议位于TCP/IP协议与各种应用层协议之间，为数据通讯提供安全支持。应用22端口
- 为任何基于TCP的应用层协议提供安全服务
- SSL协议可分为两层：
  - SSL记录协议（SSL Record Protocol）：它建立在可靠的传输协议（如TCP）之上，为高层协议提供数据封装、压缩、加密等基本功能的支持。通用规格为40bit，美国推出128bit高安全标准。这个是作为RC4流加密算法
  - SSL握手协议（SSL Handshake Protocol）：它建立在SSL记录协议之上，用于在实际的数据传输开始前，通讯双方进行身份认证、协商加密算法、交换加密密钥等

### HTTPS与SSL的关系是包含与被包含的关系

- 简单来说，HTTPS=HTTP+SSL。也就是说HTTPS是在HTTP上面加了一层SSL协议，在HTTP站点上部署SSL数字证书就变成了HTTPS。
- HTTP-SSL-TCP-IP协议，HTTPS使用443端口，HTTP使用80端口，HTTPS与SSL使用x.509数字认证

### SSL证书 = 防窃听+防篡改+防伪装

- SSL证书是HTTP明文协议升级HTTPS加密协议的重要渠道，是网络安全传输的加密到通道
- 因为SSL技术已建立到所有主要的浏览器和WEB服务程序中，所以仅需安装服务器证书就可以激活此功能，通过SSL证书可激活SSL协议
- SSL/TLS中，使用对称密码来防止窃听，使用伪随机生成器PRNG来生成密钥，使用单向散列函数构建的消息认证码来识别篡改；
  - 实现数据加密传输，保证网站安全
  - 验证服务器的身份，防止网站被钓鱼网站攻击
  - 消除浏览器提示的不安全警告
  - 提供网站SEO关键词排名

\`

CA：Certificate Authority（证书颁发机构）

Certificate：证书，包括public key。

CA会下发给Server一个证书，该证书是可被信任的，Server发送数据给Client的时候，Client通过校验该证书来检验Server是否合法有效。

Client如何去校验证书呢？在Client端会存储被信任的证书集合，如果该证书属于该集合，则有效，否则无效，抛出异常。

数字签名：数字标识，签章；

\`

### 客户端请求https连接

- 客户端请求https连接，服务端返回证书（公钥）
- 客户端产生随机对称密钥，并使用公钥对对称密钥加密
- 客户端发送加密后的对称密钥给服务端，服务端验证通过
- 客户端通过对称密钥加密的密文通信

### SSL证书注册商

- 免费的：Let's Encrypt （推荐）
  - 免费数字证书，最多保护一个明细子域名，不支持通配符，一个阿云帐户最多签发20张免费证书
  - 保护一个明细域名，例如: [mimvp.com](http://mimvp.com "mimvp.com")，[proxy.mimvp.com](http://proxy.mimvp.com "proxy.mimvp.com")，[blog.mimvp.com](http://blog.mimvp.com "blog.mimvp.com")，各个明细子域名都算一个域名
- 阿里云DV SSL证书
- 赛门铁克是 SSL/TLS 证书的领先提供商，为全球一百多万台网络服务器提供安全防护

#### Let's Encrypt

- Let's Encrypt是一个于2015年三季度推出的数字证书认证机构，旨在以自动化流程消除手动创建和安装证书的复杂流程，并推广使万维网服务器的加密连接无所不在，为安全网站提供免费的SSL/TLS证书
- 用以实现新的数字证书认证机构的协议被称为自动证书管理环境（ACME），自动化，简单免费

#### acme.sh安装配置ssl，acme.sh实现来acme协议，可以从Let's Encrypt生成免费的证书

- [https://www.cnblogs.com/xiaoyige/p/12667640.html](https://www.cnblogs.com/xiaoyige/p/12667640.html "https://www.cnblogs.com/xiaoyige/p/12667640.html")
- [https://www.cnblogs.com/clsn/p/10040334.html](https://www.cnblogs.com/clsn/p/10040334.html "https://www.cnblogs.com/clsn/p/10040334.html")
- 特点：用shell编写的acme协议客户端，只需一个脚本即可自动颁发，续订和安装证书，无需root/sudoer访问权限，支持docker内使用，支持ipv6
- acme.sh实现了acme协议支持的所有验证协议，一般两种方法验证：http和dns验证
  - http验证：需要搭建一个http服务，并在网站根目录下放置一个文件来验证域名所有权，然后就可以生成证书了
  - dns验证：无需服务器，无需公网ip，只需要dns解析记录即可完成验证，无法自动更新证书，只能依赖automatic dns api
    - 可使用域名解析商提供的api自动添加txt记录完成验证
- 得到证书后如何使用，默认生成证书都在\~/.acme.sh/下，使用--installcert命令指定copy的位置
  - nginx的配置ssl\_certificate使用fullchain.cer证书文件，私钥文件是clsn.io.key
  - 重启nginx，/etc/init.d/nginx force-reload
- 证书如何更新
  - [手动更新acme.sh](http://xn--acme-u39f814f3nfbwc.sh "手动更新acme.sh") --upgrade
  - [自动更新acme.sh](http://xn--acme-u39f312h13bt45g.sh "自动更新acme.sh") --upgrade --auto-upgrade，[关闭acme.sh](http://xn--acme-pu8f0047a.sh "关闭acme.sh") --upgrade --auto-upgrade 0

### nginx安装SSL配置HTTPS全过程 [https://segmentfault.com/a/1190000022673232](https://segmentfault.com/a/1190000022673232 "https://segmentfault.com/a/1190000022673232")

- 安装nginx的SSL模块
- SSL证书部署至nginx的cert目录，可以使用阿里云的免费证书1年
- nginx的conf配置
- 将 http 重定向 https。
- 重启nginx生效

\`

server {

\-- 服务器端口使用443，开启ssl, 这里ssl就是上面安装的ssl模块

listen 443 ssl;

\-- 域名，多个以空格分开

server\_name [hack520.com](http://hack520.com "hack520.com") [www.hack520.com](http://www.hack520.com "www.hack520.com");

\-- ssl证书地址

ssl\_certificate /usr/local/nginx/cert/ssl.pem; # pem文件的路径 | /www/server/panel/vhost/cert/clsn.io/fullchain.cer;

ssl\_certificate\_key /usr/local/nginx/cert/ssl.key; # key文件的路径 | /www/server/panel/vhost/cert/clsn.io/clsn.key;

\-- ssl验证相关配置

ssl\_session\_timeout 5m; #缓存有效期

ssl\_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4; #加密算法

ssl\_protocols TLSv1 TLSv1.1 TLSv1.2; #安全链接可选的加密协议

ssl\_prefer\_server\_ciphers on; #使用服务器端的首选算法

location / {

root html;

index index.html index.htm;

}

}

\-- 将 http 重定向 https。

server {

listen 80;

server\_name [hack520.com](http://hack520.com "hack520.com") [www.hack520.com](http://www.hack520.com "www.hack520.com");

return 301 https\://$server_name$request\_uri;

}

\`

## 网络安全

- 应用层安全：需针对特定应用实现面向应用的安全协议，不实用，通用性太低
- 传输层安全：ssl，ssh
- 网络层安全：ipsec安全协议，选路
