<div align="center">

# 🐟 大肥鱼桌宠

**纯 HTML · 悬浮窗接口 · 免费开源桌宠**

![Version](https://img.shields.io/badge/version-1.4.23210CN.beta-blue?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-CSS-JS-orange?style=flat-square)
![Free](https://img.shields.io/badge/OpenSource-Free-green?style=flat-square)

</div>

---

## ✨ 项目简介

大肥鱼桌宠是一个用 **纯 HTML + CSS + JavaScript** 编写的桌面小宠物。
通过 HTML 调用悬浮窗接口，把 `pet.html` 显示在桌面上，并实现拖动、点击、查询 DeepSeek 余额、切换主题、调节大小和音量等功能。

---

## 🧩 纯 HTML 原理

整个项目核心就是 HTML 页面 + 接口调用：

1. `index.html` 是控制台，负责设置和召唤。
2. `pet.html` 是桌宠界面，负责显示和互动。
3. 通过 `webcat.float.open(...)` 打开悬浮窗页面。
4. 通过 `webcat.float.post(...)` 向桌宠页面发送配置。
5. 通过 `webcat.float.update(...)` 调整悬浮窗大小。
6. 通过 `webcat.float.list()` 查询当前桌宠实例。
7. 通过 `webcat.float.closeAll()` 收回桌宠。
8. 点击事件由 `#pet-hit` 命中区识别，再通过 HTML 接口传给桌宠。

一句话：**HTML 画界面，HTML 接口控制悬浮窗。**

---

## 📦 下载

[⬇️ 下载 deepseek-app.zip](https://github.com/xiaobai772/dafeiyu.deepseek.home-pet/raw/main/deepseek-app.zip)

下载解压后即可查看完整 HTML 源码。

---

## 🎨 功能

- 桌面悬浮桌宠
- 拖动位置
- 点击互动
- 查询 DeepSeek 余额
- 8 套主题配色
- 15 档尺寸调节
- 音量调节
- 本地保存配置

---

## 🔑 接口说明

```js
// 打开桌宠悬浮窗
webcat.float.open({
  path: 'pet.html',
  width: 130,
  height: 210,
  background: 'transparent',
  draggable: true,
  hitSelector: '#pet-hit'
});

// 发送配置给桌宠
webcat.float.post(id, {
  type: 'bind',
  key: '你的 API Key',
  apiUrl: 'https://api.deepseek.com/user/balance',
  volume: 0.8,
  scale: 1
});

// 调整桌宠大小
webcat.float.update(id, {
  width: 130,
  height: 210
});

// 收回桌宠
webcat.float.closeAll();
