# 🎨 VSCode 主题美化配置

一套 VSCode 配置方案，让你的编辑器**更漂亮、色彩更丰富、代码更易读**。如果你看腻了默认界面，这份指南可以帮你把 VSCode 变成真正属于你自己的开发环境。

> ⚠️ **开始之前**：部分配置涉及自定义 CSS 注入和背景图片。如果你不想动编辑器核心文件，也可以只使用简单部分（One Dark Pro 主题、图标和语法高亮规则）。

---

## 📦 需要安装的插件

先从 VSCode 扩展市场安装这些插件：

| 序号 | 插件 | 作用 |
|------|------|------|
| 1 | [background](https://marketplace.visualstudio.com/items?itemName=shalldie.background) | 在代码后面添加背景图片 |
| 2 | [Custom CSS and JS Loader](https://marketplace.visualstudio.com/items?itemName=be5invis.vscode-custom-css) | 加载自定义 CSS，突破 VSCode 默认样式限制 |
| 3 | [vscode-highlight-text](https://marketplace.visualstudio.com/items?itemName=simonhe.vscode-highlight-text) | 自定义语法高亮颜色和图标 |
| 4 | [One Dark Pro](https://marketplace.visualstudio.com/items?itemName=zhuangtongfa.Material-theme) | 颜色主题（安装后选择 "One Dark Pro"） |
| 5 | [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons) | 文件资源管理器中更好看的图标 |

---

## ⚙️ 配置步骤

### 1. 背景图片

这个插件可以在代码编辑器后面显示一张背景图，让你的工作区更有个人风格。

**设置方法：**
1. 打开 VSCode
2. 进入 **扩展** (`Ctrl+Shift+X`)
3. 找到 **background** 插件 → 点击 ⚙️ **设置** 图标
4. 把下面的配置复制到你的 `settings.json` 中

![设置截图](image.png)

![alt text](image-2.png)

```json
"background.enabled": true,
"background.fullscreen": {
  "images": [
    "to-your-path/your-image-name.jpg"  // 👈 改成你自己的图片路径
  ],
  "opacity": 0.06,       // 0=完全透明, 1=完全不透明。0.06 是很淡的效果
  "size": "cover",       // 铺满整个窗口
  "position": "center",  // 图片居中
  "interval": 0,         // 不轮播
  "random": false
}
```

> 💡 **图片路径提示**：建议使用绝对路径，例如 `C:/Users/你的名字/Pictures/wallpaper.jpg`（Windows）或 `/home/你的名字/Pictures/wallpaper.jpg`（Linux/Mac）。相对路径通常不生效。

---

### 2. Custom CSS & JS Loader（自定义样式加载器）

这个插件让 VSCode 加载你自己写的 CSS 文件，从而修改那些普通设置无法改变的界面样式——比如欢迎页、标签栏、标题栏等。
![alt text](image-1.png)
![alt text](image-3.png)
**第 1 步：** 在 `settings.json` 中添加以下配置：

```json
"vscode_custom_css.imports": [
  "to-your-path/vscodecustom.css"  // 👈 改成你保存 CSS 文件的位置
]
```

**第 2 步：** 创建一个名为 `vscodecustom.css` 的文件（放在任何你喜欢的目录），然后把下面的 CSS 代码复制进去。

> ⚠️ **Windows 用户注意**：添加 CSS 导入设置后，VSCode 可能会弹出提示说它"已损坏"。这**是正常的**——只是 VSCode 在提醒你使用了自定义 CSS。点击 **"不再提示"** 即可。

#### 🎨 vscodecustom.css

```css
/* 隐藏欢迎页的"开始"水印 */
.editor-group-watermark,
.editor-group-watermark .watermark-container,
.editor-group-watermark .letterpress,
.editor-group-watermark .shortcuts,
.editor-group-watermark .watermark-box {
  display: none !important;
  visibility: hidden !important;
  opacity: 0 !important;
}

/* 当前激活的标签页文字 — 渐变效果（青色 → 粉色） */
.tab.active .label-name {
  background: linear-gradient(135deg, #81ffef 10%, #f067b4 100%) text;
  color: transparent !important;
}

/* 侧边栏/文件列表中选中的项 — 渐变文字（粉色 → 青色） */
.monaco-list-row.selected .label-name {
  background: linear-gradient(to right, rgb(239, 50, 217), rgb(137, 255, 253)) text;
  color: transparent !important;
}

/* 标题栏 — 自定义图标/头像的布局 */
.monaco-workbench
  .part.titlebar
  > .titlebar-container
  .action-toolbar-container
  .monaco-action-bar {
  display: flex;
  align-items: center;
  gap: 10px;
}

.monaco-workbench
  .part.titlebar
  > .titlebar-container
  .action-toolbar-container
  .monaco-action-bar
  .simon-avatar {
  display: block;
  width: 24px;
  height: 24px;
  border-radius: 100%;
  transition: transform 0.3s ease;
  cursor: pointer;
}

/* 无障碍：对偏好减少动效的用户禁用动画 */
@media (prefers-reduced-motion) {
  path {
    animation: none !important;
    stroke-dasharray: unset !important;
  }
}

/* ── SVG 签名动画 ── */
/* 像写字一样画出 SVG 路径，再反向擦除。适合做个性化启动效果。 */
@keyframes grow {
  0% {
    stroke-dashoffset: 1px;
    stroke-dasharray: 0 500px;
  }
  10% {
    opacity: 1;
  }
  40% {
    stroke-dasharray: 500px 0;
  }
  85% {
    stroke-dasharray: 500px 0;
  }
  95%,
  to {
    stroke-dasharray: 0 500px;
    opacity: 1;
  }
}

#signature path {
  stroke-dashoffset: 1px;
  stroke-dasharray: 500px 0;
  animation: grow 15s ease forwards infinite;
  transform-origin: center;
  stroke: url(#gradient);
  opacity: 0;
}
#signature #path1 { animation-delay: 1s; }
#signature #path2 { animation-delay: 2.5s; }
#signature #path3 { animation-delay: 4s; }
#signature #path4 { animation-delay: 5.5s; }
#signature #path5 { animation-delay: 7s; }
```

---

### 3. vscode-highlight-text（语法高亮规则）

这个插件给你的代码增加**额外的颜色、渐变效果和 emoji 图标**。让你一眼就能认出 Vue 指令、import 语句、类型定义和注释。

![alt text](image-4.png)
![alt text](image-5.png)
把下面的配置添加到 `settings.json` 中：

```json
"vscode-highlight-text.rules": {
  "vue|react|typescript": {
    "light": {
      "purple": {
        "match": ["v-if", "v-else-if", "v-else"],
        "before": {
          "contentText": "✨"
        }
      },
      "#B392F0": ["v-for"],
      "#FFC83D": [
        "<template\\s+(\\#[^\\s\\/>=]+)",
        "\\s+(v-bind)",
        "\\s+(v-once)",
        "\\s+(v-on)",
        "\\s+(v-slot:[^>\\s\\/>]+)",
        "\\s+(v-html)",
        "\\s+(v-text)"
      ],
      "rgb(99, 102, 241)": [":(is)="],
      "rgb(110,231,183)": [
        "(defineProps)[<\\(]",
        "(defineOptions)[<\\(]",
        "(defineEmits)[<\\(]",
        "(defineExpose)[<\\(]"
      ]
    },
    "dark": {
      /* ── type / interface 关键字 — 紫色渐变 ── */
      "#fae88e": {
        "match": [
          "^\\s*(?:export)?\\s*(type)\\s+",
          "^\\s*(?:export)?\\s*(interface)\\s+"
        ],
        "color": "transparent",
        "background": "linear-gradient( 135deg, #3B2667 10%, #BC78EC 100%) text;"
      },
      /* ── function 声明 — 多彩渐变 ── */
      "#d798da": {
        "match": ["(?:=|^)(export|export default)?\\s*(function) +(\\w*)"],
        "matchCss": [
          { "color": "transparent", "background": "linear-gradient( 135deg, #3B2667 10%, #BC78EC 100%) text;" },
          { "color": "transparent", "background": "linear-gradient( 135deg, #81FFEF 10%, #F067B4 100%) text;" },
          { "color": "transparent", "background": " linear-gradient( 135deg, #FFD26F 10%, #3677FF 100%) text;", "borderRadius": "8px" }
        ]
      },
      /* ── 从外部包 import ── */
      "#d9ceff": {
        "match": [["^\\s*import\\s.*\\sfrom (['\"][^\\.~'\"][^\"']+['\"])", "gm"]]
      },
      /* ── 从本地文件 import（./ 或 ~/） ── */
      "#c7fff9": {
        "match": ["^\\s*import\\s.*\\sfrom (['\"][\\.~/][^\"']+['\"])"]
      },
      /* ── 裸 import（import 'something'） ── */
      "#cfe9c9": {
        "match": ["^\\s*import\\s+(['\"][^\"']+['\"])"]
      },
      /* ── Vue 指令 + emoji 标记 ── */
      "purple": {
        "match": ["\\s(v-else-if)=", "\\s(v-if)=", "\\s(v-else)\\s"],
        "before": { "contentText": "✨" },
        "color": "transparent",
        "background": " linear-gradient( 135deg, #FDD819 10%, #E80505 100%) text;"
      },
      "#B392F0": {
        "match": ["\\s+(v-for)="],
        "color": "transparent",
        "background": " linear-gradient( 135deg, #FFF886 10%, #F072B6 100%) text;"
      },
      "#FFC83D": [
        "<template\\s+(\\#[^\\s\\/>=]+)",
        "\\s+(v-bind)",
        "\\s+(v-once)",
        "\\s+(v-on)",
        "(v-slot:[^>\\s\\/>]+)",
        "\\s+(v-html)",
        "\\s+(v-text)"
      ],
      "rgb(99, 102, 241)": {
        "match": ["(:is)="],
        "ignoreReg": ["`[^`]*`"]
      },
      "#8589cf": [
        "(defineProps)[<\\(]",
        "(defineOptions)[<\\(]",
        "(defineEmits)[<\\(]",
        "(defineExpose)[<\\(]"
      ],
      /* ── Vue 单文件组件块标签 ── */
      "#174e3a": ["<(template)[^>]*>", "</(template)>"],
      "#4d4c87": ["<(script)[^>]*>", "</(script)>"],
      "#724485": ["<(style)[^>]*>", "</(style)>"],
      /* ── id / key + emoji 标记 ── */
      "id": {
        "match": ["\\s+(id)="],
        "before": { "contentText": "🆔" }
      },
      "key": {
        "match": ["\\s+(key)="],
        "before": { "contentText": "🫧" }
      },
      /* ── 特殊注释 ── */
      "#f08b47": ["// TODO:.*"],
      "#c41f0a": ["// IMPORTANT:.*"],
      "#6c09ce": ["<script.*lang=\"(\\w+)\">"],
      "#10b2ca": {
        "match": ["^\\s*//\\s*([0-9]+[.)、])"]
      },
      "#a58e92": {
        "match": ["^\\s*//([^\\u4e00-\\u9fa5\\n]*([\\u4e00-\\u9fa5]+))"]
      },
      "#6d6d6d": {
        "match": ["(<!--[\\s\\S]*?-->)", "^\\s*(//[^\\n]*)"]
      }
    }
  },
  "markdown": {
    "light": {
      "#49baff": { "match": ["^# .*"] },
      "#b5e3ff": { "match": ["^## .*"] },
      "#edf8ff": { "match": ["^### .*"] }
    },
    "dark": {
      /* ── Markdown 链接 — 括号、文本、URL 分色 ── */
      "#49baff": {
        "match": ["(\\[)([^\\]]*)(\\])\\s*\\(([^)]*)\\)"],
        "colors": ["#b5e3ff", "#0777ff", "#b5e3ff", "#43e599"]
      },
      /* ── 标题颜色 ── */
      "#9f75ff": { "match": ["^# .*"] },
      "#bea6ff": { "match": ["^## .*"] },
      "#d9ceff": { "match": ["^### .*"] },
      /* ── 行内代码 ── */
      "#8fffe3": {
        "match": ["[^`]?\\`([^`]*)\\`"],
        "ignoreReg": ["```([^`])+```"]
      },
      /* ── 粗体/斜体 ── */
      "#b0ffcc": {
        "match": ["\\*+([^\\*]*)\\*+"]
      },
      /* ── 引号中的 URL ── */
      "#0065fb": {
        "match": ["\"(?:http|\\.?/)[^\"]*\""]
      },
      /* ── Markdown 中的 HTML 属性 ── */
      "#111": {
        "match": ["\\s+([a-zA-Z]+)(=)\"([^\"]*)\""],
        "colors": ["#b5e3ff", "#145b57", "#51a6bf", "#43e599"]
      },
      /* ── HTML 标签 ── */
      "#ffbe6c": {
        "match": ["^\\s*<([a-zA-Z]+)\\s+", "</([a-zA-Z]+)>"]
      },
      /* ── 列表项 ── */
      "#e48d85": {
        "match": ["^\\s*\\-\\s+(.*)"]
      },
      /* ── 普通文本 ── */
      "#fef1f8": {
        "match": ["[a-zA-z]+"],
        "ignoreReg": ["```([^`])+```"]
      },
      /* ── 数字 ── */
      "#e5e8ff": {
        "match": ["\\d+"],
        "ignoreReg": ["```([^`])+```"]
      }
    }
  },
  "plaintext": {
    "dark": {
      "red": ["nihao"]
    }
  }
}
```

---

### 4. 应用主题

1. 按 `Ctrl+Shift+P` 打开命令面板
2. 搜索 **"One Dark Pro"** 并选择它作为颜色主题
3. 打开 **文件 > 首选项 > 文件图标主题**，选择 **"vscode-icons"**

---

### 5. 完整配置参考

想看我把所有配置合并在一起的完整 `settings.json`，请看这里：

👉 [.vscode/settings.json](.vscode/settings.json)

---

## ❓ 常见问题

| 问题 | 解决方法 |
|------|---------|
| 背景图片不显示 | 检查图片路径是否使用了绝对路径。试试 `.jpg` 或 `.png` 格式。 |
| 自定义 CSS 不生效 | 确认 `vscode_custom_css.imports` 中的 `vscodecustom.css` 路径正确（必须用绝对路径）。 |
| VSCode 提示"已损坏" | 这是自定义 CSS 加载器的正常现象，点击"不再提示"即可。 |
| 高亮规则不生效 | 重启 VSCode（`Ctrl+Shift+P` → "Developer: Reload Window"）。 |
| 渐变文字不显示 | 确认你使用的是深色主题（推荐 One Dark Pro）。 |

---

## 🐣 给新手的建议

- **不要一次性全部复制。** 先从主题和图标开始（第 4 步），然后一点一点加背景、加高亮规则。这样如果出问题，你才知道是哪里引起的。
- **先备份。** 在编辑 `settings.json` 之前，先把原来的内容复制到别处保存。
- **VSCode 更新后可能需要重新操作。** 自定义 CSS 加载器在 VSCode 更新后有时会失效 —— 重新执行一遍"Enable Custom CSS and JS"命令即可。
- **颜色可以随意调整。** 高亮颜色是我个人的喜好。你可以把颜色代码（`#ff0000` 等）改成任何你喜欢的值！
