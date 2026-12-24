# VNLocalization-skill

面向 **视觉小说 / AVG / 复古与主机游戏汉化** 的通用 AI Agent 技能集合。  
每个子文件夹对应一个独立技能（包含 `SKILL.md` 及可选脚本/参考资料），方便按需安装、独立演进与团队共享。

---

## 目录结构

```text
VNLocalization-skill/
├── README.md
├── LICENSE
└── skills/
    └── ui-texture-localization/     # 游戏 UI 贴图去字、补图、艺术字重构与视觉 QA 通用工作流
        └── SKILL.md
```

### 后续规划分类（按需新增子目录）

- `skills/reverse-engineering/` — 封包解包、脚本导出/回写、字库与格式逆向
- `skills/text-translation/` — 术语表对齐、语境校对、文本润色与 QA
- `skills/font-building/` — 字体子集化、字库生成与字符映射检查

---

## 安装方法

### 方式 1：Git 克隆后按需复制（推荐）

```bash
git clone https://github.com/icey9527/VNLocalization-skill.git
```

将需要的技能子文件夹复制到你的 Agent 技能目录：

- **Antigravity**：`~/.gemini/config/skills/<skill-name>/`
  （Windows：`C:\Users\<用户名>\.gemini\config\skills\ui-texture-localization\`）
- **通用 Agents**：`~/.agents/skills/<skill-name>/`

### 方式 2：后续更新

在克隆目录执行 `git pull`，再覆盖同步对应子文件夹即可。

---

## 当前收录技能

### `ui-texture-localization`

通用的游戏 UI 贴图本地化与修复工作流，涵盖：
- 底板修复优先级（兄弟像素真值 → 双调和修复 → 趋势+双调和 → C¹ 余弦/行线性渐变）
- 半透明/量化 Alpha 网格保护与黑/白双底检查
- 像素级抠图、缺失描边补齐与高亮态曝光匹配
- 共享画布多态遮罩、墨迹包围盒光学居中、描边轻触对齐
- 混合 AI 整图补全 + **局部横幅回贴**（避免破坏无损像素区域）
- 艺术字卡片风格锁、AI 拆层、`4×` 超采样等比合成（防竖向压扁）、共享描边图层
- 实测渲染 Alpha 间距与交付前完整对比图 QA 清单

---

## License

MIT
