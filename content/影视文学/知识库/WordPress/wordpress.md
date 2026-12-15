# wordpress

CMS 建站笔记

## 速览

| 模块 | 内容 |
|------|------|
| 基础 | 介绍、XAMPP 环境、界面熟悉 |
| 使用技巧 | 文章/页面/媒体、插件、主题、CSS 调试 |
| 搬家 | 文件 + 数据库迁移、域名 A 记录 |
| 离线编辑 | Live Writer、Zoundry、ScribeFire |

---

## 基础

- 什么是 wordpress，功能，介绍
- 安装 xampp — 搭建 WordPress 的安装环境
- 熟悉界面，使用，进入 WordPress

---

## 使用技巧

- 添加和管理文章及其分类和标签（Gears 加速）
- 添加和管理页面，连接，媒体库
- 如何在文章中插入视频和音乐
- 安装，使用和管理插件
- 安装和使用主题，常用插件
  - one-click-Plugin-updater 来一键安装插件
- 如何修改文字的大小（Firebug 调试 CSS 样式修改标题，正文，链接的字体大小)
- 批量修改标签和分类
  - 插件 simple tags, Batch Categories 1.3.1
  - (添加和管理标签，批量管理标签，智能标签，一键标签，标签云，相关日志）
  - 外网能不能访问本机的问题：cmd → ipconfig /all → 需要直接连接到网络上的可以
- 实现翻页的插件 pagenavi 和 pagebar
  - 自动翻页按钮
  - 手动翻页按钮

### WordPress 网站搬家

1. 主要是文件和数据库的转移 (file management, phpmydatabase)
2. 进行些设置，打开 wp-config.php 基础配置文件，更改数据库的名称保存即可
3. 将域名 A 记录改成新服务器的 IP（Addon Domains)，即将域名绑定到新建的目录

---

## 离线 wordpress 编辑器

- Live Writer , Zoundry , ScribeFire 三大离线编辑器对比总结

### windows live writer

- 入门 — 微软 WLW 的知识
- 特点：
  - 离线编辑，所见即所得，丰富多媒体，设定发布日期
- 下载和安装插件：
  - 表情插件：酷表情，EzEmothion
  - 图片插件：Flickr4Writer Flickr Image
  - 其它插件：Insert Wikipedia Link
  - Bing Translator
  - MP3 Player

---

## 站点

- Striver 的个人博客：www.idealand.com.cn
- bbs.wpcourse.com

---

## 相关
