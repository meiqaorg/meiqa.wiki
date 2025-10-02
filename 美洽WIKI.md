# 美洽官网项目 Wiki

> **项目名称**: 美洽客服系统官方网站  
> **网址**: https://meiqa.org  
> **最后更新**: 2025-01-02  
> **版本**: v1.0

---

## 📑 目录

1. [项目概述](#项目概述)
2. [技术栈](#技术栈)
3. [文件结构](#文件结构)
4. [页面说明](#页面说明)
5. [SEO优化](#seo优化)
6. [关键功能](#关键功能)
7. [部署指南](#部署指南)
8. [维护手册](#维护手册)
9. [常见问题](#常见问题)

---

## 项目概述

### 项目简介
美洽官网是一个专注于智能客服系统的营销型网站，提供产品介绍、功能展示、全平台下载等服务。

### 核心目标
- 🎯 品牌展示：展示美洽客服系统的核心功能和优势
- 📥 引导下载：提供Windows/Mac/iOS/Android全平台下载入口
- 🔍 SEO优化：通过关键词优化提升搜索引擎排名
- 💬 用户转化：引导用户注册试用或联系销售

### 品牌关键词
- **主关键词**: 美洽、美洽下载
- **次要关键词**: 美洽客服、智能客服系统、AI客服
- **长尾关键词**: 美洽客服系统下载、美洽App下载、在线客服软件

---

## 技术栈

### 前端框架
- **Bootstrap 5.3.0**: 响应式布局框架
- **Bootstrap Icons 1.10.0**: 图标库
- **原生 JavaScript (ES6+)**: 交互逻辑

### CSS技术
- CSS3 动画和过渡效果
- Flexbox / Grid 布局
- 媒体查询（响应式设计）
- 毛玻璃效果（backdrop-filter）
- 渐变色和阴影

### JavaScript功能
- IntersectionObserver API: 滚动动画
- 鼠标事件: 3D悬停效果
- 页面可见性 API: 标题动态切换

### SEO技术
- Schema.org 结构化数据
- Open Graph 标签
- Twitter Card 标签
- Sitemap.xml
- Robots.txt

---

## 文件结构

```
meiqa.org/
├── index.html              # 首页（主页面）
├── download.html           # 下载页面
├── styles.css              # 全局样式表
├── download.css            # 下载页样式表
├── script.js               # 交互脚本
├── sitemap.xml            # 网站地图
├── robots.txt             # 爬虫规则
├── favicon.png            # 网站图标
├── logo.png               # Logo图片
├── meiqa-banner.svg       # Hero区域Banner
├── meiqa-chanpin.png      # 产品预览图
├── meiqa-ai.png           # AI助手展示图
├── meiqa-duoren.png       # 多人协作展示图
├── meiqa-qiye.png         # 企业版展示图
├── meiqa-download.png     # 下载页Hero背景图
├── Android.svg            # Android图标
├── ios.svg                # iOS图标
├── macos.svg              # macOS图标
├── Windows.svg            # Windows图标
└── README.md              # 项目说明文档
```

---

## 页面说明

### 1️⃣ index.html (首页)

#### 页面结构
```
导航栏
  ├── Logo + 美洽品牌名
  ├── 首页
  ├── 美洽下载
  └── 立即下载按钮

Hero 区域
  ├── 主标题：每一次对话，都是一次增长
  ├── 副标题：美洽 - 让更多企业轻松拥有智能客服 AI
  ├── Banner 图片
  └── 5个平台下载按钮（Windows/Android/Google/iPhone/MacOS）

产品预览区域
  ├── 面包屑导航
  └── 产品展示图

AI智能助手区域
  ├── 标题：美洽 AI 智能客服助手
  ├── 功能介绍
  └── AI助手展示图

客服工单管理区域
  ├── 标题：美洽客服工单管理系统
  ├── 工单智能分类
  └── 数据云端同步

核心功能区域
  ├── 在线客服对话
  ├── 客户数据分析
  ├── 多渠道接入
  └── 智能机器人

多客服协作区域
  ├── 标题：美洽多客服协作系统
  ├── 功能特性
  └── 协作展示图

企业服务区域
  ├── 标题：企业办公，选择美洽 365
  ├── 企业级功能
  └── 企业版展示图

全平台下载区域
  ├── 标题：美洽下载 - 全平台覆盖
  └── 6个平台卡片（Windows/Mac/Linux/Android/iOS/Web）

页脚
  ├── 品牌信息
  ├── 产品链接
  ├── 解决方案
  ├── 支持
  ├── 关于
  └── 版权信息
```

#### Schema 结构化数据
- **WebSite**: 网站基本信息 + SearchAction
- **SoftwareApplication**: 软件应用信息 + 评分
- **Organization**: 组织信息 + 联系方式
- **FAQPage**: 4个常见问题
- **HowTo**: 注册教程（5步）

#### 关键词密度
- "美洽" 出现约 **35次**
- "美洽下载" 出现约 **12次**
- 关键词密度: **2-3%**

---

### 2️⃣ download.html (下载页)

#### 页面结构
```
导航栏
  └── 同首页

Hero 区域
  ├── 背景图：meiqa-download.png
  ├── 主标题：美洽 App 4.0.0 全新版本
  └── 副标题：极致体验 邀你使用

下载区域
  ├── 面包屑导航
  ├── 区域标题：美洽下载 - 美洽客服系统全平台下载
  └── 4个下载卡片
      ├── iPhone APP (iOS 10.0+)
      ├── Android APP (Android 4.0+)
      ├── Windows 客户端 (Windows 7+)
      └── macOS 客户端 (macOS 10.8+)

网页版区域
  ├── 标题：美洽网页版 - 无需下载，注册即用
  └── 说明文字

FAQs 区域
  ├── 8个常见问题
  ├── 美洽是什么？
  ├── 美洽支持哪些平台？
  ├── 美洽怎么下载安装？
  ├── 美洽客服系统收费吗？
  ├── 美洽和其他客服软件有什么区别？
  ├── 美洽适合什么行业使用？
  ├── 美洽客服系统安全吗？
  └── 美洽如何快速上手使用？

页脚
  └── 同首页
```

#### Schema 结构化数据
- **WebPage**: 页面信息 + Breadcrumb
- **FAQPage**: 8个详细问答
- **HowTo**: 下载安装教程（5步）

#### 关键词密度
- "美洽" 出现约 **40次**
- "美洽下载" 出现约 **8次**
- 关键词密度: **3-4%**

---

## SEO优化

### Meta标签优化

#### index.html
```html
<title>美洽 | 美洽下载 - MEIQA.ORG</title>
<meta name="description" content="美洽是国内领先的智能客服系统，提供AI客服、在线客服、全渠道客服解决方案。支持Windows/Mac/iOS/Android全平台，免费试用，7x24小时智能服务，已服务10万+企业。">
<meta name="keywords" content="美洽,美洽客服,智能客服系统,AI客服,在线客服软件,客服系统,美洽下载">
```

#### download.html
```html
<title>美洽下载 - MEIQA.ORG</title>
<meta name="description" content="美洽客服系统下载中心，提供Windows客户端、Mac客户端、iPhone App、Android App免费下载。美洽4.0全新版本，极致体验，支持AI智能客服，一键安装即用。">
<meta name="keywords" content="美洽下载,美洽客服下载,美洽App下载,美洽Windows下载,美洽Mac下载,美洽iPhone下载,美洽Android下载">
```

### Open Graph 优化
- `og:title`: 页面标题
- `og:description`: 页面描述
- `og:url`: 规范URL
- `og:type`: website
- `og:image`: 分享图片
- `og:site_name`: 美洽客服

### Schema.org 结构化数据

#### 首页包含5个Schema
1. **WebSite** - 网站信息 + 搜索功能
2. **SoftwareApplication** - 软件应用 + 评分4.8
3. **Organization** - 组织信息 + 社交媒体
4. **FAQPage** - 4个核心问答
5. **HowTo** - 注册流程（5步）

#### 下载页包含3个Schema
1. **WebPage** - 页面信息 + 面包屑
2. **FAQPage** - 8个详细问答
3. **HowTo** - 下载安装流程（5步）

### Sitemap.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://meiqa.org/</loc>
    <lastmod>2025-01-02</lastmod>
    <changefreq>daily</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://meiqa.org/download.html</loc>
    <lastmod>2025-01-02</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
</urlset>
```

### Robots.txt
```
User-agent: *
Allow: /
Disallow: /script.js

Sitemap: https://meiqa.org/sitemap.xml

User-agent: bingbot
Allow: /
Crawl-delay: 1

User-agent: Googlebot
Allow: /
Crawl-delay: 1
```

### SEO检查清单
- ✅ 每页唯一H1标签
- ✅ 语义化HTML结构
- ✅ 图片alt属性完整
- ✅ Canonical标签
- ✅ 移动端响应式
- ✅ 页面加载速度优化
- ✅ 内部链接结构清晰
- ✅ 面包屑导航

---

## 关键功能

### 1. 响应式设计

#### 断点设置
- **移动端**: < 768px
- **平板**: 768px - 991px
- **桌面**: ≥ 992px

#### 关键适配
```css
/* Banner图片响应式 */
.banner-image {
  max-width: 800px;  /* PC端 */
}

@media (max-width: 768px) {
  .banner-image {
    max-width: 400px;  /* 移动端 */
  }
}
```

### 2. 动画效果

#### 滚动动画
使用 IntersectionObserver 实现元素进入视口时的动画：
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('animate-in');
    }
  });
});
```

#### 3D悬停效果
鼠标移动时图片产生3D视差效果：
```javascript
document.addEventListener('mousemove', function(e) {
  const images = document.querySelectorAll('.image-3d-hover');
  // 计算旋转角度
  const rotateX = (y - centerY) / 20;
  const rotateY = (centerX - x) / 20;
  // 应用3D变换
  image.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale3d(1.02, 1.02, 1.02)`;
});
```

### 3. 毛玻璃效果

#### 导航栏
```css
.navbar {
  backdrop-filter: blur(20px) saturate(180%);
  -webkit-backdrop-filter: blur(20px) saturate(180%);
  background-color: rgba(255, 255, 255, 0.5) !important;
}
```

#### 平台下载按钮
```css
.platform-download-btn {
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255, 255, 255, 0.3);
}
```

### 4. 渐变色设计

#### Hero区域背景
```css
.hero-section {
  background: linear-gradient(to top, #DBF8FE 0%, #F6F9FD 100%);
}
```

#### 标题渐变色
```css
.title-gradient {
  background: linear-gradient(135deg, #30AFFF 0%, #1A85FF 50%, #C377F8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

---

## 部署指南

### 本地开发

#### 1. 克隆项目
```bash
cd /Users/ok/已上线项目/meiqa.org
```

#### 2. 启动本地服务器
使用任意HTTP服务器，例如：
```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx http-server -p 8000

# PHP
php -S localhost:8000
```

#### 3. 访问网站
打开浏览器访问: `http://localhost:8000`

### 生产部署

#### 服务器要求
- 支持静态文件托管
- HTTPS 支持
- Gzip/Brotli 压缩

#### 推荐平台
- **Vercel**: 零配置部署，自动HTTPS
- **Netlify**: 支持表单、函数等功能
- **GitHub Pages**: 免费托管
- **Cloudflare Pages**: CDN加速
- **传统服务器**: Nginx/Apache

#### Nginx 配置示例
```nginx
server {
    listen 80;
    server_name meiqa.org www.meiqa.org;
    
    # 重定向到HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name meiqa.org www.meiqa.org;
    
    root /var/www/meiqa.org;
    index index.html;
    
    # SSL证书
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # Gzip压缩
    gzip on;
    gzip_types text/css application/javascript image/svg+xml;
    
    # 缓存控制
    location ~* \.(css|js|jpg|jpeg|png|gif|svg|ico)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
    
    # HTML不缓存
    location ~* \.html$ {
        expires -1;
        add_header Cache-Control "no-store, no-cache, must-revalidate";
    }
}
```

#### DNS设置
```
A     @       服务器IP
A     www     服务器IP
CNAME download download.meiqa.org (指向下载服务器)
```

### 性能优化清单
- ✅ 启用 Gzip/Brotli 压缩
- ✅ 配置浏览器缓存
- ✅ 使用 CDN 加速静态资源
- ✅ 图片格式优化（WebP）
- ✅ 延迟加载非首屏图片
- ✅ 精简 CSS/JS（minify）

---

## 维护手册

### 日常维护

#### 1. 更新下载链接
修改文件: `index.html`, `download.html`
```html
<!-- 找到下载链接 -->
<a href="https://download.meiqa.org/windows">

<!-- 更新为新版本链接 -->
<a href="https://download.meiqa.org/v4.1/windows">
```

#### 2. 更新FAQ内容
修改文件: `download.html`
```html
<!-- 在FAQs区域添加新问题 -->
<div class="accordion-item">
  <h2 class="accordion-header">
    <button class="accordion-button collapsed" type="button" 
            data-bs-toggle="collapse" data-bs-target="#faq9">
      新问题标题？
    </button>
  </h2>
  <div id="faq9" class="accordion-collapse collapse">
    <div class="accordion-body">
      问题答案内容
    </div>
  </div>
</div>
```

同时更新Schema数据：
```javascript
{
  "@type": "Question",
  "name": "新问题标题？",
  "acceptedAnswer": {
    "@type": "Answer",
    "text": "问题答案内容"
  }
}
```

#### 3. 更新版本号
修改文件: `download.html`
```html
<!-- Hero区域标题 -->
<h1 class="download-title">美洽 App 4.1.0<br>全新版本</h1>

<!-- 下载卡片版本信息 -->
<p class="info-item">版本：4.1.7 <a href="#" class="link-text">版本记录</a></p>
```

#### 4. 更新Sitemap
修改文件: `sitemap.xml`
```xml
<url>
  <loc>https://meiqa.org/</loc>
  <lastmod>2025-01-15</lastmod>  <!-- 更新日期 -->
  <changefreq>daily</changefreq>
  <priority>1.0</priority>
</url>
```

提交到搜索引擎：
```bash
# Google Search Console
https://search.google.com/search-console

# Bing Webmaster Tools
https://www.bing.com/webmasters
```

### 内容更新

#### 修改主标语
文件: `index.html`
```html
<h1 class="display-4 fw-bold mb-4">
  <span class="title-dark">新的标语前半部分，</span>
  <span class="title-gradient">新的标语后半部分</span>
</h1>
```

#### 添加新功能模块
1. 在合适位置添加新section
2. 使用Bootstrap网格系统布局
3. 保持与现有风格一致
4. 添加相应的CSS样式

#### 更换图片
1. 准备新图片（建议压缩优化）
2. 替换对应的图片文件
3. 更新HTML中的alt属性
4. 检查移动端显示效果

### SEO维护

#### 每月检查
- [ ] Google Search Console 收录情况
- [ ] Bing Webmaster Tools 索引状态
- [ ] 关键词排名变化
- [ ] 页面加载速度
- [ ] 移动端友好性测试

#### 工具推荐
- **Google PageSpeed Insights**: 性能检测
- **Google Rich Results Test**: 富媒体结果测试
- **Schema.org Validator**: Schema验证
- **GTmetrix**: 综合性能分析
- **Ahrefs/SEMrush**: 关键词和竞品分析

---

## 常见问题

### Q1: 如何修改网站配色？
A: 主要颜色定义在 `styles.css` 开头：
```css
:root {
  --primary-color: #667eea;
  --gradient-start: #30AFFF;
  --gradient-end: #C377F8;
}
```

### Q2: 如何添加新的下载平台？
A: 在 `download.html` 的下载区域复制一个卡片模板，修改内容即可。

### Q3: 为什么修改后搜索引擎没有更新？
A: SEO需要时间，通常7-14天。可以通过以下方式加速：
- 提交sitemap到Google/Bing
- 使用IndexNow API提交更新
- 在Search Console请求重新抓取

### Q4: 如何禁用某个动画效果？
A: 在 `styles.css` 中注释掉对应的animation：
```css
/* section {
  animation: fadeInUp 0.8s ease;
} */
```

### Q5: 如何添加Google Analytics？
A: 在 `</head>` 标签前添加GA代码：
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Q6: 如何优化图片加载速度？
A: 
1. 使用WebP格式（保留PNG作为fallback）
2. 压缩图片（TinyPNG、ImageOptim）
3. 添加lazy loading：`<img loading="lazy" src="...">`
4. 使用CDN托管图片

### Q7: 如何备份网站？
A: 
```bash
# 压缩整个项目
cd /Users/ok/已上线项目
tar -czf meiqa.org-backup-$(date +%Y%m%d).tar.gz meiqa.org/

# 或使用Git
cd meiqa.org
git init
git add .
git commit -m "Initial commit"
git remote add origin [your-repo-url]
git push -u origin main
```

---

## 更新日志

### v1.0 (2025-01-02)
- ✅ 初始版本发布
- ✅ 完成首页和下载页设计
- ✅ 实现响应式布局
- ✅ 添加动画效果
- ✅ SEO优化完成
- ✅ Schema结构化数据
- ✅ 关键词密度优化

### 待办事项
- [ ] 添加多语言支持
- [ ] 集成在线客服插件
- [ ] 添加用户评价模块
- [ ] 制作产品演示视频
- [ ] 优化图片为WebP格式
- [ ] 添加暗黑模式

---

## 技术支持

### 联系方式
- **网站**: https://meiqa.org
- **邮箱**: support@meiqa.org
- **文档**: 本Wiki

### 相关链接
- [Bootstrap 5 文档](https://getbootstrap.com/docs/5.3)
- [Schema.org 文档](https://schema.org)
- [Google Search Central](https://developers.google.com/search)
- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmasters-guidelines-30fba23a)

---

**文档维护**: 定期更新  
**最后审核**: 2025-01-02  
**文档版本**: 1.0

