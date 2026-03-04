# Personal Portfolio Website

## 專案概述
這是一個使用 Glassmorphism 設計風格建立的個人網頁，專為 GitHub Pages 部署而設計。

## 功能特色

### 核心功能
- **動態使用者名稱顯示**：顯示使用者名稱「Chien-I」
- **即時時鐘**：顯示當前日期與時間，每秒自動更新
- **響應式設計**：支援桌面、平板、手機等多種裝置
- **滾動動畫**：區塊進入視野時觸發淡入動畫

### 頁面區塊
1. **Header（頁首）**
   - 使用者名稱（漸層文字效果）
   - 個人標語
   - 即時時鐘顯示

2. **About Me（關於我）**
   - 個人簡介
   - 領域專長說明

3. **Skills（技能）**
   - Machine Learning
   - Programming Languages
   - Frameworks & Libraries
   - Development Tools

4. **Projects（專案）**
   - Deep Q-Network (DQN)
   - Policy Gradient Methods
   - Portfolio Website

5. **Footer（頁尾）**
   - 版權資訊
   - 最後更新日期

## 技術實作

### Web Development
- **Main Interface (index.html)**：建立單頁佈局，包含動態問候、時間顯示及專業區塊（About, Skills, Projects）
- **Styling (style.css)**：實作 Glassmorphism 設計系統，使用 CSS 變數、平滑漸層與微動畫
- **Dynamic Features**：JavaScript 處理即時時鐘更新與響應式互動

### 設計特點

#### Glassmorphism 效果
- 半透明背景（`backdrop-filter: blur(10px)`）
- 玻璃質感邊框
- 柔和陰影效果
- 模糊背景

#### CSS 變數系統
```css
--primary-color: #667eea
--secondary-color: #764ba2
--accent-color: #f093fb
--glass-bg: rgba(255, 255, 255, 0.1)
```

#### 動畫效果
- `slideDown`：頁首下滑進入動畫
- `glow`：名稱文字發光效果
- `fade-in`：區塊滾動淡入動畫
- Hover 效果：卡片懸停時上浮、放大

### JavaScript 功能

1. **即時時鐘更新**
   - 使用 `setInterval` 每秒更新
   - 格式化為「年/月/日 時:分:秒」

2. **滾動觀察器**
   - Intersection Observer API
   - 監測區塊進入視野
   - 觸發淡入動畫

3. **最後更新日期**
   - 自動顯示當前日期
   - 顯示於頁尾

## 檔案結構
```
.
├── index.html          # 核心結構與內容
├── style.css           # 視覺設計與動畫
└── README.md          # 專案文件
```

## 部署方式

### GitHub Pages 部署步驟
1. 將專案推送至 GitHub repository
2. 進入 Repository Settings
3. 找到 Pages 區塊
4. Source 選擇 `main` 分支
5. 保存後等待部署完成
6. 訪問 `https://[username].github.io/[repository-name]`

### 本地預覽
直接用瀏覽器開啟 `index.html` 即可預覽

## 瀏覽器支援
- Chrome/Edge（推薦）
- Firefox
- Safari
- Opera

## 客製化建議

### 修改個人資訊
編輯 [index.html](index.html)：
- 第 12 行：修改名稱
- 第 13 行：修改標語
- 第 19-23 行：修改 About 內容
- 第 28-49 行：修改 Skills 內容
- 第 54-73 行：修改 Projects 內容

### 調整配色
編輯 [style.css](style.css) 的 CSS 變數（第 2-11 行）

### 新增區塊
複製 section 結構並修改內容

## 技術棧
- HTML5
- CSS3（Flexbox, Grid, Animations）
- Vanilla JavaScript（ES6+）
- Intersection Observer API

## 授權
MIT License

---

**Created by Chien-I | 2026**

---

## Chat History

```
User: 請幫我設定以下專案，我會將其用於 github 的個人網頁。
web 上應該會顯示我的使用者名稱「Chien-I」以及目前時間，若有其餘資訊也可補充。
寫完後記得在 README.md 記錄你做了甚麼
Web Development
Main Interface (index.html): Built a sleek, single-page layout featuring a dynamic greeting, current time display, and professional sections (About, Skills, Projects).
Styling (style.css): Implemented a "Glassmorphism" design system using CSS variables, smooth gradients, and micro-animations for a premium look and feel.
Dynamic Features: Added JavaScript to handle real-time clock updates and responsive interactions.

File Structure
index.html: Core structure and content.
style.css: Visual design and animations.
README.md: This project documentation.

GitHub Copilot: 我來幫你設定這個 GitHub 個人網頁專案。

Read [](file:///c%3A/Users/alen9/OneDrive/Documents/NCHU/114-2/%E6%B7%B1%E5%BA%A6%E5%BC%B7%E5%8C%96%E5%AD%B8%E7%BF%92)

Created 3 todos

Created [](file:///c%3A/Users/alen9/OneDrive/Documents/NCHU/114-2/%E6%B7%B1%E5%BA%A6%E5%BC%B7%E5%8C%96%E5%AD%B8%E7%BF%92/index.html)

Starting: *創建 style.css 樣式檔* (2/3)

Created [](file:///c%3A/Users/alen9/OneDrive/Documents/NCHU/114-2/%E6%B7%B1%E5%BA%A6%E5%BC%B7%E5%8C%96%E5%AD%B8%E7%BF%92/style.css)

Starting: *撰寫 README.md 文檔* (3/3)

Created [](file:///c%3A/Users/alen9/OneDrive/Documents/NCHU/114-2/%E6%B7%B1%E5%BA%A6%E5%BC%B7%E5%8C%96%E5%AD%B8%E7%BF%92/README.md)

Completed: *撰寫 README.md 文檔* (3/3)

專案設定完成。已建立三個檔案：

### 已建立
- [index.html](c:\Users\alen9\OneDrive\Documents\NCHU\114-2\深度強化學習\index.html)：單頁佈局，包含 Header（Chien-I + 即時時鐘）、About、Skills、Projects、Footer 區塊
- [style.css](c:\Users\alen9\OneDrive\Documents\NCHU\114-2\深度強化學習\style.css)：Glassmorphism 設計風格，CSS 變數系統、漸層背景、hover 動畫、響應式設計
- [README.md](c:\Users\alen9\OneDrive\Documents\NCHU\114-2\深度強化學習\README.md)：完整專案文件

### 核心功能
- 顯示使用者名稱「Chien-I」（漸層文字 + 發光動畫）
- 即時時鐘（每秒更新，格式：年/月/日 時:分:秒）
- 滾動淡入動畫（Intersection Observer）
- 卡片懸停效果（上浮 + 放大 + 光澤掃過）
- 響應式設計（桌面/平板/手機）

直接用瀏覽器開啟 [index.html](c:\Users\alen9\OneDrive\Documents\NCHU\114-2\深度強化學習\index.html) 即可預覽。部署至 GitHub Pages 時，將此專案推送至 repository 並在 Settings > Pages 啟用即可。

Made changes.
```
