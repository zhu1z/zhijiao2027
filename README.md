# 支教2027

一个简洁的支教活动报名表下载网站，适用于 GitHub Pages。

## 文件结构

```text
.
├── index.html
├── files/
│   └── 支教2027报名表.docx
└── README.md
```

## 添加报名表

将最终版 Word 文件放入 `files` 文件夹，并命名为：

`支教2027报名表.docx`

首页下载链接已经指向该文件，无需修改 HTML。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `zhijiao2027`。
2. 上传 `index.html`、`README.md` 和 `files/` 文件夹（包含 Word 报名表）。
3. 打开仓库 Settings → Pages。
4. 在 Build and deployment 中选择 Deploy from a branch。
5. Branch 选择 `main`，目录选择 `/ (root)`，保存。
6. 等待 GitHub Pages 部署完成，即可通过页面给出的地址访问。

注意：目前压缩包中的 `files` 文件夹尚未包含正式报名表。请放入最终版 `.docx` 后再发布。
