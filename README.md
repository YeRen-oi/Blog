# 野·人的博客

公开博客网站，托管在 GitHub Pages：https://yeren-oi.github.io/Blog/

## 如何发布一个新文件（电脑操作）

1. 打开本仓库，进入 `files/` 文件夹，点 **Add file → Upload files**，把要分享的文件（例如 `.ipa`）拖进去上传，点 **Commit changes**。
2. 回到仓库根目录，打开 `apps.json`，点铅笔图标编辑，在数组里添加一条记录（注意条目之间用英文逗号分隔）：

```json
[
  {
    "name": "应用名称",
    "version": "1.0.0",
    "size": "5.2 MB",
    "category": "工具",
    "description": "一句话介绍这个应用。",
    "tags": ["标签1", "标签2"],
    "file": "文件名.ipa",
    "updated": "2026-12-11"
  }
]
```

3. 点 **Commit changes** 保存。等 1~2 分钟，刷新博客首页就能看到新内容，访客点「下载」即可下载 `files/` 里的对应文件。

## 字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| name | 是 | 显示的应用名称 |
| file | 是 | `files/` 文件夹里的文件名，要和上传的文件名完全一致 |
| version | 否 | 版本号 |
| size | 否 | 文件大小，如 `5.2 MB` |
| category | 否 | 分类，首页会自动生成分类筛选按钮 |
| description | 否 | 介绍文字 |
| tags | 否 | 标签数组 |
| updated | 否 | 更新日期，如 `2026-12-11` |

## 注意

- GitHub 网页上传单个文件上限 25 MB。
- 只上传你有权分享的文件。
- 修改网站标题、样式等，编辑 `index.html` 即可；也可以直接让 Muse 帮你改。
