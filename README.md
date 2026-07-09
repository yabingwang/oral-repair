# 口腔修复学 · 知识图谱

口腔修复学（第3版）教材的交互式知识图谱，基于 [understand-anything](https://github.com) 的 dashboard 渲染。

## 🌐 在线访问

**https://oral-repair.vercel.app**

## 内容概览

| 维度     | 数量  |
| -------- | ----- |
| 章节     | 10 章 |
| 节点     | 1363  |
| 边       | 1389  |
| 图片     | 89    |
| 表格     | 5     |
| 学习导览 | 12 步 |

## 项目结构

```
口腔修复学/                ← 仓库根（直接部署到 Vercel）
├── index.html              # SPA 入口
├── knowledge-graph.json    # 知识图谱（1.0 MB）
├── assets/                 # JS + CSS 资源（2.5 MB）
├── vercel.json             # Vercel 部署配置
├── DEPLOY.md               # 部署指南
├── README.md               # 本文件
├── .gitignore              # 排除原始资料
├── 口腔修复学资料库/         # ← 不上传到 Git（私人书籍）
└── .understand-anything/   # ← 不上传到 Git（工作目录）
```

## 本地预览

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 重新构建

```bash
# 1. 把最新图谱复制到 dashboard public/
cp .understand-anything/knowledge-graph.json \
   /Users/bing/.understand-anything-plugin/packages/dashboard/public/

# 2. 构建
cd /Users/bing/.understand-anything-plugin/packages/dashboard
pnpm build:demo

# 3. 平铺到仓库根
cd "/Users/bing/Documents/trae_projects/bing/口腔修复学"
rm -rf assets index.html knowledge-graph.json meta.json config.json favicon.ico favicon.svg
cp -r /Users/bing/.understand-anything-plugin/packages/dashboard/dist/* .

# 4. 提交推送（Vercel 自动部署）
git add -A
git commit -m "Update knowledge graph"
git push
```

## License

口腔修复学教材版权归原作者所有。Dashboard 代码遵循原项目 License。
