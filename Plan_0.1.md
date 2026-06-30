# 数字人（Digital Human）— 医学生模拟人体解剖网站

## 一、项目背景与目标

构建一个面向医学生的 Web 端"数字人"平台，提供：
- **高精度 3D 人体解剖模型**：支持旋转、缩放、分层浏览
- **精准医学知识库**：每个解剖结构附带教科书级标注与说明
- **多种交互模式**：点击识别、层级切换、搜索定位、双语标注（中/英或中/拉丁）

---

## 二、技术选型

| 层次 | 方案 | 理由 |
|---|---|---|
| **前端框架** | React 19 + TypeScript | 生态成熟，组件化开发 |
| **3D 渲染** | Three.js（React Three Fiber + Drei） | WebGL 最主流方案，R3F 提供声明式组件模型 |
| **模型格式** | glTF 2.0 (GLB) | 高效压缩、PBR 材质、Three.js 原生支持 |
| **模型压缩** | Draco（本地 WASM 解码器） | 模型可从 ~300MB 压缩到 ~8MB |
| **3D 模型来源** | Z-Anatomy / Open 3D Man | CC BY-SA 开源，1000+ 独立命名网格 |
| **状态管理** | Zustand | 轻量、无 boilerplate |
| **构建工具** | Vite | 开发体验好，打包快 |
| **样式** | Tailwind CSS | 快速构建 UI |
| **数据存储** | 静态 JSON + IndexedDB | 离线可用，无需后端 |
| **部署** | 静态站点（Cloudflare Pages / Vercel） | 零服务器成本 |

---

## 三、功能模块规划

### Phase 1 — 核心 3D 浏览器（MVP）

- [ ] 加载完整人体 GLB 模型（Z-Anatomy 导出）
- [ ] 鼠标旋转/缩放/平移（OrbitControls）
- [ ] 六大系统层级切换：皮肤 → 肌肉 → 骨骼 → 器官 → 血管 → 神经
- [ ] 透明度滑块（实时调节当前层透明度）
- [ ] 点击解剖结构，高亮并显示名称
- [ ] 预设视角快速跳转（头、胸、腹、四肢）
- [ ] 响应式布局，支持移动端触摸

### Phase 2 — 医学知识库

- [ ] 每个解剖结构的 JSON 数据模型：
  ```
  {
    id, name_zh, name_en, name_latin,
    system（所属系统）,
    layer（所在层级）,
    description（教科书级描述），
    clinical_notes（临床关联），
    related_structures（关联结构 ID 列表）
  }
  ```
- [ ] 知识面板：点击结构时弹出侧边栏，展示上述所有字段
- [ ] 全局搜索框：输入中文/英文/拉丁文，定位到对应结构
- [ ] 数据结构化整理（首批覆盖：206 块骨骼 + 主要肌肉群 + 核心器官）

### Phase 3 — 高级交互

- [ ] **解剖模式**：模拟逐层解剖（皮肤 → 浅筋膜 → 深筋膜 → 肌肉 → 骨骼）
- [ ] **多选对比**：同时高亮两个结构，对比它们的空间关系
- [ ] **标签系统**：3D 空间中悬浮标签，可开关
- [ ] **结构树导航**：左侧树状导航，按系统/层级展开
- [ ] **透明度批处理**：一键将整层设为半透明，便于观察深层

### Phase 4 — 教育与进阶

- [ ] 知识测验模式：随机高亮结构，用户输入名称
- [ ] 复习卡片：按系统生成 Anki 式记忆卡片
- [ ] 笔记标注：用户在 3D 模型上标注笔记
- [ ] 多语言切换（中文 / 英文 / 拉丁文）
- [ ] 切片模式（CT/MRI 视角）
- [ ] VR 模式（WebXR）

---

## 四、项目结构

```
digital-human/
├── public/
│   └── models/                    # GLB 3D 模型文件
│       ├── full_body.glb          # ~8MB Draco 压缩
│       ├── skeleton.glb           # 按系统拆分的分片模型
│       ├── muscles.glb
│       └── organs.glb
├── src/
│   ├── components/
│   │   ├── Canvas/                # 3D 画布核心
│   │   │   ├── Scene.tsx          # Three.js 场景
│   │   │   ├── Model.tsx          # GLB 模型加载与渲染
│   │   │   ├── Camera.tsx         # 相机控制
│   │   │   └── Lighting.tsx       # 光照
│   │   ├── UI/                    # 2D 覆盖层 UI
│   │   │   ├── Toolbar.tsx        # 工具栏（层级切换、模式切换）
│   │   │   ├── SearchBar.tsx      # 全局搜索
│   │   │   ├── InfoPanel.tsx      # 知识侧边栏
│   │   │   ├── LayerTree.tsx      # 结构树导航
│   │   │   └── QuizPanel.tsx      # 测验面板
│   │   ├── Interaction/           # 3D 交互
│   │   │   ├── ClickHandler.tsx   # 射线检测 + 点击识别
│   │   │   ├── Highlight.tsx      # 高亮系统
│   │   │   └── Label3D.tsx        # 3D 空间标签
│   │   └── Layout.tsx             # 整体布局
│   ├── data/
│   │   ├── anatomy-knowledge.json # 医学知识库
│   │   ├── mesh-mapping.json      # 网格名称 → 知识 ID 映射
│   │   └── quiz-questions.json    # 测验题库
│   ├── stores/
│   │   ├── useAnatomyStore.ts     # Zustand 全局状态
│   │   └── useQuizStore.ts        # 测验状态
│   ├── hooks/
│   │   ├── useModelLoader.ts      # 模型加载 hook
│   │   ├── useRaycaster.ts        # 射线检测 hook
│   │   └── useSearch.ts           # 搜索 hook
│   ├── utils/
│   │   ├── mesh-utils.ts          # 网格操作工具
│   │   └── knowledge-utils.ts     # 知识库查询工具
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

---

## 五、核心数据流

```
用户点击 3D 模型
    │
    ▼
Raycaster 射线检测 → 获取被点击的 mesh 名称
    │
    ▼
mesh-mapping.json 查找 → 得到 anatomy ID
    │
    ▼
anatomy-knowledge.json 查询 → 返回完整医学数据
    │
    ▼
InfoPanel 展示 + Highlight 高亮 + Camera 平滑移动
```

---

## 六、医学知识库策略

### 数据来源
| 来源 | 用途 | 验证 |
|---|---|---|
| 《系统解剖学》（人卫版） | 骨骼、肌肉、器官描述 | 教科书原文 |
| 《局部解剖学》 | 层次关系 | 需医学专业人员审核 |
| Terminologia Anatomica (TA) | 国际标准解剖学术语 | 权威命名标准 |
| Netter Atlas / Gray's Anatomy | 参考结构描述 | 国际公认 |

### 数据质量控制
- **不可出错原则**：
  - 每条描述标注来源（哪本教材、第几页）
  - 建立同行评审流程（医学专业人员审核）
  - 设置"反馈纠错"功能，允许用户报告错误
  - 明确的版本号，每次修订有 changelog

### 知识条目示例
```json
{
  "id": "bone_femur_r",
  "name_zh": "股骨（右）",
  "name_en": "Femur (Right)",
  "name_latin": "Os femoris",
  "system": "skeletal",
  "layer": "bone",
  "region": "lower_limb",
  "description": "股骨是人体最长、最粗壮的长骨，位于大腿部...",
  "clinical_notes": "股骨颈骨折是老年人常见骨折，与骨质疏松密切相关...",
  "related_structures": ["hip_joint_r", "knee_joint_r", "patella_r"],
  "source": "《系统解剖学》第9版 第二章 第二节"
}
```

---

## 七、3D 模型处理管线

```
Z-Anatomy Blender 源文件 (~300MB)
    │
    ▼
Blender 中按系统分离 → 命名规范检查
    │
    ▼
减面（Decimate）→ 目标 <50 万顶点
    │
    ▼
Draco 压缩导出 → GLB (~8MB)
    │
    ▼
放入 public/models/
    │
    ▼
前端 GLTFLoader + DRACOLoader 异步加载
```

**关键网格命名规范**（必须与知识库 mesh-mapping.json 对应）：
- `Bone_Femur_R` — 骨骼系统
- `Muscle_Biceps_Brachii_R` — 肌肉系统
- `Organ_Heart` — 器官系统
- 命名必须反映：**系统类型** + **解剖名称** + **左右侧**

---

## 八、性能目标

| 指标 | 目标 |
|---|---|
| 首屏加载 | < 3 秒（progressive: 先显示骨骼, 再加载其余） |
| 模型文件大小 | < 8MB / 系统 |
| 3D 帧率 | ≥ 60fps（桌面）、≥ 30fps（移动） |
| 交互响应 | < 16ms |
| 离线支持 | Service Worker + IndexedDB 缓存 |

---

## 九、部署方案

- **开发环境**：`localhost:5173`（Vite dev server）
- **生产部署**：Cloudflare Pages / Vercel（纯静态）
- **缓存策略**：模型文件 `Cache-Control: max-age=31536000`
- **CDN**：自动分发到全球边缘节点

---

## 十、待决策事项（请确认/修改）

1. **模型来源**：Z-Anatomy（CC BY-SA, 免费） vs 购买商业模型（精度更高但昂贵）
2. **首版范围**：全部人体系统 OR 先做一个系统（如仅骨骼系统）作为验证
3. **语言**：中文为主 + 拉丁文术语，还是中英双语？
4. **医学知识审核**：你是否有医学背景的团队成员负责审核？还是需要后续招募？
5. **前端技术栈确认**：React + Three.js 是否 OK？还是偏好 Vue / 纯 JS？
6. **是否需要用户系统**（登录、学习进度记录），还是纯工具型网站不需要登录？
7. **版权考量**：Z-Anatomy 是 CC BY-SA，商用需注意 SA 条款（衍生作品需同协议共享）

---

> **请修改此文档后再让我开始实施。** 你可以直接告诉我哪些部分需要调整、增删。
