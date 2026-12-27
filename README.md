# 节物留名

在线试玩：**https://joe8390.github.io/jie-wu-liu-ming/**

在圣诞树、跨年钟楼和新春宫灯上，点击朋友的首字找到 TA 的预设位置，只画一笔，抬笔后这一笔会变成朋友的名字，留在 3D 物件上。

## 怎么玩

1. 点击顶部切换 **圣诞 / 元旦 / 春节**。三个场景分别是：会发光的圣诞树、敲响午夜的跨年钟楼、带福字与梅花的红灯笼。
2. 点击右侧留名册（手机上在底部首字条）中朋友的头像首字，3D 物件会转向 TA 的位置，并出现一个可点击的落名标记。
3. 点击标记或「画一笔留名」——在光圈里任意画一笔。**只能画一笔**，抬笔后笔迹会化成光点，汇聚成朋友的名字，并变成挂在 3D 物件上的姓名牌。
4. 按住画面左右拖动，可旋转物件查看，左右合计 **180°**；点「回正视角」可以转回正面。
5. 每个名字下方的小波浪来自你刚才实际画的那一笔，所以每个人的姓名牌都不一样。
6. 「添一位朋友」可以继续邀请朋友；点击朋友后「换个位置」可在 3D 物件表面重新点选 TA 的位置。
7. 每个节日、每位朋友的位置和名字都保存在**当前浏览器本地**（localStorage），不会上传到服务器；同一台设备刷新后还在。

## 关于这个版本

- 整个网页是一个自包含的 HTML 文件（Three.js、字体、CSS、JS 全部内联），无需服务器、无需联网即可双击 `节物留名.html` 运行。
- 3D 场景全部由代码程序化建模：没有外链模型、没有图片素材依赖。
- 重点考虑了手机与桌面布局：手机上首字条在底部，进入画名字模式后界面自动让出整个画面。
- 适配了「减少动态效果」系统设置：关闭烟花等持续动效，并缩短成字动画。
- 字体使用 Ma Shan Zheng（SIL OFL 1.1），渲染使用 Three.js（MIT）。见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## 本地开发

```bash
npm install
npm run build      # 生成 节物留名.html 和 dist/index.html
npm run build:dev  # 不压缩 JS 的调试构建
```

主要源码：

| 文件 | 作用 |
| --- | --- |
| `src/models.js` | 圣诞树、跨年钟楼、新春宫灯的程序化模型与预设落位点 |
| `src/stage.js` | 三个场景的底座、雪地、钟面刻度、梅花枝等布景 |
| `src/scene.js` | Three.js 场景、灯光、雪/烟花/浮光粒子、180° 旋转、拾取与投影 |
| `src/drawing.js` | 一笔作画、笔迹采样、粒子汇聚成名字、姓名牌纹理生成 |
| `src/main.js` | 留名册、添加/删除朋友、模式切换、localStorage 与全部界面逻辑 |
| `src/styles.css` | 节日主题、桌面/手机响应式界面与动效 |
| `src/index.html` | 页面骨架（构建时内联 CSS/JS/字体） |
| `scripts/build.mjs`、`scripts/inline.mjs` | 打包并内联成单文件网页 |

## 开源参考

立项时调研了 GitHub 上的同类项目。没有找到同时覆盖「3D 节日物件 + 首字定位 + 一笔成字」的现成方案，因此最终场景与交互均为自写，只借鉴了以下项目的思路（未直接复制代码）：

- [gkurt/tegaki](https://github.com/gkurt/tegaki)（MIT，约 3.5k stars）：手写动画与字体笔划节奏，让我们决定把「成字」做成有节奏的揭示过程。
- [Timo8848/gesture-Christmas_tree-3d_with_photo](https://github.com/Timo8848/gesture-Christmas_tree-3d_with_photo)（MIT，500+ stars）：粒子圣诞树与粒子汇聚成文字/照片的形态变化。
- [longgb246/christmas-tree](https://github.com/longgb246/christmas-tree)：粒子树到文字展示的形态变化参考（无许可证，仅作思路参考）。
- [zihao1125/christmas-tree](https://github.com/zihao1125/christmas-tree)（MIT，单文件 3D 圣诞树装置）：Canvas 生成姓名/祝福卡片并贴在 3D 树上的做法。
- [smart-developer1791/react-webgl-clock-tower](https://github.com/smart-developer1791/react-webgl-clock-tower)（MIT）：跨年钟楼的钟面、烟花、雪夜与分享思路。
- [y1690553824/qumianmoxing](https://github.com/y1690553824/qumianmoxing)：中国红灯笼的 Bezier 曲面建模参考（无许可证，仅作造型参考）。

## 已知边界

- 名字最多 8 个字，首字最多 2 个字或字母；首字不能重复，否则点击首字时无法区分朋友。
- 每位朋友在每个节日有 12 个候选位置；用完后会在已有位置附近自动错开。
- 浏览器禁用 localStorage 时仍可玩，但刷新后数据会丢失。
- 需要浏览器支持 WebGL 才能看到 3D 场景；不支持时会显示提示页。
