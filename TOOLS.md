# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## 📄 PDF 文件处理规则（2026-03-04）

### 自动上传飞书云文档
**用户要求**: 以后生成的 PDF 直接发到云文档，自动存储到专用文件夹。

### 工作流程
```
生成 PDF → 上传飞书云盘"AI 文章 PDF"文件夹 → 获取分享链接 → 发送给用户
```

### 飞书配置
- **文件夹名称**: "AI 文章 PDF"
- **上传方式**: 使用 feishu_drive upload_file
- **分享方式**: 获取文件链接后发送到聊天

### 上传步骤
1. 使用 `feishu_drive` 工具上传 PDF 文件
2. 获取文件 token 和分享链接
3. 在聊天中发送链接给用户

### 示例命令
```bash
# 上传文件
feishu_drive upload_file --path /path/to/file.pdf --name "文章标题.pdf"

# 获取文件信息
feishu_drive info --file_token <token>
```

### 文件命名规范
- 格式：`YYYY-MM-DD-文章标题.pdf`
- 示例：`2026-03-04-AI 编程助手对比.pdf`

---

## 其他工具配置

Add whatever helps you do your job. This is your cheat sheet.
