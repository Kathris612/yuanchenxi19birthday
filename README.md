# 袁晨曦 · 二十岁生日快乐

一个纯静态、零外部依赖的生日祝福网站。深墨蓝夜色、香槟金与灰粉玫瑰，核心是一只手绘质感的三层生日蛋糕。页面收件人为「袁晨曦」，年龄为「20」。

## 当前公网地址

<https://kathris612.github.io/yuanchenxi19birthday/>

> 说明：公网地址中的 `19` 是初始版本路径，线上页面内容现为二十岁。

站点发布在 GitHub Pages，其他电脑可直接访问，不依赖本地电脑保持开机。源码仓库：

<https://github.com/Kathris612/yuanchenxi19birthday>

## 这一版的特别设计

- **猫耳少女蛋糕顶饰**：第一张蓝白猫耳少女插画嵌入手绘金色猫耳相框，立在蛋糕最上层，并配淡蓝色光晕
- **点亮蜡烛的跳跳猫**：取自用户图二表情包的「快快乐」「撒娇」「想吃蛋糕」三只小黄帽猫，已逐只抠图并制作成透明背景跳跃动图；吹灭蜡烛后小猫退场，重新点亮它们会再次出现
- **漫画元素**：漫画网点、对话框中英文气泡、爱心星星与「CUTE!」贴纸点缀在蛋糕周围
- **吹蜡烛暗场特效**：按下「许个愿 · 吹蜡烛」后，一阵暖光扫过蛋糕，烛火熄灭、轻烟升起，整页环境光渐暗
- **3D 翻转效果**：右下角「翻转」按钮让整个蛋糕连同相框完成一次 360° 翻转，翻到侧面时会扫过一层金色光晕
- **轻微 3D 视差**：桌面端移动鼠标时，蛋糕与相框会随视角轻轻倾斜
- 点击「许个愿 · 吹蜡烛」：烛火熄灭、轻烟升起、烟花与彩纸落下
- 点击蛋糕：撒下一小簇金色星光
- 右上角「音乐」：播放 yihuik苡慧《直球 (โต๊ะริม (Melt) 心动版)》，本地 MP3 循环播放，带淡入淡出
- 响应式布局，支持手机、平板与桌面
- 尊重系统「减少动态效果」设置

## 本地预览

```bash
cd yuanchenxi19birthday
python -m http.server 8095
```

打开 <http://127.0.0.1:8095/>。

## 文件结构

```text
yuanchenxi19birthday/
├─ index.html              页面结构 + 手绘 SVG 蛋糕 + 猫耳相框
├─ 404.html                同风格 404 页面
├─ css/
│  └─ style.css            视觉、翻转动画与响应式布局
├─ js/
│  └─ main.js              星光、烟花、吹蜡烛、翻转、音乐与视差
├─ assets/
│  ├─ anime.jpg            蛋糕顶部的猫耳少女插画
│  ├─ sticker-happy.gif    「快快乐」小黄帽猫动画
│  ├─ sticker-cute.gif     「撒娇」小黄帽猫动画
│  ├─ sticker-cake.gif     「想吃蛋糕」小黄帽猫动画
│  ├─ music/
│  │  └─ zhiqu-melt.mp3    背景音乐《直球 (Melt) 心动版》
│  ├─ favicon.svg
│  └─ grain.svg
├─ og-image.png            1200 × 630 社交分享图
├─ robots.txt
├─ sitemap.xml
├─ _headers                Cloudflare Pages / Netlify 安全响应头
└─ README.md
```

## 修改名字和年龄

全局搜索 `袁晨曦`，替换成新的名字。年龄出现在：

- `index.html` 中的 `20`、`TWENTY`、`01 / 20`
- `404.html` 的标题与装饰数字
- `README.md` 与 `robots.txt` / `sitemap.xml` 中的地址

## 更换顶饰图片与小猫动画

1. 顶饰图片在 `assets/anime.jpg`，竖向肖像比例显示效果最好；在 `index.html` 中搜索 `anime.jpg` 即可找到引用位置。
2. 相框使用圆角矩形与猫耳装饰；如需调整，修改 `portraitClip` 和相框的 `rect`/猫耳 `path` 坐标。
3. 三只动画猫分别引用 `assets/sticker-happy.gif`、`assets/sticker-cute.gif`、`assets/sticker-cake.gif`；替换同名 GIF 即可换成其他动画。
4. 小猫和漫画元素由 `body.is-dimmed` 控制显隐：吹灭蜡烛时渐隐，重新点亮时出现。

三只猫的原始形象来自用户提供的第二张表情包图，已裁切、去除深色背景并合成为本地 GIF 动画，不需要运行时联网。

## 背景音乐

- 曲名：直球 (โต๊ะริม (Melt) 心动版)
- 歌手：yihuik苡慧
- 音频：`assets/music/zhiqu-melt.mp3`，时长约 3 分 36 秒，128 kbps MP3
- 播放：页面中的 `#bg-music` 音频元素，点击右上角「音乐」开始/暂停，循环播放
- 元数据参考：网易云音乐专辑《直球》<https://music.163.com/#/album?id=147941170>
- 音乐版权归原歌手、词曲作者及唱片公司所有，仅用于个人生日页

## 调整翻转动画

- 翻转时长：`css/style.css` 中 `.cake-3d.is-flipping .cake-svg` 的 `1.75s`，以及 `js/main.js` 中 `flipCake()` 的 `1820` 毫秒收尾时间。
- 翻转角度：修改 `@keyframes cakeFlip` 中的 `rotateY(...)`。
- 关闭翻转按钮：删除 `index.html` 中的 `#flip-btn`，或保留按钮但移除 `js/main.js` 中的 `flipButton.addEventListener("click", flipCake);`。

## 改祝福语与配色

在 `index.html` 中搜索：

- `二十岁，是风开始有了方向，`
- `愿你此后的每一天，`
- `愿望已被星光收好。二十岁的你，请继续发光。`

配色在 `css/style.css` 顶部的 `:root`：

```css
--ink: #090b11;          /* 背景 */
--gold: #d6b37a;         /* 金色 */
--ivory: #f7ede1;        /* 象牙白 */
--rose: #d6a39d;         /* 灰粉 */
```

## 绑定自定义域名（可选）

目前公网地址是 GitHub Pages 子路径。如之后注册了独立域名：

1. 在域名服务商处添加 CNAME：`www` → `kathris612.github.io`。
2. 在 GitHub 仓库的 **Settings → Pages → Custom domain** 填入域名并保存。
3. 开启 **Enforce HTTPS**。
4. 如需让分享图和 canonical 使用新域名，同步修改 `index.html`、`robots.txt`、`sitemap.xml` 中的地址。

## 技术说明

- 无构建步骤、无第三方 CDN、无外部字体请求；背景音乐与图片均已保存到本地，断网也能完整打开。
- 背景音乐使用 HTMLAudioElement 播放本地 MP3，首次点击「音乐」后才开始播放，符合浏览器自动播放限制；Web Audio 仍用于页面交互音效。
- 所有动画使用 CSS / Canvas，并为 `prefers-reduced-motion: reduce` 提供静态版本。
- 没有 Cookie、统计脚本或表单，不收集访问者数据。
