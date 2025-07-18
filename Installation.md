# 安装指南 / Installation

## Windows

下载最新版安装包并双击运行即可完成安装。  
👉 下载地址：在 [Releases 页面](https://github.com/MichaelChen2025/Anamorphic-Lens-Photo-Restoration-Tool/releases) 复制链接。

⚠️ 如遇权限提示，请右键「以管理员身份运行」。

---

## 源码运行（开发者/测试模式）

```bash
git clone https://github.com/MichaelChen2025/Anamorphic-Lens-Photo-Restoration-Tool.git
cd Anamorphic-Lens-Photo-Restoration-Tool
pip install -r requirements.txt
python app.py
```
支持 Python 3.8 及以上版本。
依赖库包括：rawpy, Pillow。

---

## 🖼️ Usage（使用教程）

```markdown
# 使用教程 / Usage

## 普通用户模式

1. 启动程序 → 点击「选择输入文件夹」；
2. 根据图片内容，选择或自定义倍率；
3. 选择输出格式（PNG / JPEG / TIFF）；
4. 点击「开始处理图像」；
5. 处理完成后点击「打开输出文件夹」查看结果。

---

## 参数说明

| 参数         | 含义 | 说明 |
|--------------|------|------|
| Stretch Ratio（倍率） | 横向拉伸比例 | 可自定义数值，如 1.5、1.42 等 |
| Output Format（输出格式） | PNG / JPEG / TIFF | JPEG 存为 JPG，PNG 保存无损压缩 |
