# 口令风险核对与设备授权接续

本机身份服务、机构检查方和设备授权台的演练记录。记录中没有实际登录口令、真实泄露材料或可拿去比对的口令派生值。

## 联调资料

`inputs/` 中每份 JSON 以该来源自己的记录编号为键。记录编号作用于对应来源，检测时可同时查询原始编号与业务引用。相关内容均为合成，回环只读来源用于本机开发。

- `accounts.json`。domain 与 account 构成域内账号，password_epoch 区分独立口令。核对记录使用不透明引用，标注所核验的身份、通道和版本。可信登录事实与独立恢复事实分别登记。demo_password 是仅供本机演练人工输入的虚构口令。不同域即使采用相同的账号编号和版本名，也使用各自的记录。
- `checker.json`。checked_ref 是演练核对请求引用，只能按一次特定请求查。report 的 verdict 包括 matched、clear、unavailable。trusted_for_s 是检查方愿意为本次明确结论负责的最长期限。rewrite 的 target 标识被正式纠正的结论。版本及域为响应的一部分。 requests 记录本机受控核对端收过的模拟调用，供联调身份服务和检查端使用。checked_ref 只在域内标识请求，request_record 可指定合成资料中调用记录的独立索引。双检查中的两个响应指向同一个待设置意图与原口令代次。
- `policy.json`。版本准备与生效分开报告。required_at 指此时起设备操作要求当前可用检查。允许接续普通工作的秒数由机构证据有效期和本地约定共同约束。
- `equipment.json`。能力授予产生独立记录。使用能力或重查能力需要当前域和口令状态，历史设备申请仍可按实际发生时的依据回查。

## 运行

使用 CPython 3.11。查看来源或读取一项观测。

```bash
python3 source_reader.py show
python3 source_reader.py show accounts initial
python3 source_reader.py serve --port 8172
```

读取端只监听回环地址。使用 `GET /observations` 列出来源，`GET /observations/{source}` 读一份原始资料，`GET /observations/{source}/{record}` 取一项记录。未登记的来源或记录返回 404。通过 `--inputs` 可以连接另一组相同格式的本地资料。

执行资料与联调入口检查。

```bash
python3 -m unittest discover -s tests -v
```
