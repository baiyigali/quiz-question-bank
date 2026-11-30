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
      "id": "q1",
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

校验规则：单选 `answer` 恰好 1 个 key；多选至少 2 个 key；`answer` 的 key 必须存在于 `options`；同套题题干不得重复。

## 如何新增一套题（两步）

1. 新建 `sets/<set-id>.json`，按上面的协议写题。
2. 在 `index.json` 的 `sets` 数组追加一行指针（绝对 URL）：

```json
{"id": "<set-id>", "title": "套题标题", "url": "https://raw.githubusercontent.com/baiyigali/quiz-question-bank/main/sets/<set-id>.json"}
```

提交推送到 `main` 后，App 里点「刷新」即可同步。
