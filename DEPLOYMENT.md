# 部署指南 - 心血管代谢健康数字助手

本项目已成功构建生产版本，位于 `dist/` 目录下。以下是几种免费的部署方案：

## 方案一：Vercel 部署（推荐，最简单）

### 步骤：
1. 访问 https://vercel.com/
2. 使用 GitHub 账号登录
3. 点击 "Add New..." → "Project"
4. 导入您的项目仓库
5. Vercel 会自动检测到这是一个 Vite 项目
6. 点击 "Deploy"，等待约 1-2 分钟
7. 部署完成后，您将获得一个公共网址（如：https://your-project-name.vercel.app）

### 优点：
- 完全免费
- 自动 HTTPS
- 全球 CDN 加速
- 支持自定义域名

---

## 方案二：Netlify 部署

### 步骤：
1. 访问 https://www.netlify.com/
2. 注册/登录账号
3. 直接将 `dist/` 文件夹拖放到页面上的上传区域
4. 或者连接 GitHub 仓库进行自动部署
5. 等待部署完成，获得公共网址

### 优点：
- 完全免费
- 拖拽式部署，非常简单
- 支持表单和函数
- 支持自定义域名

---

## 方案三：GitHub Pages

### 步骤：
1. 在项目根目录创建 `vite.config.ts`（如果还没有），添加 base 配置：
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/your-repo-name/',
})
```

2. 重新构建：
```bash
npm run build
```

3. 将 `dist/` 目录的内容推送到 GitHub 仓库的 `gh-pages` 分支

4. 在 GitHub 仓库设置中启用 GitHub Pages

### 优点：
- 完全免费
- 与 GitHub 集成良好

---

## 方案四：Cloudflare Pages

### 步骤：
1. 访问 https://pages.cloudflare.com/
2. 注册/登录 Cloudflare 账号
3. 创建新项目，连接 GitHub 仓库
4. 配置构建命令：`npm run build`
5. 配置输出目录：`dist`
6. 点击 "Save and Deploy"

### 优点：
- 完全免费
- Cloudflare 全球 CDN
- 极快的访问速度

---

## 当前状态

✅ 开发服务器运行中：http://localhost:5173/
✅ 生产构建已完成：`dist/` 目录已生成
✅ 随时可以部署到上述任一平台

## 快速测试

在部署前，您可以先本地预览生产版本：

```bash
npm run preview
```

然后访问显示的地址即可。
