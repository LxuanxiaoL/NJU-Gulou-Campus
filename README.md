# 南京大学鼓楼校区 · 鼓楼秋声

[**打开 69 站全景对照**](https://lxuanxiaol.github.io/NJU-Gulou-Campus/)　[汉口路校门](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#20) · [大礼堂](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#24) · [郑钢楼](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#25) · [声学楼](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#30) · [北大楼](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#57)

[![秋日的北大楼，点击进入北大楼全景](previews/north-building.jpg)](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#57)

从汉口路校门沿金大路走到北大楼，也可以推开郑钢楼的门，走到教室窗边。这个 Blender 工程把鼓楼校区、周边街道和教学楼内景放在同一套坐标里。场景取自雨后放晴的深秋。

## 从全景看校园

在网页里拖动画面，历史全景和模型跟着同一个视角转动。用滚轮或双指缩放，按 **M** 切换材质与白模，按 **V** 在并排和划片之间切换。复制地址栏链接即可分享当前视角。

站点共 69 个，包括地面与空中视角。每站有六个方向的白模图和六个方向的材质图。左侧的历史影像从[南京大学校园全景](https://vr.nju.edu.cn/#/pages/test/demo?school_id=1)按需加载。校方图源不可用时仍可单独查看模型。

历史影像和建模资料的年份不同。在[苏浙运动场上空](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#60)，可以把全景里的施工现场与模型里建成后的跑道、球场对在一起。屋面背侧、树木和部分室内尺寸依据照片及现场描述推定，精度仅适合视觉复原。

## 校园影像

| [![汉口路校门](previews/hankou-road.jpg)](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#20) | [![大礼堂](previews/auditorium.jpg)](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#24) |
| :---: | :---: |
| 汉口路校门 | 大礼堂 |
| [![郑钢楼外景](previews/zhenggang.jpg)](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#25) | ![阶梯教室](previews/lecture-hall.jpg) |
| 郑钢楼 | 阶梯教室 |
| ![椅背的四角星孔把阳光投在桌上](previews/starlight.jpg) | [![苏浙运动场](previews/athletics.jpg)](https://lxuanxiaol.github.io/NJU-Gulou-Campus/#60) |
| 窗边的四角星 | 苏浙运动场 |

以上七幅图取自短片《鼓楼秋声》的无字幕画面。短片完成后，校园模型又补充了镜头之外的建筑、庭院和街道细节。

## 文件怎么选

| 目录 | 内容 |
| --- | --- |
| [models/](models/) | `NJU-Gulou.blend.001` 至 `NJU-Gulou.blend.013` 拼接为校园主模型。包含 11,674 个静态机位、31 条运镜和已打包的贴图。 |
| [models/Zhenggang_Explore.blend](models/Zhenggang_Explore.blend) | 可独立打开的郑钢楼四层室内工程，含 56 间教室、4,182 个座位、88 个机位。 |
| [cameras/](cameras/) | `鼓楼秋声 · 运镜.blend` 用于单独查看或复用 31 条摄影机轨迹，使用校园坐标。单独打开时没有建筑。 |
| [docs/](docs/) | 网页入口、白模和材质全景，使用主分支的 GitHub Pages 发布。 |
| [previews/](previews/) | 本页的七张渲染图。 |

制作版本为 **Blender 4.5.18 LTS**，材质使用 Cycles。模型可直接查看，无需插件。发布版中的建筑题字和标牌文字已转为曲线，面板贴图仅保留模型取样的部分。模型内的取景说明可在 Blender 的文本编辑器中打开。

## 下载和拼接

先安装 [Git LFS](https://git-lfs.com/)，然后执行下列命令。主模型拼接后约 6.31 GiB，下载、LFS 缓存和拼接结果同时保留时，建议预留 24 GB 磁盘空间。

```sh
git lfs install
git clone https://github.com/LxuanxiaoL/NJU-Gulou-Campus.git
cd NJU-Gulou-Campus
```

只需要室内工程时，可以改用下列命令跳过校园模型分卷。

```sh
git clone --no-checkout https://github.com/LxuanxiaoL/NJU-Gulou-Campus.git
cd NJU-Gulou-Campus
git checkout HEAD -- .gitattributes models/Zhenggang_Explore.blend
```

**拼接主模型**　各分卷是按顺序切开的原始文件，每个完整分卷为 512 MiB。若文件只有一百多字节，请在已安装 Git LFS 的仓库中运行 `git lfs pull`。下载完整后用 7-Zip 打开 `.001`，提取为 `NJU-Gulou.blend`。也可以在仓库根目录运行下方 Python 代码，自动检查完整性。

<details>
<summary>用 Python 拼接并校验 SHA-256</summary>

```python
from pathlib import Path
import hashlib

model = Path("models/NJU-Gulou.blend")
temp = model.with_name(model.name + ".tmp")
if model.exists() or temp.exists():
    raise FileExistsError("请先检查已有的模型或临时文件")

digest = hashlib.sha256()
with temp.open("xb") as out:
    for n in range(1, 14):
        part = model.with_name(f"{model.name}.{n:03}")
        with part.open("rb") as src:
            while data := src.read(4 * 1024 * 1024):
                digest.update(data)
                out.write(data)

if digest.hexdigest() != "5614e19bf8f8496b82a57a0cc5c9cabb2ac3ac4ffb84f1a3eb8f3060e5ac03f0":
    raise ValueError("校验失败，请检查所有分卷是否已完整下载")
temp.rename(model)
print(model, digest.hexdigest())
```

</details>

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `NJU-Gulou.blend` | 6,776,224,509 | `5614e19bf8f8496b82a57a0cc5c9cabb2ac3ac4ffb84f1a3eb8f3060e5ac03f0` |
| `Zhenggang_Explore.blend` | 170,021,650 | `632a33f4dfde0bf3a0835988a63ce8ba980da56d2e2071ff374ff8d6cf23eeda` |
| `鼓楼秋声 · 运镜.blend` | 562,316 | `c204a0832714e5b432280f44307254571857e072ab7b07f7c34c37f94f403efd` |

## 在 Blender 中找到一栋楼

主模型有 123,237 个对象。内存有限时，先建空工程，选择 **文件 → 追加**，打开拼接好的 `NJU-Gulou.blend`，进入 `Collection` 并按下表搜索。部分细节还在 `12  街巷与庭院` 中，按楼名选择相关子集合即可。

| 地点 | 集合名称 |
| --- | --- |
| 北大楼 | `金大路北端 · 北大楼`、`北大楼 · 西南转角` |
| 汉口路校门 | 搜索 `汉口路校门 · 1959` |
| 大礼堂 | `大礼堂 · 金陵大学礼拜堂` |
| 郑钢楼外观 | `教学楼 · 郑钢楼`、`郑钢楼 · 三樘门`、`教学楼 · 北立面` |
| 郑钢楼室内 | `07  郑钢楼 · 四层教室与走廊` |
| 苏浙运动场 | `01  田径场`、`02  西看台与场灯`、`03  篮排球场及围网`、`05  西侧步道与接驳` |

**重看短片机位**　校园主模型内已带有运镜。大纲视图搜索 `◉` 和两位镜号，选择摄影机，将鼠标移进三维视图并按 **Ctrl + 小键盘 0**。例如第 23 镜使用素材帧 3691 至 3783，在第 3720 帧可以看到篮球入网。校区主模型的时间线标记不会自动切换摄影机。原片按每秒 30 帧剪辑，素材帧号和成片帧号不同。

第 13 镜「二源壁」在校园主模型中跟随墙体的校准位置整体平移。独立运镜文件保留了短片的原始关键帧。要复用到当前校区，请直接选主模型中的第 13 镜。若自行追加原始摄影机，其增量位置（X、Y、Z）应设为（4.060、9.293、0.162）米。

## 资料与致谢

- 建筑轮廓与道路参考[南京大学鼓楼校区地图](https://zcc.nju.edu.cn/dzdt/glxqdt/index.html)，建筑细部参考[南京大学档案馆](https://dawww.nju.edu.cn/)、[校园全景](https://vr.nju.edu.cn/)及现场记录。
- 城市底图部分采用 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)的建筑轮廓和地理要素，原数据库遵循 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。
- 部分材质与环境光来自 [Poly Haven](https://polyhaven.com/) 和 [ambientCG](https://ambientcg.com/)。部分人物及车辆基础资产来自 [Mint](https://mint.gg/free-3d-models/collection/people) 和 [Tevy](https://tevy.dev/models/family-sedan)。这些基础素材采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。
