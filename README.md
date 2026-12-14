# 大肥鱼 · 项目集合

一个总入口：手机 App、网页、Windows 工具、GitHub 开源项目都收在同一页。碰一碰 NFC 卡 / 扫码进这里，再挑。

**已上线：<https://lmc-123-dot.github.io/hub/>**
仓库：<https://github.com/lmc-123-DOT/hub>

- 本地预览：`index.html`
- 预览截图：`shots/android.png`、`shots/desktop.png`、`shots/desktop-full.png`
- 部署副本：`dist-hub/`（页面 + 小文件；大工具在 GitHub Release `v1`）

## 现在收了什么（19 个）

**App（6）**：DSH Go、大肥鱼工具箱、计算板、大鱼记账、托普课表、大肥鱼
**网页（4）**：个人作品集、我的相册、生日 18、语镜翻译
**工具（5）**：LK电脑遥控台、LK皮肤图鉴、粉粉大肥鱼桌宠、大肥鱼机器人、大肥鱼工具箱 电脑版
**开源（4）**：tyx 签名动画、MifareClassicTool、NapCatQQ、libnfc

小 APK / ZIP 都在 `files/`，页面里直接 `download`；DSH Go 链到单独的下载页；网页链现有 GitHub Pages；
开源项目链 GitHub，能本地下的就放 `files/`。机器人的压缩包已剔除 `data/` 和个人 `config.json`，是无个人数据版。

**链接**：GitHub、Gitee、DSH Go 官网、DSH-TUI、语镜、个人作品集。

## 设计

暖白纸感背景 + 3 列网格。App / 网页用真实截图封面；工具用暖色图标卡；开源项目用深色 GitHub 卡。

- 封面：`covers/`（普通 800×500，大卡 1200×675）
- 原始截图：`raw/`
- 换封面：改 `tools/cover-shot.mjs` 的地址，跑 `node tools/cover-shot.mjs`，
  再跑 `python tools/make-covers.py`
- 大卡关键视觉：`covers-src/dshgo.html`

## 加一个项目

打开 `index.html`，改底部的 `PROJECTS` 数组：

```js
// App / 网页：用截图封面
{
  id: 'xxx', name: '项目名', type: 'app', // app | web
  desc: '一句话介绍', tags: ['标签1', '标签2'], size: '0.8 MB',
  cover: 'covers/xxx.png',
  url: 'files/xxx.apk', cta: '下载 APK', download: true
}

// 工具：图标卡
{
  id: 'xxx', name: '工具名', type: 'tool', size: '5 MB',
  desc: '一句话介绍', tags: ['工具'], glyph: 'T', tint: '#c9a227',
  url: 'files/xxx.zip', cta: '下载 ZIP', download: true
}

// 开源：深色 GitHub 卡
{
  id: 'xxx', name: 'Repo', type: 'oss', size: 'GitHub', repo: 'owner/repo',
  desc: '一句话介绍', tags: ['开源'],
  url: 'https://github.com/owner/repo', cta: 'GitHub', external: true
}
```

- `featured: true` 会变成顶部大卡（现在只有 DSH Go）。
- 备用入口用 `alt` / `altLabel`，例如「在线体验」「下载 APK」「网页版」。

## 发布

已经发布在 GitHub Pages：`https://lmc-123-dot.github.io/hub/`。

- 页面、封面、小 APK / 小 ZIP 在仓库里；
- 大工具（LK 43MB、图鉴 36MB、桌宠 15MB、机器人 86MB）在 GitHub Release `v1`：
  `https://github.com/lmc-123-DOT/hub/releases/download/v1/<文件名>`
- 机器人是无个人数据版（已剔除 `data/` 和个人 `config.json`）。

更新页面时改根目录 `index.html`，同步到 `dist-hub/`，再上传 `index.html` 和改动的文件。
GitHub 的 git 推送在这台机器上不稳定时，可以用网页上传或 Contents API。
