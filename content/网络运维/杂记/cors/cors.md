# cors

## 速览

| 概念 | 说明 |
|------|------|
| 同源 | 协议 + 域名 + 端口均相同 |
| 跨域 | 任一不同即跨域；浏览器限制脚本访问 |
| CORS | W3C 标准；服务端配置 `Access-Control-*` 头 |
| JSONP | 利用 script/link 不受同源限制；仅 GET，不推荐 |
| 混合内容 | HTTPS 页加载 HTTP 资源；与跨域不同，浏览器直接阻止 |

| 解决思路 | 推荐度 |
|----------|--------|
| 服务端 CORS / 反代 | 推荐 |
| JSONP | 有限场景 |
| 客户端解除限制 | 不现实 |

## 为什么需要同源策略

- 限制Cookie的访问
- 著名的CSRF(Cross Site Request Forgery)，跨站请求伪造，防止钓鱼网站
- 阻止接口请求
- 阻止针对Dom的查询

## 解决跨域问题

- 同源是指，**域名，协议，端口**均相同，只要有一个不同，就是跨域
  - 浏览器执行javascript脚本时，会检查这个脚本属于哪个页面，如果不是同源页面，就不会被执行
- ajax跨域问题
  - [https://zhuanlan.zhihu.com/p/34065582](https://zhuanlan.zhihu.com/p/34065582 "https://zhuanlan.zhihu.com/p/34065582")
- 浏览器的同源策略
  - [https://blog.csdn.net/ij_fantasy/article/details/80674814](https://blog.csdn.net/ij_fantasy/article/details/80674814 "https://blog.csdn.net/ij_fantasy/article/details/80674814")
- 解决跨域问题的三种思路
  - **客户端浏览器解除跨域限制**（理论上可以但是不现实）
  - **送JSONP请求替代XHR请求**（并不能适用所有的请求方式，不推荐）
  - **修改服务器端**（包括HTTP服务器和应用服务器）（**推荐**）
    - **前端方法就用jsonp**：原理就是html中 的link,href,src属性都是不受跨域影响的，link可以调用远程的css文件，href可以链接到随便url上，图片的src可以随意引用图片
    - **通过修改document.domain来跨子域**
    - **通过 CORS解决跨域**，后台配置解决跨域
    - **通过Nginx反向代理**
      - 借助了浏览器对 Access-Control-Allow-Origin 的支持

### 跨域资源共享(Cross-origin resource sharing)

- 它允许浏览器向跨源(协议 + 域名 + 端口)服务器，发出XMLHttpRequest请求，从而克服了AJAX只能同源使用的限制
  - [http://www.ruanyifeng.com/blog/2016/04/cors.html](http://www.ruanyifeng.com/blog/2016/04/cors.html "http://www.ruanyifeng.com/blog/2016/04/cors.html")
  - CORS是一个W3C标准，全称是"跨域资源共享"（Cross-origin resource sharing）。
- CORS时而好时而坏的分析
  - 网络被挟持，需升级https

### 混合内容和跨域的区别

- 跨域（Cross-Origin Requests）
  - 指协议、域名、端口中任意一个不同导致的浏览器限制（包括 HTTPS 调 HTTP 的情况）。可以通过 CORS（跨域资源共享） 配置解决。
- 混合内容（Mixed Content）
  - 在 HTTPS 页面中加载 HTTP 资源会触发混合内容问题，现代浏览器默认禁止这种行为。即使通过 CORS 配置允许跨域，浏览器仍会阻止加载 HTTP 资源。
  - 当页面加载了通过 HTTP 协议提供的资源（例如图片、JS 文件、CSS 文件或 API 调用）时，浏览器会认为这些资源不安全，从而阻止或警告用户

### X-Frame-Options SAMEORIGIN

- DENY，从其他站点加载时，不仅尝试在框架中加载页面失败，从同一站点加载时尝试这样做将失败
- SAMEORIGIN，只要包含在框架中的站点与为页面提供服务的站点相同，仍然可以在框架中使用该页面
- ALLOW-FROM页面只能显示在指定网址的框架中
