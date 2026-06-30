# Z-Anatomy → GLB 导出完整操作手册

> **适用机器**：联想拯救者 Y9000P 2024（i9-14900HX / RTX 4060 / 16GB DDR5）  
> **目标**：将 Z-Anatomy 六大系统分别导出为 Draco 压缩的 GLB 文件，用于 Web 端数字人项目  
> **预计总耗时**：约 1.5-2 小时

---

## 前置准备

### 步骤 1：安装 Blender 4.5 LTS

```
1. 打开浏览器，访问 https://www.blender.org/download/
2. 点击 "Blender 4.5 LTS" 下载按钮（Windows Installer，约 350MB）
3. 下载完成后双击安装：
   ├─ 安装路径：保持默认 C:\Program Files\Blender Foundation\Blender 4.5\
   ├─ 勾选 "Associate .blend files"
   └─ 点击 Install
4. 安装完成后不要启动 Blender（先配置 Z-Anatomy）
```

> **为什么选 4.5 LTS 而非 3.1**：Z-Anatomy 的 Python 脚本（标签、切片、翻译）在 4.5 下会报错，但我们**不需要这些脚本**——我们只需要访问 3D 数据和 Collection 结构。4.5 LTS 的 glTF 导出器比 3.1 稳定得多，Draco 压缩效果也更好。

### 步骤 2：下载 Z-Anatomy

```
渠道 A（推荐 — GitHub，最稳定）：
  1. 打开 https://github.com/Z-Anatomy/Models-of-human-anatomy
  2. 点击绿色 "Code" 按钮 → "Download ZIP"
  3. 解压到 D:\Z-Anatomy\
  4. 确认解压后存在 D:\Z-Anatomy\Z-Anatomy.zip（这个是内部模板文件，不要解压它）

渠道 B（B站百度网盘，国内速度快）：
  1. 打开 https://www.bilibili.com/video/BV1XB4y1Q78q/
  2. 在视频简介中找到百度网盘链接
  3. 下载 Z-Anatomy_Template.zip（或类似命名）
  4. 解压到 D:\Z-Anatomy\
```

### 步骤 3：安装 Z-Anatomy 应用模板

```
1. 启动 Blender 4.5
2. 左上角点击 Blender Logo → "Install Application Template..."
   （注意：不要选 "Install" 或 "Install from Disk"，选 Application Template 那个）
3. 在弹出的文件选择器中：
   ├─ 导航到 D:\Z-Anatomy\
   ├─ 选中 Z-Anatomy.zip（不要解压这个 zip）
   └─ 点击 "Install Application Template"
4. 看到右下角弹出 "Application Template Installed" → 成功

5. 现在：File → New → 找到并点击 "Z-Anatomy"
6. Blender 会重新加载，进入 Z-Anatomy 场景
```

> **如果步骤 5 报 Python 脚本错误**：
> ```
> 这是正常的！点击 "OK" 关闭错误弹窗即可。
> 错误原因是 Z-Anatomy 的 Python 脚本用了 Blender 3.1 的旧 API，
> 在 4.5 下不兼容。不影响 3D 数据和 Collection 结构。
> ```

---

## 理解 Z-Anatomy 场景结构

打开 Z-Anatomy 后，你会看到人体模型。先熟悉布局：

```
┌──────────────────────────────────────────────────┐
│  Outliner（右上角面板）                              │
│                                                    │
│  Scene Collection                                  │
│  ├─ 🔽 Skeletal       ← 骨骼系统                   │
│  │   ├─ Bone_Femur_R                              │
│  │   ├─ Bone_Femur_L                              │
│  │   ├─ Bone_Humerus_R                            │
│  │   ├─ ...（200+ 骨骼 mesh）                      │
│  ├─ 🔽 Muscular       ← 肌肉系统                   │
│  │   ├─ Muscle_Biceps_Brachii_R                   │
│  │   ├─ ...（数百肌肉 mesh）                        │
│  ├─ 🔽 Organs         ← 器官系统                   │
│  ├─ 🔽 Vascular       ← 血管系统                   │
│  ├─ 🔽 Nervous        ← 神经系统                   │
│  ├─ 🔽 Skin           ← 皮肤系统                   │
│  └─ 🔽 Labels         ← 3D 文字标签（忽略，不导出）  │
│                                                    │
│  右侧 Properties 面板：                              │
│  ├─ 🟠 Modifier（扳手图标）→ Decimate 修改器        │
│  └─ 📐 Scene Properties → Units（确认单位是米）      │
└──────────────────────────────────────────────────┘
```

### 关键操作预习

| 操作 | 快捷键 / 方法 |
|---|---|
| 旋转视口 | 鼠标中键拖动 |
| 缩放 | 滚轮 |
| 平移 | Shift + 鼠标中键拖动 |
| 框选多个对象 | B 键 → 拉框 |
| 全选 Collection | 右键点击 Collection → "Select Objects" |
| 隐藏/显示 Collection | 点击 Collection 旁边的 👁 图标 |
| 切换透视/正交 | 数字键盘 5 |
| 聚焦选中对象 | 数字键盘 .（句号） |

---

## 分系统导出流程（核心操作）

### 通用原则（每个系统重复 6 次，以下以骨骼系统为例）

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  ① 选中目标 Collection → ② Decimate 减面           │
│  → ③ 检查网格质量 → ④ 导出 GLB + Draco → ⑤ 验证   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

### 第 1 轮：导出骨骼系统（Skeletal）

#### ① 选中目标 Collection

```
1. 在 Outliner（右上角）中，找到 "Skeletal" Collection
2. 右键点击 "Skeletal" → 选择 "Select Objects"
   → 此时所有骨骼 mesh 在 3D 视口中高亮（橙色边框）
3. 点按数字键盘 .（句号）→ 相机聚焦到选中对象
```

#### ② 隐藏其他所有 Collection（释放内存）

```
1. 在 Outliner 中：
   ├─ 点击 Muscular 旁边的 👁 图标（闭眼 = 隐藏）
   ├─ 点击 Organs 旁边的 👁 图标
   ├─ 点击 Vascular 的 👁
   ├─ 点击 Nervous 的 👁
   ├─ 点击 Skin 的 👁
   └─ 点击 Labels 的 👁
2. 现在视口中只显示骨骼
   → 这一步至关重要：释放内存，防止后续操作卡顿
```

#### ③ 检查现有修改器

```
1. 确保骨骼 mesh 处于选中状态
2. 右侧面板点击 🟠 Modifier 图标（扳手）
3. 如果已有 Decimate 修改器 → 先点 × 删除（我们要用统一参数）
4. 如果没有任何修改器 → 直接进入下一步
```

#### ④ 应用 Decimate 减面

```
我们的目标：骨骼系统控制在 50 万顶点以内，文件 < 8MB。

操作：
1. 选中所有骨骼 mesh
2. 点击 Modifier 面板的 "Add Modifier" 下拉菜单
3. 选择 "Decimate"（在 Generate 列中）
4. 参数设置：
   ┌──────────────────────────────────┐
   │  Decimate: Collapse              │
   │                                  │
   │  Ratio:  0.3    ← 保留 30% 顶点  │
   │                                  │
   │  ☑ Triangulate                   │
   │  ☐ Symmetry                      │
   │  ☑ Delimit UV                    │
   │  ☑ All Boundaries                │
   └──────────────────────────────────┘

5. 观察视口：骨骼形状是否仍然可辨认？
   ├─ 如果细节丢失严重 → Ratio 调到 0.4
   ├─ 如果还很精细 → Ratio 可以调到 0.2
   └─ 目标：骨骼轮廓清晰，但不浪费顶点

6. 确认参数后：点击 Modifier 面板顶部的 ▼ 下拉箭头
   → 选择 "Apply"（应用修改器，不可逆）
   → 等待 10-30 秒（Y9000P 的 i9-14900HX 跑很快）
   
7. 此时 Decimate 修改器消失，骨骼网格已经减少了 70% 的顶点
```

> **⚠️ 重要**：Apply 之前，务必确认 Ratio 参数。Apply 是不可逆的！如果不确定，先导出一次原始模型看看顶点数再决定。

#### ⑤ 导出 GLB + Draco 压缩

```
1. 确保骨骼 mesh 仍在选中状态（在 Outliner 中确认）

2. 菜单：File → Export → glTF 2.0 (.glb/.gltf)

3. 在弹出的文件保存对话框中：
   ├─ 导航到你的项目目录（如 D:\digital-human\public\models\）
   ├─ 文件名：skeleton.glb
   └─ 底部格式选择：glTF Binary (.glb) ★ 一定选 GLB 不是 glTF

4. 右侧导出设置面板（这是最关键的部分）：
   ┌──────────────────────────────────────────────┐
   │  Format: glTF Binary (.glb)                  │
   │                                              │
   │  ── Include ──                               │
   │  Limit to: Selected Objects    ☑  ← 必勾     │
   │  Remember Export Settings      ☑             │
   │                                              │
   │  ── Transform ──                             │
   │  Y Up                          ☑  ← 默认     │
   │                                              │
   │  ── Geometry ──                              │
   │  Apply Modifiers              ☑  ← 必勾      │
   │  UVs                           ☑             │
   │  Normals                       ☑             │
   │  Tangents                      ☐             │
   │  Vertex Colors                 ☐             │
   │                                              │
   │  ── Compression ──                           │
   │  Compression: Draco           ☑  ← 必勾      │
   │  Compression Level:           7   ← 设为 7   │
   │  Quantize Position:           14              │
   │  Quantize Normal:             10              │
   │  Quantize Texcoord:           12              │
   │  Quantize Color:              8               │
   │  Quantize Generic:            12              │
   │                                              │
   │  ── Animation ──                             │
   │  Animation                     ☐  ← 取消     │
   │  Shape Keys                    ☐             │
   │  Skinning                      ☐             │
   └──────────────────────────────────────────────┘

5. 检查 "Limit to: Selected Objects" 是否勾选
   → 如果不勾选，会导出整个场景（包括隐藏的肌肉/器官），文件巨大

6. 点击 "Export glTF 2.0"
   
7. 等待导出完成：
   ├─ Y9000P 上大约 30-90 秒
   ├─ 底部状态栏显示进度条
   └─ 完成后状态栏显示 "glTF exported successfully"
```

#### ⑥ 保存 Blender 文件（保留修改后的场景）

```
1. File → Save As
2. 文件名：z-anatomy_processed.blend
3. 保存到 D:\Z-Anatomy\
4. 这样下次打开可以接着导出其他系统
```

---

### 第 2-6 轮：导出其余五大系统

重复上述第 ①-⑥ 步，每次针对一个系统：

| 轮次 | Collection 名称 | 导出文件名 | Decimate Ratio 建议 |
|---|---|---|---|
| 1 | Skeletal | `skeleton.glb` | 0.3（骨骼轮廓清晰） |
| 2 | Muscular | `muscles.glb` | 0.25（肌肉面数高，多减） |
| 3 | Organs | `organs.glb` | 0.35（器官精细结构多） |
| 4 | Vascular | `vessels.glb` | 0.2（血管极密，大幅减面） |
| 5 | Nervous | `nerves.glb` | 0.2（神经更密） |
| 6 | Skin | `skin.glb` | 0.4（皮肤是最大网格，适度减） |

> **注意**：每次导出新系统前，隐藏上一个系统、显示当前系统。始终保持视口中只有一个系统。

---

### 第 0 轮（可选）：导出一份完整版

```
如果硬盘空间允许，做一份无减面的完整导出作为备份：

1. 显示所有 Collection
2. 全选所有 mesh
3. 不添加 Decimate 修改器
4. 文件名：full_body_raw.glb
5. Draco Compression Level: 5（轻度压缩）
6. 预计文件大小：50-150 MB
7. 用途：以后如果需要参数化自动减面（用 gltf-transform），用这个原始文件
```

---

## 验证导出的 GLB

### 验证 1：文件大小检查

```
打开 D:\digital-human\public\models\，检查文件大小：

skeleton.glb   → 目标 < 8 MB（骨骼系统顶点较少）
muscles.glb    → 目标 < 10 MB
organs.glb     → 目标 < 5 MB
vessels.glb    → 目标 < 6 MB
nerves.glb     → 目标 < 4 MB
skin.glb       → 目标 < 3 MB（皮肤通常是一个整体网格）
─────────────────────────────────
总计           → 目标 < 40 MB（首屏加载骨骼 8MB，其余按需加载）
```

### 验证 2：在线 3D 查看器

```
1. 打开浏览器，访问 https://gltf-viewer.donmccurdy.com/
2. 将 skeleton.glb 拖入浏览器窗口
3. 检查：
   ├─ 模型是否正确显示（没有缺失的部分）
   ├─ 鼠标旋转/缩放是否流畅
   ├─ 颜色/材质是否正常
   └─ 有没有破面（Decimate Ratio 太低导致的洞）
```

### 验证 3：Three.js 加载（在项目目录下运行）

```bash
# 进入项目目录
cd D:\digital-human

# 用 npx 启动一个简易 HTTP 服务器来测试 GLB 加载
npx serve public

# 然后在浏览器中打开 http://localhost:3000
# 确认 GLB 文件可以被正常访问（不报 404）
```

---

## 常见错误与解决方案

| 错误 | 原因 | 解决方案 |
|---|---|---|
| **Blender 闪退/无响应** | 内存不足（16GB 全量加载） | 强制关闭后重新打开，遵循"只显示一个系统"原则 |
| **"Application Template Not Found"** | Z-Anatomy.zip 被解压了 | 重新下载，只解压外层 zip，内层 zip 保持原样 |
| **导出后 GLB 是空的（1KB）** | 忘记勾选 "Limit to: Selected Objects" | 重新导出，确认左侧面板勾选 |
| **Decimate 后出现破面/洞** | Ratio 设得太低（< 0.15） | Ctrl+Z 撤销，调高 Ratio 到 0.25-0.35 |
| **导出时一直转圈不结束** | 导出了整个场景而非单个系统 | 等它完成（可能 5-10 分钟），或强制结束重来 |
| **GLB 加载到网页是全黑的** | 材质/贴图在 Decimate 后丢失 | 检查 Modifier 设置中 "Delimit UV" 是否勾选 |
| **Draco 解码失败** | Three.js 的 DRACOLoader 路径不对 | 确认 `DRACOLoader.setDecoderPath('/draco/')` 路径正确 |
| **Z-Anatomy Python 脚本报错** | Blender 4.5 与 3.1 脚本不兼容 | **忽略弹窗**，不影响模型数据，点 OK 继续 |

---

## 操作检查清单

打印或抄下来，每完成一步打勾：

```
□ 1. 安装 Blender 4.5 LTS（Windows Installer）
□ 2. 下载 Z-Anatomy ZIP（GitHub / 百度网盘）
□ 3. 安装 Z-Anatomy Application Template
□ 4. File → New → Z-Anatomy，成功打开模型
□ 5. 熟悉 Outliner 面板中的 Collection 结构
□ 6. ── 骨骼系统 ──
□    6a. 隐藏其他系统（只显示 Skeletal）
□    6b. 选中 Skeletal Collection 全部 mesh
□    6c. 添加 Decimate（Ratio 0.3）→ Apply
□    6d. 导出 skeleton.glb（勾选 Selected Objects + Draco）
□    6e. 验证文件大小 < 8MB
□ 7. ── 肌肉系统 ──
□    7a. 隐藏骨骼，显示 Muscular
□    7b. 选中 → Decimate（Ratio 0.25）→ Apply
□    7c. 导出 muscles.glb
□ 8. ── 器官系统 ──
□    8a. 隐藏肌肉，显示 Organs
□    8b. 选中 → Decimate（Ratio 0.35）→ Apply
□    8c. 导出 organs.glb
□ 9. ── 血管系统 ──
□    9a. 隐藏器官，显示 Vascular
□    9b. 选中 → Decimate（Ratio 0.2）→ Apply
□    9c. 导出 vessels.glb
□ 10. ── 神经系统 ──
□     10a. 隐藏血管，显示 Nervous
□     10b. 选中 → Decimate（Ratio 0.2）→ Apply
□     10c. 导出 nerves.glb
□ 11. ── 皮肤系统 ──
□     11a. 隐藏神经，显示 Skin
□     11b. 选中 → Decimate（Ratio 0.4）→ Apply
□     11c. 导出 skin.glb
□ 12. 将 6 个 GLB 文件放入 public/models/
□ 13. 用 gltf-viewer.donmccurdy.com 验证每个 GLB
□ 14. 备份 z-anatomy_processed.blend
```

---

## 预计总耗时（在 Y9000P 上）

| 阶段 | 耗时 |
|---|---|
| 下载 + 安装 Blender + Z-Anatomy | ~20 分钟 |
| 熟悉界面 + Collection 结构 | ~15 分钟 |
| 骨骼系统：Decimate + 导出 | ~5 分钟 |
| 肌肉系统：Decimate + 导出 | ~5 分钟 |
| 器官系统：Decimate + 导出 | ~5 分钟 |
| 血管系统：Decimate + 导出 | ~8 分钟（网格极密） |
| 神经系统：Decimate + 导出 | ~8 分钟 |
| 皮肤系统：Decimate + 导出 | ~3 分钟 |
| 验证全部 6 个 GLB | ~10 分钟 |
| **总计** | **约 1.5-2 小时** |
