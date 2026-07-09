# 口腔修复学知识图谱 · 部署指南

## 📦 已准备就绪

```
口腔修复学/
├── dist/                  # 静态构建产物（可直接部署）
│   ├── index.html         # SPA 入口
│   ├── knowledge-graph.json  # 知识图谱（1.0 MB）
│   ├── meta.json
│   ├── config.json
│   ├── favicon.ico/svg
│   └── assets/            # JS + CSS 资源（2.5 MB）
├── vercel.json            # Vercel 部署配置
└── 口腔修复学资料库/        # 原始资料
```

> 总大小 3.5 MB，全球 CDN 加速后首屏加载 < 1.5s。

---

## 🚀 方案一：Vercel CLI 一行部署（推荐 · 免费）

```bash
# 1. 安装 Vercel CLI（首次需要）
npm i -g vercel

# 2. 登录（会跳浏览器）
vercel login

# 3. 进入 dist 目录并部署
cd "/Users/bing/Documents/trae_projects/bing/口腔修复学/dist"
vercel --prod --yes
```

部署成功后 Vercel 会返回一个 URL，类似：
```
✅ Production: https://oral-repair-xxx.vercel.app
```

可在 https://vercel.com/dashboard 绑定自定义域名（Settings → Domains）。

---

## 🌐 方案二：网页拖拽部署（最简单 · 无需 CLI）

1. 打开 https://vercel.com/new
2. 用 GitHub / GitLab / Bitbucket 账号登录
3. 找到 "**Import Third-Party Git Repository**" 或
   在 Vercel Dashboard → Add New → Project → 拖入 `dist/` 文件夹
4. **Framework Preset**: Other
5. **Build Command**: 留空
6. **Output Directory**: `./`
7. 点击 **Deploy**

约 30 秒后部署完成。

---

## 🔄 更新内容（已修改图谱后）

每次修改 `口腔修复学/.understand-anything/knowledge-graph.json` 后：

```bash
# 1. 重新构建
cp "/Users/bing/Documents/trae_projects/bing/口腔修复学/.understand-anything/knowledge-graph.json" \
   /Users/bing/.understand-anything-plugin/packages/dashboard/public/knowledge-graph.json

cd /Users/bing/.understand-anything-plugin/packages/dashboard
pnpm build:demo

# 2. 复制到 dist 并重新部署
cp -r dist/* "/Users/bing/Documents/trae_projects/bing/口腔修复学/dist/"
cd "/Users/bing/Documents/trae_projects/bing/口腔修复学/dist"
vercel --prod --yes
```

或者更简单：把 dist/ 放到 Git 仓库，Vercel 自动 CI/CD。

---

## 💡 进阶：自动部署（Git + Vercel）

```bash
cd "/Users/bing/Documents/trae_projects/bing/口腔修复学"
git init
git add dist/ vercel.json
git commit -m "Deploy oral-repair knowledge graph"
git remote add origin https://github.com/<你的用户名>/oral-repair.git
git push -u origin main
```

然后在 Vercel 关联该 Git 仓库 → 以后 `git push` 即自动部署。

---

## 📊 资源占用

| 资源 | 数量 |
|------|------|
| 节点 | 1363 |
| 边 | 1389 |
| 章节层 | 10 |
| 教学资源（图片+表格）| 94 |
| 导览步骤 | 12 |
| dist 总大小 | 3.5 MB |
| gzip 后 | ~ 770 KB |

Vercel 免费额度：100 GB 带宽/月，个人使用绰绰有余。
