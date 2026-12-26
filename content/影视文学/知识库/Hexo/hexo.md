# hexo

静态博客框架

## 速览

| 项 | 说明 |
|---|---|
| 个人博客 | [zhhOceanfly.github.io](https://github.com/zhhOceanfly/zhhOceanfly.github.io) |
| 安装 | cnpm + hexo-cli，全局安装 |
| 主题 | Next、Ayer 等，见下方链接 |
| 部署 | `hexo clean && hexo g && hexo s`，`hexo deploy` |

---

## oceanfly blog

- GitHub 地址：[https://github.com/zhhOceanfly/zhhOceanfly.github.io](https://github.com/zhhOceanfly/zhhOceanfly.github.io)

### 教程

- 完美教程：[https://bestzuo.cn/posts/blog-establish.html](https://bestzuo.cn/posts/blog-establish.html)
  - 美化：[https://bestzuo.cn/posts/1689445187.html](https://bestzuo.cn/posts/1689445187.html)
- NEXO+GITHUB 搭建个人博客：[http://www.freesion.com/article/653210412/](http://www.freesion.com/article/653210412/)

### 本地安装 hexo

1. 安装 cnpm 与 hexo-cli。
2. 配置 SSH 密钥（`ssh -T git@github.com`，邮箱地址不用改）。
3. `hexo init` 初始化项目。
4. 本地预览与部署。

```bash
npm install -g cnpm --registry=https://registry.npm.taobao.org
cnpm install -g hexo
ssh -T git@github.com # 注意邮箱地址不用改
hexo init
# Hero init ：https://github.com/hexojs/hexo-starter.git
hexo clean && hexo g && hexo s
hexo deploy
```

### Hexo 博客 + Next 主题深度优化与定制

- [https://github.com/iissnan/hexo-theme-next](https://github.com/iissnan/hexo-theme-next)
- [https://github.com/zhhOceanfly/glory](https://github.com/zhhOceanfly/glory)

### Hexo 主题

- [https://hexo.io/themes/](https://hexo.io/themes/)
- [https://github.com/Shen-Yu/hexo-theme-ayer](https://github.com/Shen-Yu/hexo-theme-ayer)
- [http://theme-next.iissnan.com/](http://theme-next.iissnan.com/)
- 美化
  - [https://www.cnblogs.com/mrwuzs/p/7943337.html](https://www.cnblogs.com/mrwuzs/p/7943337.html)
  - [https://blog.csdn.net/nightmare_dimple/article/details/86661502](https://blog.csdn.net/nightmare_dimple/article/details/86661502)
  - [https://www.cnblogs.com/zhangxiaochn/p/Hexo_Theme_Next.html](https://www.cnblogs.com/zhangxiaochn/p/Hexo_Theme_Next.html)

### 可玩性，next 插件

- 官方链接：[https://widgetpack.com](https://widgetpack.com)
- [http://www.cduyzh.com/hexo-settings-3/](http://www.cduyzh.com/hexo-settings-3/)
- next 插件：[http://www.april1985.com/](http://www.april1985.com/)

### Daovoice

- [https://zhuanlan.zhihu.com/p/55796365](https://zhuanlan.zhihu.com/p/55796365)
- [http://dashboard.daovoice.io/app/6e441dba/install](http://dashboard.daovoice.io/app/6e441dba/install) oceanfly 管理员

### 字体图标

- Font awesome：[http://www.fontawesome.com.cn/](http://www.fontawesome.com.cn/)

### 评论 Leancloud

- [https://www.leancloud.cn/](https://www.leancloud.cn/)
- theme-next-needmoreshare2

#### 拼音测试

- [https://github.com/derekhe/pinyin-test](https://github.com/derekhe/pinyin-test)

### hexo 插件

- hexo-generator-random [https://github.com/Drew233/hexo-generator-random](https://github.com/Drew233/hexo-generator-random)

### hexo 添加本地图片

- `npm i` [github.com/CodeFalling/hexo-asset-image](http://github.com/CodeFalling/hexo-asset-image) --save
- [https://www.cnblogs.com/codehome/p/8428738.html?utm_source=debugrun&utm_medium=referral](https://www.cnblogs.com/codehome/p/8428738.html?utm_source=debugrun&utm_medium=referral)
- hexo （图片路径错误/.com//）
  - 解决：[https://segmentfault.com/q/1010000020310187/a-1020000020311907](https://segmentfault.com/q/1010000020310187/a-1020000020311907)

```bash
npm install https://github.com/CodeFalling/hexo-asset-image --save
npm install https://github.com/bobcn/hexo_resize_image.js.git --save
```

## 站点

- 我的狗窝：[https://blankj.com](https://blankj.com)
  - github 地址： [https://github.com/Blankj](https://github.com/Blankj)
- [https://bestzuo.cn/about/](https://bestzuo.cn/about/)

---

## 相关
