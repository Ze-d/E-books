# E-books

Personal e-book library, version-controlled with Git and stored via **Git LFS**.

| | |
|---|---|
| **Books** | 24 |
| **Total size** | ~1.49 GB (1,600,959,452 bytes) |
| **Categories** | 7 |
| **Formats** | PDF (14) · EPUB (9) · MOBI (1) |
| **Remote** | https://github.com/Ze-d/E-books |

> ⚠️ **All book files are tracked by Git LFS**, not stored as regular Git blobs.
> You must have [Git LFS](https://git-lfs.com) installed to clone this repository
> with working files. See [Cloning](#cloning) below.

---

## Categories

Directories are numbered `N-Name` so they sort in a fixed, deliberate order
rather than alphabetically by name. The numbering reflects a rough
computer-science → humanities → nature progression.

| Directory | Books | Size |
|---|---:|---:|
| [`1-Artificial-Intelligence/`](1-Artificial-Intelligence) | 1 | 12.6 MB |
| [`2-Computer-Systems-and-Networking/`](2-Computer-Systems-and-Networking) | 5 | 793.7 MB |
| [`3-Programming-Languages/`](3-Programming-Languages) | 6 | 234.0 MB |
| [`4-Signal-Processing/`](4-Signal-Processing) | 1 | 215.4 MB |
| [`5-Economics-and-Efficiency/`](5-Economics-and-Efficiency) | 3 | 12.7 MB |
| [`6-Humanities-and-Social-Sciences/`](6-Humanities-and-Social-Sciences) | 4 | 12.7 MB |
| [`7-Plants-and-Nature/`](7-Plants-and-Nature) | 4 | 245.7 MB |

---

## Contents

### 1-Artificial-Intelligence

| Book | Size |
|---|---:|
| 动手学深度学习 (阿斯顿·张, 李沐 等) | 12.6 MB |

### 2-Computer-Systems-and-Networking

| Book | Size |
|---|---:|
| 深入理解计算机系统 (Randal E. Bryant, David R. O'Hallaron) | 344.2 MB |
| 现代信号处理（第三版) — *see [4-Signal-Processing](#4-signal-processing)* | — |
| 计算机组成与设计：硬件软件接口（原书第5版） (David A. Patterson 等) | 153.4 MB |
| 操作系统概念（原书第9版） | 136.8 MB |
| 计算机网络（原书第7版）自顶向下方法 (Kurose, Ross) | 111.6 MB |
| 图解TCPIP（第5版） | 47.8 MB |

### 3-Programming-Languages

| Book | Size |
|---|---:|
| C++程序设计语言.第1～3部分.原书第4版 (Bjarne Stroustrup) | 157.9 MB |
| Qt高级编程（中文版） (Mark Summerfield) | 41.3 MB |
| C++标准程序库 自修教程与参考手册 (Josuttis) | 22.2 MB |
| 程序员修炼之道（第2版） (David Thomas, Andrew Hunt) | 12.2 MB |
| C++面向对象 | 0.2 MB |
| C++从入门到精通 | 0.1 MB |

### 4-Signal-Processing

| Book | Size |
|---|---:|
| 现代信号处理（第三版) (张贤达) | 215.4 MB |

### 5-Economics-and-Efficiency

| Book | Size |
|---|---:|
| 牛奶可乐经济学套装（全四册） (罗伯特·弗兰克) | 9.2 MB |
| 掌控习惯 / Atomic Habits (詹姆斯·克利尔) | 2.1 MB |
| 深度工作 / Deep Work (卡尔·纽波特) | 1.5 MB |

### 6-Humanities-and-Social-Sciences

| Book | Size |
|---|---:|
| 哈耶克作品集：通往奴役之路、自由宪章、致命的自负 | 6.2 MB |
| 美丽新世界（译文经典） | 3.1 MB |
| 毛泽东选集一至七卷 | 2.8 MB |
| 道德经 (张景, 张松辉) | 0.6 MB |

### 7-Plants-and-Nature

| Book | Size |
|---|---:|
| 奥托手绘彩色植物谱 (汤姆) | 125.7 MB |
| 怎样观察一棵树：探寻常见树木的非凡秘密 (南茜·罗斯·胡格) | 50.7 MB |
| 空氣鳳梨輕鬆玩：地球最強！懶人植物之王 (梁群健, 顏俊宇) | 54.9 MB |
| 室内绿植完整手册 (劳伦·卡米雷利, 索菲娅·卡普兰) | 14.3 MB |

---

## Cloning

```bash
# 1. Install Git LFS first (https://git-lfs.com)
git lfs install

# 2. Clone — LFS content downloads automatically
git clone https://github.com/Ze-d/E-books.git
```

Without Git LFS installed, the clone succeeds but every book file contains only a
~130-byte pointer text instead of the actual book.

**Resuming a partial download:**

```bash
git lfs pull          # fetch any missing LFS objects
git lfs checkout      # restore working-tree files from LFS
```

**Verifying integrity:**

```bash
git lfs fsck          # prints "Git LFS fsck OK" when all objects are valid
```

---

## Repository layout

```
E-books/
├── .gitattributes          # LFS tracking rules for *.pdf, *.epub, *.mobi
├── .gitignore              # temp files, editor cruft, download leftovers
├── README.md
├── notes/                  # per-book reading notes (Markdown)
├── 1-Artificial-Intelligence/
├── 2-Computer-Systems-and-Networking/
├── 3-Programming-Languages/
├── 4-Signal-Processing/
├── 5-Economics-and-Efficiency/
├── 6-Humanities-and-Social-Sciences/
└── 7-Plants-and-Nature/
```

### `.gitattributes`

```gitattributes
*.pdf filter=lfs diff=lfs merge=lfs -text
*.epub filter=lfs diff=lfs merge=lfs -text
*.mobi filter=lfs diff=lfs merge=lfs -text
```

Any new book with one of these extensions is stored through LFS automatically —
no extra configuration needed.

---

## Notes

- **GitHub's 100 MB per-file limit** applies to regular Git blobs. The largest
  book (*深入理解计算机系统*) is 344 MB, which is why LFS is required here.
- **GitHub LFS free-tier quota**: 10 GB storage + 10 GB bandwidth per month.
  This repository currently occupies ~1.49 GB of the storage quota. A full
  clone elsewhere consumes ~1.49 GB of the bandwidth quota.
- **Book titles are kept in their original language** (mostly Chinese), so the
  file names remain searchable with native input methods. Only the *directory*
  names are in English, for cross-platform path compatibility.
- **Directory names carry a numeric prefix** (`1-` … `7-`) so that the
  category order is fixed and explicit rather than depending on the
  filesystem's or reader app's alphabetical sorting.
- Filenames still carry the original download-source suffix (e.g. `(Z-Library)`,
  `(z-library.sk, 1lib.sk, z-lib.sk)`) from the original downloads.

---

## License & Usage

This is a personal library for private study use. The books themselves are
copyrighted works by their respective authors and publishers; they are not
redistributed under any open license. Please support the authors and buy
official editions where possible.
