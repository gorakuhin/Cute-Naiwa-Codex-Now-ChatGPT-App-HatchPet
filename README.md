# 奶蛙 Naiwa — Codex Hatch Pet

[中文](#中文) · [English](#english)

![奶蛙动画预览 / Naiwa animation preview](assets/preview.png)

## 中文

奶蛙是一只圆滚滚的黄色奶肚小蛙，长着薄荷绿色的眼睛和小小的灰色手脚。它是一只供 Codex 使用的自定义 Hatch Pet；鼠标悬浮时和闲得没事干的时候，奶蛙会捧腹大笑。

### 仓库文件

| 文件 | 是否必需 | 用途 |
| --- | --- | --- |
| `pet.json` | 是 | 宠物 ID、名称、描述与精灵表路径 |
| `spritesheet.webp` | 是 | Codex 使用的透明动画图集 |
| `assets/preview.png` | 否 | GitHub README 展示图 |
| `README.md` | 否 | 项目介绍与安装说明 |

### 安装

下载或克隆本仓库，然后把 `pet.json` 和 `spritesheet.webp` 复制到：

```text
~/.codex/pets/naiwa/
```

Windows PowerShell：

```powershell
$dest = Join-Path $HOME ".codex\pets\naiwa"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item .\pet.json, .\spritesheet.webp -Destination $dest -Force
```

macOS / Linux：

```bash
mkdir -p ~/.codex/pets/naiwa
cp pet.json spritesheet.webp ~/.codex/pets/naiwa/
```

复制完成后，重新打开 Codex，让它重新加载宠物资源。

### 上传到 GitHub

新建一个仓库（例如 `naiwa-hatch-pet`），并按当前目录结构上传全部 4 个文件。请保留 `assets/preview.png` 的相对路径，否则 README 中的预览图无法显示。

不需要上传旧版精灵表、生成提示词、逐帧 PNG、验证缓存或包含本机绝对路径的工作文件。

### 技术规格

- 图集：1536 × 1872 WebP（RGBA）
- 网格：8 列 × 9 行
- 单元格：192 × 208
- 状态：idle、running-right、running-left、waving、jumping、failed、waiting、running、review

---

## English

Naiwa is a round yellow milk-belly frog with mint-green eyes and tiny gray hands and feet. It is a custom Hatch Pet for Codex. When the mouse hovers over it or when it's bored., Naiwa bursts into a belly-holding laugh.

### Repository files

| File | Required | Purpose |
| --- | --- | --- |
| `pet.json` | Yes | Pet ID, display name, description, and spritesheet path |
| `spritesheet.webp` | Yes | Transparent animation atlas used by Codex |
| `assets/preview.png` | No | Preview image for this README |
| `README.md` | No | Project overview and installation guide |

### Installation

Download or clone this repository, then copy `pet.json` and `spritesheet.webp` to:

```text
~/.codex/pets/naiwa/
```

Windows PowerShell:

```powershell
$dest = Join-Path $HOME ".codex\pets\naiwa"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item .\pet.json, .\spritesheet.webp -Destination $dest -Force
```

macOS / Linux:

```bash
mkdir -p ~/.codex/pets/naiwa
cp pet.json spritesheet.webp ~/.codex/pets/naiwa/
```

Reopen Codex after copying the files so it can reload the pet assets.

### Technical specifications

- Atlas: 1536 × 1872 WebP (RGBA)
- Grid: 8 columns × 9 rows
- Cell size: 192 × 208
- States: idle, running-right, running-left, waving, jumping, failed, waiting, running, review
