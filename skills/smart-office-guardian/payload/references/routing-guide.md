# 文件路由决策指南

## 支持的文件格式

### 文档类 (doc)
| 格式 | 说明 |
|------|------|
| `.doc` | Word 97-2003 文档 |
| `.docx` | Word 文档（默认新建格式） |
| `.dot` / `.dotx` | Word 模板 |
| `.wps` / `.wpt` | WPS 文档 |
| `.docm` / `.dotm` | 含宏的 Word 文档（宏不执行） |

### 表格类 (sheet)
| 格式 | 说明 |
|------|------|
| `.xls` | Excel 97-2003 表格 |
| `.xlsx` | Excel 表格（默认新建格式） |
| `.xlt` / `.xltx` | Excel 模板 |
| `.csv` / `.tsv` | 纯文本表格 |
| `.xlsm` / `.xltm` | 含宏的 Excel 表格（宏不执行） |

### 演示类 (slide)
| 格式 | 说明 |
|------|------|
| `.ppt` | PowerPoint 97-2003 演示 |
| `.pptx` | PowerPoint 演示（默认新建格式） |
| `.pps` / `.ppsx` | PowerPoint 放映 |
| `.pot` / `.potx` | PowerPoint 模板 |
| `.pptm` / `.ppsm` / `.potm` | 含宏的 PowerPoint（宏不执行） |

### 不支持的格式
| 格式 | 处理方式 |
|------|---------|
| `.et` / `.ett` | WPS 表格专有格式，提示用户另存为 `.xlsx` |
| `.dps` / `.dpt` | WPS 演示专有格式，提示用户另存为 `.pptx` |
| `.pdf` / `.ofd` | 仅查看，不提供编辑工具 |
| `.xmind` | 不在本技能范围内 |

## 路由决策流程

### 步骤1：判断文件是否已打开

```
文档是否已用 present_files 打开？
├── 是 → 调用 get_pool_status 获取 file_id → 直接编辑
└── 否 → 继续
```

**关键**：不要对已打开的文件重复 `open_file`，会另起编辑实例。用 `get_pool_status` 列出已打开文档，按路径匹配获取 `file_id`。

### 步骤2：判断任务类型

```
任务是新建还是编辑？
├── 新建 → 走"新建文件路由"
├── 编辑现有 → 走"编辑路由"
├── 格式转换 → 走"转换路由"
└── 批量处理 → 走"批量路由"
```

### 步骤3：新建文件路由

```
新建什么类型？
├── 文字类内容（报告、方案、合同等）
│   └── tencent-docs-routing → tencent-local-office-edit → create_doc → .docx
├── 数据类内容（表格、清单等）
│   └── tencent-docs-routing → tencent-local-office-edit → create_sheet → .xlsx
├── 演示类内容（PPT、幻灯片）
│   └── tencent-pptx 技能 → .pptx
└── 纯文本/Markdown
    └── 直接生成 → .md / .txt
```

**格式选择原则**：
- 文字类内容默认 `.docx`，不用 Markdown
- 仅当用户明确要求 Markdown 或纯文本时才使用其他格式
- 这是对读者的尊重——让接收者无需安装额外工具

### 步骤4：编辑现有文件路由

```
文件类型是什么？
├── doc/docx/wps
│   └── tencent-docs-routing → tencent-local-office-edit
├── xls/xlsx/csv
│   ├── 单次明确操作 → tencent-local-office-edit
│   └── 复杂分析 → tencent-docs-sheetagent
├── ppt/pptx
│   ├── 从素材新建 → tencent-pptx
│   └── 编辑现有 → tencent-docs-routing → tencent-local-office-edit
```

### 表格操作的路由判断测试

> 请求文字本身能否通过**一次** MCP 调用完成，且目标单元格/范围用户已明确指定？

- **能** → `tencent-local-office-edit`
- **不能**（需要先理解数据再决定） → `tencent-docs-sheetagent`

**单次明确操作示例**：
- "读取A1" / "读取A1:D10"
- "把B2设为100" / "A1加粗"

**复杂分析操作示例**：
- 任何图表或透视表的创建/编辑
- "更新某行的价格"（需先定位行）
- "删除空行"（需先扫描发现）
- "清洗这个表"（需判断范围）
- 数据分析、聚合、统计、跨表关联

**原子委托原则**：
- 一个请求要么整体走 `tencent-local-office-edit`，要么整体走 `tencent-docs-sheetagent`
- 不要先读再写——先读"为了理解"属于数据发现，是 sheetagent 的职责
- 如果路由到 sheetagent，将整个表格任务交给它，不要拆分

## 工具调用约定

### edsdk.py 三条命令

| 命令 | 作用 |
|------|------|
| `python3 edsdk.py list [doc\|sheet\|slide\|common]` | 列出工具 |
| `python3 edsdk.py schema <工具名>` | 查单个工具的参数 |
| `python3 edsdk.py call <工具名> [k=v ...]` | 调用工具 |

### 强制流程

1. **选工具**：从子文档中选要用的工具
2. **查schema**：`python3 edsdk.py schema <工具名>` — 必须执行
3. **调用**：确认必填项后调用

> 未经 schema 查询直接调用属于流程违规。

### 工作流

```bash
# 1. 打开文件给用户看（硬约束：必须用 present_files）
# 2. 获取 file_id
python3 edsdk.py call open_file file_path=/abs/a.docx
# 或 python3 edsdk.py call get_pool_status（已打开的文件）

# 3. 编辑（先查 schema）
python3 edsdk.py schema doc_insert_text
python3 edsdk.py call doc_insert_text file_id=<file_id> idx=0 text="内容"

# 4. 保存（不主动 close）
python3 edsdk.py call save_file file_id=<file_id>
```

### 哲学校验

路由完成后，执行三步哲学校验：
1. **法思僭越检查**：是否为了工具便利牺牲了内容质量？
2. **诗心荒漠化检查**：是否选择了最快而非最适合的方式？
3. **聚合-舒展检查**：路由效率是否服务于人的安好？
