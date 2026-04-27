完美选择！下面是完整的 **密码生成器** 单页工具代码，可直接部署到 Vercel。代码已预留 AdSense 广告位，上线后只需替换你自己的广告代码即可。

### 你将得到

- 自定义长度（6-32位）和字符类型（大小写/数字/特殊字符）
- 实时密码强度指示器（弱/一般/良好/强）
- 一键复制到剪贴板
- 移动端完美适配，渐变紫色设计
- 使用 `crypto.getRandomValues()` 保证安全性
- 完全本地运行，数据不上传
- 两个 AdSense 广告位（顶部横幅 + 底部原生广告）
- 基础的 SEO 元标签（标题、描述）

---

## 完整代码 (index.html)

> 代码已保存在 `index.html` 文件中，可直接使用

---

## 🚀 极速部署到 Vercel（3分钟）

### 方法一：网页上传（推荐新手）

1. **注册/登录** [Vercel.com](https://vercel.com/)（用 GitHub 直接登录最方便）
2. 点击 **New Project** → 选择 **Upload** 方式
3. 将 `index.html` 文件打包成 `.zip` 上传
4. Vercel 会自动识别为静态站点，点击 **Deploy**
5. 几十秒后你就会得到一个免费域名（例如 `password-generator-xxx.vercel.app`）

> 以后修改代码，只需在 Vercel 项目设置里重新上传 zip 包，或者绑定 GitHub 仓库自动部署。

### 方法二：命令行部署（推荐熟练用户）

```bash
# 1. 安装 Vercel CLI
npm i -g vercel

# 2. 进入项目文件夹
cd "C:\Users\35893\Documents\Obsidian Vault\09-工具类网站\红海\密码生成器"

# 3. 登录 Vercel（首次使用）
vercel login

# 4. 部署到测试环境
vercel

# 5. 部署到生产环境
vercel --prod
```

**部署后你会得到**：
- 测试域名：`https://password-generator-xxx.vercel.app`
- 自动 HTTPS
- 全球 CDN 加速
- 自动部署（如绑定 GitHub）

---

## 💰 AdSense 接入提示

代码中已预留两个广告位，位置在：

1. **顶部广告位**（容器顶部）
2. **底部广告位**（页脚上方）

### 如何替换广告代码

在 `index.html` 中搜索 `<!-- AdSense 广告位 -->`，将占位符替换为你的 AdSense 单元代码：

```html
<!-- 示例：替换顶部广告位 -->
<div class="ad-container-top">
    <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
    <ins class="adsbygoogle"
         style="display:block"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="XXXXXXXXXX"
         data-ad-format="auto"></ins>
    <script>
         (adsbygoogle = window.adsbygoogle || []).push({});
    </script>
</div>
```

**推荐广告类型**：
- 顶部：展示广告（横幅）
- 底部：原生广告或展示广告
- 移动端收入通常更高

---

## 📈 SEO 基础优化清单

### 已包含的 SEO 元素
- ✅ `<title>` 标签（含关键词："密码生成器 - 免费在线强密码生成工具"）
- ✅ `<meta description>` 描述（80-160字）
- ✅ `<meta keywords>` 关键词
- ✅ Open Graph 标签（社交分享优化）
- ✅ 语义化 HTML 结构

### 部署后的 SEO 操作
1. **提交到 Google Search Console**
   - 访问 [search.google.com/search-console](https://search.google.com/search-console)
   - 添加你的 Vercel 域名
   - 提交站点地图（Vercel 会自动生成）

2. **修改 canonical 链接**
   - 在 `<head>` 中找到 `<link rel="canonical">`
   - 替换为你的实际域名

3. **建议的推广关键词**
   - 密码生成器
   - 强密码生成
   - 随机密码
   - 在线密码工具
   - 密码安全

---

## 🎨 技术实现

### 核心技术
- **纯前端**：HTML + CSS + Vanilla JavaScript
- **零依赖**：无需任何第三方库
- **单文件**：所有代码在一个 HTML 文件中

### 安全性
- 使用 `crypto.getRandomValues()` 生成密码（浏览器原生加密 API，非 `Math.random()`）
- 数据完全在本地处理，不上传服务器
- 支持 HTTPS 部署（Vercel 自动提供）

### 密码强度算法
```javascript
// 评分规则：
// 长度：8位+1分，12位+1分，16位+1分
// 字符类型：小写+1分，大写+1分，数字+1分，特殊字符+1分
// 总分 0-7 分：
//   0-3分：弱（红色）
//   4-5分：一般（橙色）
//   6分：良好（黄色）
//   7分：强（绿色）
```

---

## 🔧 自定义修改（可选）

### 修改配色
在 `<style>` 标签中修改：
```css
/* 主色调（渐变紫色） */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* 按钮颜色 */
.btn-primary {
    background: #667eea;
}
```

### 修改字符集
在 `<script>` 标签中修改：
```javascript
const CHARSET = {
    uppercase: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
    lowercase: 'abcdefghijklmnopqrstuvwxyz',
    numbers: '0123456789',
    symbols: '!@#$%^&*()_+-=[]{}|;:,.<>?'
};
```

---

## 🌐 浏览器兼容性

| 浏览器 | 最低版本 | 说明 |
|--------|---------|------|
| Chrome | 11+ | 完美支持 |
| Firefox | 21+ | 完美支持 |
| Safari | 6.1+ | 完美支持 |
| Edge | 12+ | 完美支持 |

**注意**：`crypto.getRandomValues()` 需要现代浏览器支持，IE 不支持。

---

## 📂 文件结构

```
密码生成器/
├── index.html          # 主文件（包含 HTML/CSS/JS）
└── README.md           # 本说明文档
```

---

现在，你就可以拥有一个能赚钱的极简密码生成器了。整个流程从看到代码到上线，熟练后真的只要半小时。

开始堆你的第三个工具吧！需要下一个工具的代码时随时叫我。
