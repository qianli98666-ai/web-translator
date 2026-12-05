# 网页翻译 · Web Translator

输入网址抓取网页文字（或直接粘贴文字），自动识别原文语言，选择目标语言翻译。
纯静态单页，无后端、无构建、无需注册，打开 `index.html` 就能用。

## 功能

- **抓取网页文字**：输入 URL，自动提取标题与正文（段落/标题/列表），过滤导航、脚本、样式。
  抓取按顺序降级：Jina Reader → AllOrigins 代理 → CodeTabs 代理 → 直连。
- **粘贴文字**：抓不到的页面（需登录、强反爬）可手动复制粘贴。
- **自动识别语言**：本地识别，不消耗接口额度。先按文字系统判断（中文/日文假名/韩文/西里尔/阿拉伯/泰文等），拉丁字母语言用停用词打分（英/西/法/德/葡/意/荷/印尼/越南/土耳其/波兰/瑞典/马来等）。识别结果会显示出来，也可以手动改原文语言。
- **选择目标语言**：内置 30+ 种语言，可一键交换原文/目标语言。
- **免费翻译接口，多源自动降级**（某个限流或挂了自动换下一个）：
  1. [MyMemory](https://mymemory.translated.net/) — 无需 Key，按 IP 有每日免费额度；高级设置里填邮箱可提高额度。
  2. [SimplyTranslate](https://simplytranslate.org/)（iciba 引擎）
  3. [LibreTranslate](https://libretranslate.com/) 公共实例 — 可选填自己的 API Key。
  4. [Lingva Translate](https://lingva.ml/) 公共实例
  5. Google 翻译非官方端点（`translate_a/single?client=gtx`）
- **长文分块**：按段落/句子切成 ≤450 字的块逐块翻译，带进度条。
- **译文复制 / 下载 .txt**。
- 高级设置（MyMemory 邮箱、LibreTranslate Key）只保存在本机浏览器 `localStorage`，不上传任何服务器。

## 使用

直接用浏览器打开 `index.html`，或起一个静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

也可以部署到 GitHub Pages / Cloudflare Pages / Vercel 等任意静态托管，零配置。

## 说明与限制

- 免费接口都有额度与稳定性限制：MyMemory 匿名额度按 IP 计算（共享 IP 容易先被用完），公共实例可能临时不可用——这正是做多源降级的原因。页面会提示实际用了哪个接口，全部失败时会列出每个接口的错误。
- 网页抓取受目标站 CORS 与反爬限制，代理抓不到时请手动粘贴文字。
- 自动识别对短文本（几个词）可能不准，可手动选择原文语言。
- 翻译质量取决于所用免费接口，重要内容请人工校对。

## 结构

```
index.html   # 全部代码（HTML + CSS + JS 单文件，纯逻辑与界面分离，可用 Node 测试）
README.md
```

## 后续可加

- 浏览器扩展版（选中文字右键翻译、整页翻译）
- 双语对照显示
- 接入 Grok / 其他大模型 API 做高质量翻译（需用户自备 Key）
