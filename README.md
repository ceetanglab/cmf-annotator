# CMF 标注工具

**在浏览器中给产品渲染图拉引线标注材质、颜色与工艺，一键导出可交付的 CMF 标注总表。**

[造型食堂](https://www.ceetang.com/) 出品 · 中文 / English · 支持离线使用 · 图片不上传服务器

[在线使用](https://cmf.ceetang.com/) · [GitHub 仓库](https://github.com/ceetanglab/cmf-annotator) · [使用说明 / User guide](docs/使用说明.md) · [授权条款 (MIT)](LICENSE) · [更新记录](docs/changelog/) · [二次开发](#二次开发)

## 开始使用

**方式一：下载后用**（断网也能用）

1. 打开 [`releases/cmf-annotator.html`](releases/cmf-annotator.html)，点右上角 **Download raw file** 下载（或右键「链接另存为」）
2. 双击，用 Chrome / Edge 打开
3. 把渲染图拖进窗口（或 `Ctrl/⌘ + V` 直接粘贴截图）就能开始标

整个工具就装在这一个文件里——不装 Node、不联网、没有外链资源。发给同事、拷进内网盘，都是这一个文件。

**方式二：在线打开**：<https://cmf.ceetang.com>  
想先看它能做什么、适合谁用：<https://cmf.ceetang.com/about.html>

## 三步上手

1. **放图**：拖入渲染图，左侧「渲染图」可以继续加图
2. **标**：工具条选「标注」，在图上拖出引线，右栏按 CMF 五栏填部件 / 材质 / 工艺 / 颜色 / 备注
3. **出图**：左下「导出」选画板与分辨率，导出 PNG / PDF / 分层 SVG

## 能做什么

- **引线标注**：在渲染图上拖出引线，锚点可拖动；引线颜色、粗细、端点（圆点 / 箭头）和标注框样式按全局 + 单条两级设置，改全局会同步到全部标注
- **CMF 五栏**：名称、颜色（支持潘通色号）、材质、工艺、制作工序、特别说明；常用材质与工艺可点标签快速填入，栏目可自由增删
- **颜色不靠肉眼**：内置潘通色卡，框里存的是色号，换电脑、发供应商都不跑色
- **多图拼接**：一次拖入多张图按顺序并排拼接，同一个产品的正面 / 侧面 / 细节图放在一张画布上标
- **画板**：画布上可放多块画板，各自设比例（A4 / A3 / 方形 / 16:9 / 自由）、底色与像素尺寸，自动画布跟着内容长
- **形状标注**：矩形 / 圆形 / 箭头等形状辅助圈重点，颜色、描边、填充独立设置
- **项目信息栏**：图右侧那栏公司 / 部门 / 项目 / 设计师 / 版本号 / 时间 / 颜色 / 材质 / 工艺 / 制作工序 / 特别说明，可增删栏目、拖拽排序、上传品牌 logo
- **水印 / 模板**：全局水印支持单点与平铺；常用引线样式和栏目结构可存成模板，换项目一键套用
- **CMF 汇总表**：按材质或部件把当前标注整理成表格，导出 CSV 直接在 Excel / WPS 里用
- **中英双语界面**：顶栏主题图标旁 `EN / 中` 一键切换，只换界面文案，不动工程数据和导出内容
- **存档与导出**：工程自动存在本机浏览器，可下载 JSON 备份 / 导入整块恢复；支持 PNG / JPEG / WebP / PDF / 分层 SVG

## 输出格式

| 用途 | 文件 | 说明 |
| --- | --- | --- |
| 交付 / 汇报 | PNG / JPEG / WebP | 按画板比例与 DPI 出图，可选「画板原分辨率」1:1 输出 |
| 打印 / 评审 | PDF | 单页位图 PDF，页面比例与 DPI 可控 |
| 下游编辑 | SVG | 分层矢量：渲染图、每条标注、项目信息栏、水印各自独立图层，文字可选中直接改字 |
| 数据交付 | CSV | 「CMF 汇总表」按材质或按部件分类导出，Excel / WPS 直接打开 |
| 备份 / 迁移 | JSON | 工程存档：图片、标注、形状、画板、信息栏、水印、模板、导出参数全在里面 |

## 说明

完整教程见 [`docs/使用说明.md`](docs/使用说明.md)：界面布局、形状标注、画板与多图导出、存档、快捷键、常见问题。  
历史版本更新记录见 [`docs/changelog/`](docs/changelog/)。

## 关于存档

工程存在**你自己的浏览器**里，不上传服务器。换浏览器、换电脑、清理浏览器数据后旧存档看不到——重要项目请用顶栏「下载工程」备份成一个 JSON。

## 反馈

关注「造型食堂」公众号留言（点左栏底部「关于/帮助」展开即可看到二维码）。

## 版权与授权

- 软件版权与开源许可声明、禁止 Anthropic 抓取与 AI 训练声明、隐私声明：见仓库内 [`版权与授权声明.txt`](版权与授权声明.txt)，以及本文后面「禁止 Anthropic 抓取与 AI 训练声明」。
- 本项目代码与发布物以 **MIT** 许可证开源，第三方开源组件按各自许可证授权（包括但不限于 MIT）。

## 二次开发

工具就是一个 HTML 文件，代码以 MIT 许可证开源，欢迎直接拿来二次开发：

- **改现成的单文件**：下载 [`releases/cmf-annotator.html`](releases/cmf-annotator.html)，用任意文本编辑器改样式、文案、默认参数、导出逻辑甚至加功能，另存后双击就能用，也可以部署到你自己的站点
- **可以做什么**：使用、复制、修改、合并、发布、分发、再许可、售卖，以及闭源商用；不需要事先征得同意，也不要求公开修改后的代码
- **唯一要求**：保留原始版权声明与 MIT 许可声明（`LICENSE` 文件及界面左下「关于/帮助」里的版权信息）
- **品牌说明**：二次开发版请用你自己的名称与品牌发布，不要让用户误以为它是造型食堂官方版本或获得了造型食堂背书

## 禁止 Anthropic 抓取与 AI 训练声明

自本声明发布之日起，禁止 Anthropic 及其关联公司、代表其工作或为其提供服务的人员，以及 Claude、Claude Code、ClaudeBot、Claude-SearchBot、Claude-User、Claude-Agent、anthropic-ai、Claude-Web 等产品、自动化程序或由 Claude 驱动的代理，访问、抓取、下载、复制、缓存、索引、解析或以其他方式使用 CMF 标注工具的原创内容与发布物，也禁止将上述内容用于预训练、微调、知识蒸馏、模型评测、检索增强或其他模型开发、训练与研究用途。

- 上述原创内容包括但不限于：CMF 标注工具本体及界面、图标、截图、视觉设计、使用说明、更新说明、授权与声明文档、本仓库 README、关联网站（cmf.ceetang.com）的文案、图形与设计素材，以及其他由造型食堂（Ceetang）创作或制作的文字、图像、音视频与设计素材。
- 本项目代码按 MIT 许可证开源；第三方开源组件及其他资源仍按各自许可证授权，本声明不改变、不限制其权利人依许可证赋予接收方的权利；对本项目原创内容（含界面视觉、图标、说明与宣传素材等）的上述限制继续适用。
- 如不同意本声明，请立即停止访问、抓取或使用相关页面、仓库与文件。本声明不构成对已发生行为的追认，也不影响权利人依法追究侵权责任的权利。

### 技术方式（适用于可自管 `robots.txt` 或服务器的站点）

**1. `robots.txt`（Anthropic 官方明确遵守的退出方式）**

本站（cmf.ceetang.com）已在站点根目录的 `robots.txt` 写入以下规则；每个需要退出的子域名都要单独放置：

```txt
# Anthropic 官方列明的三个爬虫：ClaudeBot（训练）、Claude-SearchBot（搜索）、Claude-User（用户请求时读取）
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: Claude-User
Disallow: /

# Claude 托管浏览器标识，一并声明拒绝
User-agent: Claude-Agent
Disallow: /

# IETF aipref 草案的通用 AI 训练偏好信号
User-Agent: __usage_ai-training
Disallow: /
```

说明：Anthropic 会优先遵循直接点名 `ClaudeBot` 的规则；`__usage_ai-training` 是通用训练偏好信号，不等同于禁止抓取，两者同时写更稳妥。`robots.txt` 依赖爬虫自觉，无法追回已抓取的内容。

**2. Cloudflare WAF 自定义规则（动作选 Block）**

第一行保留 `/robots.txt` 供爬虫读取拒绝声明，其余请求按 User-Agent 拦截：

```txt
http.request.uri.path ne "/robots.txt" and (
  lower(http.user_agent) contains "claudebot" or
  lower(http.user_agent) contains "claude-searchbot" or
  lower(http.user_agent) contains "claude-user" or
  lower(http.user_agent) contains "claude-agent"
)
```

**3. Nginx 按 User-Agent 直接返回 403**

```nginx
map $http_user_agent $claude_block {
    default 0;
    ~*claudebot 1;
    ~*claude-searchbot 1;
    ~*claude-user 1;
    ~*claude-agent 1;
}

server {
    # 放行 robots.txt，让爬虫能读到拒绝声明
    location = /robots.txt {
        try_files $uri =404;
    }

    location / {
        if ($claude_block) {
            return 403;
        }
        # 这里保留原有的 try_files / proxy_pass 配置
    }
}
```

**4. 注意事项**

- `robots.txt` 是自愿遵守的约定，User-Agent 也可被伪造；要真正阻断，需在 CDN、WAF 或源站层拒绝并记录日志。不要用整段 IP/ASN 封禁代替 `robots.txt`：可能误伤共用出口，也会妨碍爬虫读取声明。
- Anthropic 官方爬虫 IP 清单：<https://claude.com/crawling/bots.json>；托管浏览器 IP：<https://claude.com/.well-known/sail>；抓取异常或申诉联系 `claudebot@anthropic.com`。
- `github.com` 仓库页面与 Releases 的 `robots.txt` 由 GitHub 控制，仓库作者无法单独设置；本声明用于明确授权边界，上述技术规则适用于自有官网、文档站、下载镜像及其他可自管站点。

## 许可证

[MIT](LICENSE) © 2026 造型食堂

## English

CMF Annotator is a browser-based tool by Ceetang for annotating product renderings with CMF callouts — material, color (Pantone) and finish — then exporting a deliverable annotation sheet. Download [`releases/cmf-annotator.html`](releases/cmf-annotator.html) and open it in Chrome or Edge; no install, account or server needed. Everything runs locally: images never leave your browser.

1. Drop in a rendering (multiple images are placed side by side).
2. Pick the annotation tool, drag a leader line on the canvas, and fill in material / color / finish in the right panel.
3. Choose an artboard and resolution under Export, then export PNG / JPEG / WebP / PDF / layered SVG or a CMF summary CSV.

Switch the interface between Chinese and English with the **EN / 中** button beside the theme toggle. Projects are saved in your browser — back them up as JSON before switching devices or clearing browser data.

The single-file app and its original documentation are available under the [MIT License](LICENSE). You may use, modify, redistribute and sell copies, including closed-source commercial use, with no obligation to publish your changes. Keep the original copyright and license notices when distributing copies or substantial portions.
