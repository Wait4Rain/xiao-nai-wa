# 🐸 小奶娃 · Xiao Nai Wa

## [🐸 直接领养小奶娃](https://chatgpt.com/s/sharepet_6b2a3156cbb08191ae1e0542d4e0b848)

打开上方链接，在支持宠物的 ChatGPT 账号中确认领养，就能把这只小奶娃添加到自己的宠物列表。选中它即可使用，无需下载文件或重新绘制。

**[下载 Codex 原版安装包（ZIP）](https://github.com/Wait4Rain/xiao-nai-wa/raw/refs/heads/main/xiao-nai-wa-codex.zip)**　·　[下载 ChatGPT 网页版宠物图](https://github.com/Wait4Rain/xiao-nai-wa/raw/refs/heads/main/web-pet.png)　·　[看完整动画](all.gif)

小奶娃是一只戴着浅绿青蛙帽的桌面宠物。它跑起来时两脚腾空，等你回应时又把小手拢在圆肚皮前，歪着脑袋看你。仔细看，帽子上的那双眼睛比它自己还精神。

| 打个招呼 | 原地蹦一下 | 看看你在哪儿 |
| :---: | :---: | :---: |
| ![挥手](wave.gif) | ![起跳和落地](jump-loop.gif) | ![新版的十六方向转头动画](look-loop.gif) |

## 安装到支持本地宠物的 Codex

1. 下载上方的**原版安装包**并解压。找到里面同时装有 `pet.json` 和 `spritesheet.png` 的 `xiao-nai-wa` 文件夹。
2. 在 Mac 的 Finder 按 **⌘ ⇧ G**，输入 `~/.codex/`。把整个 `xiao-nai-wa` 文件夹放进 `pets` 目录。没有 `pets` 就新建一个。如果设置过 `CODEX_HOME`，请使用该目录下的 `pets`。
3. 在桌面端打开「设置 → 宠物」，刷新后选择「小奶娃」。输入 `/pet` 可以切换显示。

如果列表里找不到它，先检查路径是否为 `~/.codex/pets/xiao-nai-wa/pet.json`。如果客户端不读取本地宠物包，请使用页面顶部的领养链接。

## 在 ChatGPT 中使用

在支持宠物上传的网页版，打开「设置 → 个性化 → 宠物 → 选择宠物 → 上传宠物」，选择 [网页版 PNG](web-pet.png) 的原始文件即可。详见 [官方宠物指南](https://learn.chatgpt.com/docs/pets#upload-a-custom-pet)。

**版本区别**　原版 ZIP 和网页版 PNG 包含 9 组动作。支持 v2 的客户端可使用 [新版完整 PNG](spritesheet.png)，额外包含 16 个转头方向。两版动作都已制作完成，无需重新生成。
