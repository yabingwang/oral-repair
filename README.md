# 口腔修复学 · 知识图谱

口腔修复学（第3版）教材的交互式知识图谱，基于 [understand-anything](https://github.com) 的 dashboard 渲染。

## 在线访问

部署在 Vercel: `https://oral-repair.vercel.app`（占位 URL）

## 内容概览

| 维度 | 数量 |
|------|------|
| 章节 | 10 章 |
| 节点 | 1363 |
| 边 | 1389 |
| 图片 | 89 |
| 表格 | 5 |
| 学习导览 | 12 步 |

## 项目结构

```
口腔修复学/
├── dist/             # 构建产物（部署到 Vercel 的内容）
├── vercel.json       # Vercel 部署配置
├── DEPLOY.md         # 部署指南
└── README.md         # 本文件
```

## 本地预览

```bash
cd dist
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 重新构建

```bash
# 1. 把图谱复制到 dashboard public/
cp .understand-anything/knowledge-graph.json \
   /Users/bing/.understand-anything-plugin/packages/dashboard/public/

# 2. 构建
cd /Users/bing/.understand-anything-plugin/packages/dashboard
pnpm build:demo

# 3. 替换 dist/
cp -r dist/* /Users/bing/Documents/trae_projects/bing/口腔修复学/dist/
```

## License

口腔修复学教材版权归原作者所有。Dashboard 代码遵循原项目 License。
