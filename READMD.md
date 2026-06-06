# 🎨 My VSCode Theme Config

A collection of VSCode configurations to make your editor **beautiful, colorful, and more readable**. If you're tired of the default look, this guide will help you transform VSCode into something truly personal.

![preview screenshot](image.png)

> ⚠️ **Before you start**: These configs involve custom CSS injection and background images. If you're not comfortable modifying editor files, you can still use the simpler parts (One Dark Pro theme, icons, and highlight rules).

---

## 📦 Extensions You Need

Install these extensions from the VSCode marketplace first:

| # | Extension | Why you need it |
|---|-----------|----------------|
| 1 | [background](https://marketplace.visualstudio.com/items?itemName=shalldie.background) | Adds a background image behind your code |
| 2 | [Custom CSS and JS Loader](https://marketplace.visualstudio.com/items?itemName=be5invis.vscode-custom-css) | Loads custom CSS to change VSCode's appearance beyond what settings allow |
| 3 | [vscode-highlight-text](https://marketplace.visualstudio.com/items?itemName=simonhe.vscode-highlight-text) | Adds custom syntax highlighting colors and icons |
| 4 | [One Dark Pro](https://marketplace.visualstudio.com/items?itemName=zhuangtongfa.Material-theme) | The color theme (pick "One Dark Pro" after installing) |
| 5 | [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons) | Better file/folder icons in the explorer |

---

## ⚙️ Configuration Steps

### 1. Background Image

This extension puts an image behind your code editor. Great for personalizing your workspace.

**How to set up:**
1. Open VSCode
2. Go to **Extensions** (`Ctrl+Shift+X`)
3. Find the **background** extension → click the ⚙️ **Settings** icon
4. Copy the settings below into your `settings.json`

![Setting screenshot](image.png)

```json
"background.enabled": true,
"background.fullscreen": {
  "images": [
    "to-your-path/your-image-name.jpg"  // 👈 change this to your image file path
  ],
  "opacity": 0.06,       // 0 = invisible, 1 = fully visible. 0.06 is very subtle
  "size": "cover",       // fills the whole window
  "position": "center",  // centers the image
  "interval": 0,         // no slideshow
  "random": false
}
```

> 💡 **Tip for image path**: Use an absolute path like `C:/Users/You/Pictures/wallpaper.jpg` (Windows) or `/home/you/Pictures/wallpaper.jpg` (Linux/Mac). Relative paths usually won't work.

---

### 2. Custom CSS & JS Loader

This extension lets VSCode load your own CSS file, so you can style things that can't normally be changed — like the welcome screen, tab labels, and title bar.

**Step 1:** Add this to `settings.json`:

```json
"vscode_custom_css.imports": [
  "to-your-path/vscodecustom.css"  // 👈 change this to where you save the CSS file
]
```

**Step 2:** Create a file called `vscodecustom.css` anywhere you like, then copy the CSS below into it.

> ⚠️ **Important for Windows**: After adding the CSS imports setting, VSCode may show a warning saying it's "corrupted". This is normal — it's just VSCode being cautious about custom CSS. Click **"Don't show again"** to dismiss it.

#### 🎨 vscodecustom.css

```css
/* Hide the welcome/startup watermark ("Get Started" overlay) */
.editor-group-watermark,
.editor-group-watermark .watermark-container,
.editor-group-watermark .letterpress,
.editor-group-watermark .shortcuts,
.editor-group-watermark .watermark-box {
  display: none !important;
  visibility: hidden !important;
  opacity: 0 !important;
}

/* Active tab label — gradient text effect (cyan → pink) */
.tab.active .label-name {
  background: linear-gradient(135deg, #81ffef 10%, #f067b4 100%) text;
  color: transparent !important;
}

/* Selected item in sidebar/explorer — gradient text (pink → cyan) */
.monaco-list-row.selected .label-name {
  background: linear-gradient(to right, rgb(239, 50, 217), rgb(137, 255, 253)) text;
  color: transparent !important;
}

/* Title bar — layout for custom icons/avatars */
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

/* Accessibility: disable animations for users who prefer reduced motion */
@media (prefers-reduced-motion) {
  path {
    animation: none !important;
    stroke-dasharray: unset !important;
  }
}

/* ── SVG signature animation ── */
/* Draws SVG paths like a signature, then reverses. Great for a custom splash. */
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
  /* Moving back */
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

### 3. vscode-highlight-text (Syntax Highlighting Rules)

This extension adds **extra colors, gradients, and emoji icons** to your code. It makes it easier to spot things like Vue directives, imports, types, and comments at a glance.

Add the following to your `settings.json`:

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
      /* ── type / interface keywords — gradient purple ── */
      "#fae88e": {
        "match": [
          "^\\s*(?:export)?\\s*(type)\\s+",
          "^\\s*(?:export)?\\s*(interface)\\s+"
        ],
        "color": "transparent",
        "background": "linear-gradient( 135deg, #3B2667 10%, #BC78EC 100%) text;"
      },
      /* ── function declarations — multi-color gradient ── */
      "#d798da": {
        "match": ["(?:=|^)(export|export default)?\\s*(function) +(\\w*)"],
        "matchCss": [
          { "color": "transparent", "background": "linear-gradient( 135deg, #3B2667 10%, #BC78EC 100%) text;" },
          { "color": "transparent", "background": "linear-gradient( 135deg, #81FFEF 10%, #F067B4 100%) text;" },
          { "color": "transparent", "background": " linear-gradient( 135deg, #FFD26F 10%, #3677FF 100%) text;", "borderRadius": "8px" }
        ]
      },
      /* ── import from external packages ── */
      "#d9ceff": {
        "match": [["^\\s*import\\s.*\\sfrom (['\"][^\\.~'\"][^\"']+['\"])", "gm"]]
      },
      /* ── import from local files (./ or ~/) ── */
      "#c7fff9": {
        "match": ["^\\s*import\\s.*\\sfrom (['\"][\\.~/][^\"']+['\"])"]
      },
      /* ── bare imports (import 'something') ── */
      "#cfe9c9": {
        "match": ["^\\s*import\\s+(['\"][^\"']+['\"])"]
      },
      /* ── Vue directives with emoji markers ── */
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
      /* ── Vue SFC block tags ── */
      "#174e3a": ["<(template)[^>]*>", "</(template)>"],
      "#4d4c87": ["<(script)[^>]*>", "</(script)>"],
      "#724485": ["<(style)[^>]*>", "</(style)>"],
      /* ── id / key with emoji markers ── */
      "id": {
        "match": ["\\s+(id)="],
        "before": { "contentText": "🆔" }
      },
      "key": {
        "match": ["\\s+(key)="],
        "before": { "contentText": "🫧" }
      },
      /* ── special comments ── */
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
      /* ── Markdown links — different colors for text, brackets, URL ── */
      "#49baff": {
        "match": ["(\\[)([^\\]]*)(\\])\\s*\\(([^)]*)\\)"],
        "colors": ["#b5e3ff", "#0777ff", "#b5e3ff", "#43e599"]
      },
      /* ── heading colors ── */
      "#9f75ff": { "match": ["^# .*"] },
      "#bea6ff": { "match": ["^## .*"] },
      "#d9ceff": { "match": ["^### .*"] },
      /* ── inline code ── */
      "#8fffe3": {
        "match": ["[^`]?\\`([^`]*)\\`"],
        "ignoreReg": ["```([^`])+```"]
      },
      /* ── bold/italic ── */
      "#b0ffcc": {
        "match": ["\\*+([^\\*]*)\\*+"]
      },
      /* ── URLs in quotes ── */
      "#0065fb": {
        "match": ["\"(?:http|\\.?/)[^\"]*\""]
      },
      /* ── HTML attributes in markdown ── */
      "#111": {
        "match": ["\\s+([a-zA-Z]+)(=)\"([^\"]*)\""],
        "colors": ["#b5e3ff", "#145b57", "#51a6bf", "#43e599"]
      },
      /* ── HTML tags ── */
      "#ffbe6c": {
        "match": ["^\\s*<([a-zA-Z]+)\\s+", "</([a-zA-Z]+)>"]
      },
      /* ── list items ── */
      "#e48d85": {
        "match": ["^\\s*\\-\\s+(.*)"]
      },
      /* ── regular text ── */
      "#fef1f8": {
        "match": ["[a-zA-z]+"],
        "ignoreReg": ["```([^`])+```"]
      },
      /* ── numbers ── */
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

### 4. Apply the Theme

1. Press `Ctrl+Shift+P` to open the command palette
2. Search for **"One Dark Pro"** and select it as your color theme
3. Go to **File > Preferences > File Icon Theme** and choose **"vscode-icons"**

---

### 5. Complete Settings Reference

For my full `settings.json` with all configurations combined, see:

👉 [.vscode/settings.json](.vscode/settings.json)

---

## ❓ Troubleshooting

| Problem | Solution |
|---------|----------|
| Background image not showing | Check your image path is absolute. Try a `.jpg` or `.png` file. |
| Custom CSS not loading | Make sure the `vscodecustom.css` file path in `vscode_custom_css.imports` is correct (absolute path). |
| VSCode says "corrupted" | This is expected with custom CSS loader. Click "Don't show again". |
| Highlight rules not working | Reload VSCode (`Ctrl+Shift+P` → "Developer: Reload Window"). |
| Gradient text not showing | Make sure you're using a dark theme that supports it (One Dark Pro works). |

---

## 🐣 Tips for Beginners

- **Don't copy everything at once.** Start with the theme and icons (steps 4), then add background, then highlight rules — one at a time. This way if something breaks, you know what caused it.
- **Make backups.** Before editing `settings.json`, you can copy its contents somewhere safe.
- **VSCode updates may reset things.** Custom CSS loader sometimes stops working after a VSCode update — just re-run the "Enable Custom CSS and JS" command.
- **Tweak colors freely.** The highlight colors are my personal taste. Change the hex codes (`#ff0000`, etc.) to whatever you like!
