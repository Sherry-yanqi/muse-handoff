# muse-handoff

独立的公开交接仓，只存放已经脱敏的 `muse_inbox_v1` JSON，供驾驶舱按路线 A 免密钥只读拉取。

This public repository stores **only** desensitized `muse_inbox_v1` handoff JSON. It is not a code repository, and it must never contain private or sensitive material.

## 允许存放

- `handoff/` 目录下的纯文本 JSON
- 字段仅限：`schema`、`task_id`、`version`、`result_text`、`sources`
- `sources` 里每一项只能有 `title` 和 `url`，且 `url` 必须是不带账号、口令或凭据参数的 `https://` 地址
- 单文件不超过 64 KiB；超限整件拒绝，不截断后提交

示例：

```json
{
  "schema": "muse_inbox_v1",
  "task_id": "muse-20261202-001",
  "version": "1",
  "result_text": "这里只放已经脱敏的公开结论。",
  "sources": [{"title": "公开来源", "url": "https://example.com/report"}]
}
```

## 严禁存放

- 个人隐私、身份证件、账单、订单、保单、伴侣或家庭信息
- 密钥、口令、Token、Cookie、私钥、API Key，或其他登录凭据
- 公司内部资料、未公开公告、私有仓库代码或内部路径
- 带用户名、密码或凭据参数的链接

发现误提交时，应立即删除对应文件并轮换可能暴露的凭据。本仓库的历史提交对公众可见，请在写入前完成脱敏检查。

## 目录

```text
handoff/    待拉取的 muse_inbox_v1 JSON
```

不要在其他目录放置交接文件。拉取端只会读取 `handoff/` 这一层。
