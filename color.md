# Color 主题逻辑说明（可复刻）

目标：提供预设配色 + 自定义色板 + 刷新随机配色，并实时应用到页面。

## 1. 数据模型

一个调色板是一个普通对象：

```js
{
  name: 'Mocha',      // 显示名称
  bg: '#1e1e2e',      // 页面主背景
  surface: '#1e1e2e', // 卡片 / 玻璃层底色
  text: '#cdd6f4',    // 主文字
  muted: '#a6adc8',   // 次要文字
  border: '#45475a',  // 边框
  accent: '#a6e3a1'   // 强调色
}
```

预设只需要提供 `name / bg / accent / text`，其余三个自动派生：

```js
function mixHex(a, b, weight) {
  const ca = hexToRgb(a), cb = hexToRgb(b);
  const channel = (x, y) =>
    Math.round(x * weight + y * (1 - weight))
      .toString(16).padStart(2, '0');
  return '#' + channel(ca.r, cb.r) + channel(ca.g, cb.g) + channel(ca.b, cb.b);
}

function normalizePalette(palette) {
  const result = { ...palette };
  result.surface = result.surface || result.bg;
  result.muted = result.muted || mixHex(result.text, result.bg, 0.55);
  result.border = result.border || mixHex(result.text, result.bg, 0.22);
  return result;
}
```

`mixHex(text, bg, 0.55)` 表示 55% 文字色 + 45% 背景色，保证 muted 仍然可读；边框用 0.22，弱化但可见。

## 2. 当前预设

```js
const colorThemes = {
  frappe:     { name: 'Frappé',     bg: '#303446', accent: '#a6d189', text: '#c6d0f5' },
  macchiato:  { name: 'Macchiato',  bg: '#24273a', accent: '#c6a0f6', text: '#cad3f5' },
  mocha:      { name: 'Mocha',      bg: '#1e1e2e', accent: '#a6e3a1', text: '#cdd6f4' },
  tokyonight: { name: 'Tokyo Night', bg: '#24283b', accent: '#7dcfff', text: '#c0caf5' },
  kanagawa:   { name: 'Kanagawa',   bg: '#1f1f28', accent: '#dca561', text: '#dcd7ba' },
  gruvbox:    { name: 'Gruvbox',    bg: '#282828', accent: '#e78a4e', text: '#ddc7a1' },
  nightfox:   { name: 'Nightfox',   bg: '#192330', accent: '#719cd6', text: '#cdcecf' },
  neon:       { name: 'Neon',       bg: '#0f051d', accent: '#ffff00', text: '#e0e0e0' },
  sakura:     { name: 'Sakura',     bg: '#2e3440', accent: '#ad8eb4', text: '#f4efec' },
  latte:      { name: 'Latte',      bg: '#eff1f5', accent: '#1e66f5', text: '#4c4f69' }
};
```

## 3. 应用到页面

直接写 `document.documentElement.style` 上的 CSS 自定义属性。内联样式的优先级高于 `[data-theme="dark"]` 等选择器，所以能覆盖原有主题。

```js
const COLOR_VARS = [
  '--secondary-bg', '--main-bg', '--header-bg', '--glass-bg', '--glass-menu-bg',
  '--text-color', '--text-muted', '--border-color', '--link-color',
  '--accent', '--accent-rgb', '--track-color', '--track-buffer-color',
  '--playing-color', '--hover-bg', '--glass-border', '--button-bg',
  '--shadow-color', '--glass-shadow'
];

function applyColorPalette(rawPalette) {
  const palette = normalizePalette(rawPalette);
  const style = document.documentElement.style;
  const accent = hexToRgb(palette.accent);
  const dark = paletteIsDark(palette);

  style.setProperty('--secondary-bg', palette.bg);
  style.setProperty('--main-bg', hexToRgba(palette.surface, 0.72));
  style.setProperty('--header-bg', hexToRgba(palette.surface, 0.72));
  style.setProperty('--glass-bg', hexToRgba(palette.surface, 0.55));
  style.setProperty('--glass-menu-bg', hexToRgba(palette.surface, 0.92));

  style.setProperty('--text-color', palette.text);
  style.setProperty('--text-muted', palette.muted);
  style.setProperty('--border-color', palette.border);

  style.setProperty('--link-color', palette.accent);
  style.setProperty('--accent', palette.accent);
  style.setProperty('--accent-rgb', `${accent.r},${accent.g},${accent.b}`);
  style.setProperty('--track-color', palette.accent);
  style.setProperty('--track-buffer-color', hexToRgba(palette.accent, 0.3));
  style.setProperty('--playing-color', palette.accent);

  style.setProperty('--hover-bg', hexToRgba(palette.text, 0.08));
  style.setProperty('--glass-border', hexToRgba(palette.text, 0.08));
  style.setProperty('--button-bg', palette.border);

  style.setProperty('--shadow-color', dark ? 'rgba(0,0,0,.4)' : 'rgba(0,0,0,.08)');
  style.setProperty('--glass-shadow', dark ? '0 8px 32px rgba(0,0,0,.3)' : '0 8px 32px rgba(0,0,0,.08)');

  currentColorPalette = palette;
  localStorage.setItem(COLOR_STORAGE_KEY, JSON.stringify(palette));
  syncColorInputs();
  renderColorPresets();
}
```

要点：
- `--accent-rgb` 必须同步，否则所有 `rgba(var(--accent-rgb), ...)` 的地方不会变色。
- 半透明玻璃层用 `hexToRgba(surface, alpha)`，不要把 surface 直接写死。
- 浅色/深色决定阴影强度。

## 4. 本地持久化

两个 key：

```js
const COLOR_STORAGE_KEY = 'netdisk-color-palette'; // 完整色板 JSON
const COLOR_AUTO_KEY = 'netdisk-color-auto';        // '1' 表示开启随机
```

初始化优先级：**Auto > 上次保存的色板 > 默认主题**。

```js
(function initColorPalette() {
  if (localStorage.getItem(COLOR_AUTO_KEY) === '1') {
    colorAuto = true;
    applyRandomColor();
    updateColorAutoButton();
    return;
  }

  const saved = JSON.parse(localStorage.getItem(COLOR_STORAGE_KEY) || 'null');
  if (saved && saved.bg && saved.accent) {
    applyColorPalette(saved);
    updateColorAutoButton();
    return;
  }

  renderColorPresets();
  updateColorAutoButton();
})();
```

## 5. Auto 随机模式

- 打开 Auto：写入 `COLOR_AUTO_KEY = '1'`，立即随机应用一个主题。
- 每次刷新：初始化时检测到 `'1'`，重新随机。
- 关闭 Auto：删除 key，保留当前颜色。
- Reset：清除所有内联 CSS 变量、两个 localStorage key，并关闭 Auto。

```js
function applyRandomColor() {
  const keys = Object.keys(colorThemes);
  let key = keys[Math.floor(Math.random() * keys.length)];
  // 尽量避免和当前完全一样
  if (keys.length > 1 && currentColorPalette &&
      colorThemes[key].name === currentColorPalette.name) {
    key = keys[(keys.indexOf(key) + 1) % keys.length];
  }
  applyColorPreset(key);
}

function toggleColorAuto() {
  colorAuto = !colorAuto;
  if (colorAuto) localStorage.setItem(COLOR_AUTO_KEY, '1');
  else localStorage.removeItem(COLOR_AUTO_KEY);
  if (colorAuto) applyRandomColor();
  updateColorAutoButton();
}

function resetColorPalette() {
  COLOR_VARS.forEach(name =>
    document.documentElement.style.removeProperty(name));
  colorAuto = false;
  localStorage.removeItem(COLOR_STORAGE_KEY);
  localStorage.removeItem(COLOR_AUTO_KEY);
  currentColorPalette = null;
  syncColorInputs();
  renderColorPresets();
  updateColorAutoButton();
}
```

## 6. UI 结构

弹窗 `#color-modal`：

- **Theme**：预设卡片网格，每个卡片显示 3 个色点（accent / bg / text）+ 名称。
- **Custom palette**：6 个 `<input type="color">`：Background、Surface、Text、Muted、Border、Accent。
- 底部按钮：
  - 左侧：`Reset`、`Auto`
  - 右侧：`Close`、`Apply`

关键函数：
- `openColorModal()`：同步输入框、重绘预设、更新 Auto 状态、显示弹窗。
- `applyColorPreset(key)`：应用预设。
- `applyCustomColor()`：从 6 个输入框读取值并应用。
- `syncColorInputs()`：把当前色板写回输入框。
- `renderColorPresets()`：生成预设卡片，并高亮当前主题。

## 7. 复刻注意事项

1. 其它 app 的 CSS 变量名不同，只需把 `COLOR_VARS` 和 `applyColorPalette()` 的映射改成自己的变量。
2. 一定要处理 `--accent-rgb`（或等价的 RGB 分量变量），否则半透明强调色不会跟着变。
3. 颜色派生（muted / border）能保证只给 3 个颜色也能生成完整可用的主题。
4. 内联 CSS 变量会覆盖主题选择器；Reset 时必须 `removeProperty` 才能恢复原样。
5. 如果 app 有服务端渲染，可在 `<head>` 里提前执行一段脚本读取 localStorage，避免首屏闪烁。
6. 若要跨页面共享，所有页面需使用相同的 localStorage key 和变量命名。
