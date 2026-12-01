# quiz-question-bank

智能刷题 App 的公开题库数据仓库。App 通过 `index.json` 发现并拉取所有套题，不依赖任何其它数据源。

## App 接入地址

```
https://raw.githubusercontent.com/baiyigali/quiz-question-bank/main/index.json
```

在 App「题库来源」中添加上述 URL，点刷新即可拉取全部套题。

备源（jsDelivr，本机网络访问 raw 不稳时使用；CDN 有缓存，更新后可能延迟数小时生效）：

```
https://cdn.jsdelivr.net/gh/baiyigali/quiz-question-bank@main/index.json
```

## 目录结构

```
index.json            # 套题列表（协议 v1）
sets/<set-id>.json    # 每套题一个文件
```

## 数据协议（v1）

### index.json

| 字段 | 类型 | 说明 |
|---|---|---|
| schemaVersion | int | 固定 1 |
| sourceId | string | 来源标识 |
| title | string | 来源标题 |
| updatedAt | string? | 更新日期 |
| sets | array | 套题指针列表 |

`sets[]` 每项：`{"id", "title", "url"}`。**`url` 统一使用绝对 URL**（完整地址，便于跨仓库/跨域统一管理）；也支持内联 `"inline": {...整套题...}`。

### sets/&lt;set-id&gt;.json

```json
{
  "schemaVersion": 1,
  "id": "<set-id>",
  "title": "套题标题",
  "meta": {},
  "origin": {},
  "questions": [
    {
      "type": "single | multiple",
      "stem": "题干",
      "options": [{"key": "A", "text": "选项文本"}],
      "answer": ["A"],
      "explanation": "解析（可选）",
      "tags": [],
      "meta": {}
    }
  ]
}
```

校验规则：题目**不携带 id**——身份由 App 在拉取时按作答本质内容（type + stem + options + answer）规范化后 SHA-256 生成，源作者无需配 ID，同一内容重复导入自动去重；解析 / 标签 / meta 的修改不影响身份，本质内容修改 = 新题（旧练习记录不迁移）。单选 `answer` 恰好 1 个 key；多选至少 2 个 key；`answer` 的 key 必须存在于 `options`；同套题题干不得重复。

## 身份与唯一性（去中心化约定）

- 全局身份 = `sourceId / set.id / 题目内容哈希`，无中心权威，靠命名空间链隔离。
- `sourceId`：全局唯一的来源标识（约定用域名反转或 UUID，如 `github:baiyigali/quiz-question-bank`）。不同来源的同名套题在 App 内互不干扰（落库按源命名空间隔离）。
- `set.id`：**源内唯一**即可，语义化 slug（如 `demo-core-v1`）。
- 题目：无需任何 ID 字段，App 端内容寻址自动生成。

版本与职责边界：
- `schemaVersion` 是唯一版本字段：index 与每套题各带一个，结构演进时升版本（App 当前只认 1）。
- 题目数据只有题目本身（题干/选项/答案/解析/标签/meta）。复习调度、间隔重复等是 App 端逻辑，不进题库协议；若将来需要按套题开关某类 App 端行为，走套题 `meta` 参数，不改题目结构。
- 演进方向（v2 参考 Moodle `quiz_slots` / `question_references`）：套题改为「题目引用清单 + 抽题规则槽」，支持智能组卷与题目版本钉扎；当前套题文件格式向前兼容。

## 如何新增一套题（两步）

1. 新建 `sets/<set-id>.json`，按上面的协议写题。
2. 在 `index.json` 的 `sets` 数组追加一行指针（绝对 URL）：

```json
{"id": "<set-id>", "title": "套题标题", "url": "https://raw.githubusercontent.com/baiyigali/quiz-question-bank/main/sets/<set-id>.json"}
```

提交推送到 `main` 后，App 里点「刷新」即可同步。
