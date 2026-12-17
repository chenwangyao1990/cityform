# 城序智能 API · CityForm Assistant API

**RC8 创作者公测版 · Windows 桌面版**　[English](#english)

## 如何开通

1. 在「创作者社区」扫码联系作者，私下分享一张自己有权公开的城序作品。请先遮盖客户信息、坐标和个人信息。作者提供有期限的试用账号和密码，无需提供模型密钥、工程源文件或本机密码。基础创作和本地规则不要求分享。
2. 登录本机管理员工作区，打开「模型配置 → 本机只读 API」。填写作者签发的试用账号和密码，点击「登录并激活」。离线验证通过后在当前工作区显示有效期。访客无法激活。失效后请重新联系作者。
3. 按需要选择下方一种方式。**试用密码、模型 API Key、本机只读令牌是三个独立凭证**。请分开保管，不要粘贴到对话、反馈、仓库或工单。

## 让城序调用自己的模型

在「模型配置 → 外部模型」选择「自定义 · OpenAI 兼容」。填入支持工具调用的模型 ID（如 `vendor/model`）、完整的公网 HTTPS Chat Completions 请求地址（如 `https://gateway.example.org/v1/chat/completions`）及该地址专用的 API Key。地址不能带账号、密钥、查询参数或片段。核对发送范围、服务条款与费用并勾选确认。测试会发出一次可能计费的短请求，保存只写本机。Windows 使用当前系统用户的加密保护，密钥不写入工程。更换地址时须重填密钥。自定义服务及第三方网关需要有效的试用授权，内置官方接口可沿用。

服务商会收到调用所需的密钥和请求内容，可能包括当前问题、最近对话、选中对象摘要及你确认的附件。仅使用可信服务和有权外发的资料。模型输出可能有误，应用修改及交付前须自行复核。用户自行管理服务商关系、账单、凭证与授权，并对自己的使用及传播行为负责。各方依法承担相应责任，本说明不免除任何依法不得免除的责任。[《中华人民共和国民法典》第 496、497、506 条](https://www.court.gov.cn/zixun/xiangqing/233181.html)

## 让自己的本机助手读取工程

先保存目标工程。打开「本机只读 API」，核对授权范围，按需勾选匿名明细，再勾选授权并点击「生成只读令牌」。复制本次令牌和界面显示的本机端口。**仅限同一台电脑上的非浏览器客户端**。不要转发端口，不要上传令牌给云模型。用下方 Python 示例在本机读取，再自行决定可向助手提供哪些返回值。

- 默认仅共享当前已保存版本的汇总，含隐藏图层。授权后其他工程、之后的编辑和新版本均不会加入。需要新数据时重新生成令牌。
- 仅保存一份授权，30 分钟有效，每分钟最多 60 次。新授权替换旧授权。点击「立即撤销授权」、退出本机账户或重启服务可提前终止。试用过期后也无法继续访问。已读取的数据可能被第三方保留或转发，撤销不能收回。
- 本机接口不提供写入、真实编号、对象名称、地理坐标、文件、聊天记录或模型密钥。几何尺寸和汇总仍可能有识别性。请仅授权可信助手，使用后清理剪贴板。

## English

**RC8 creator beta · Windows desktop**

Contact the author through the Creator Community QR code. Privately share a CityForm image you have the right to show, with personal information, client details and coordinates removed. The author provides time-limited trial credentials. Basic creation and local rules require no sharing. Sign in as the local administrator, open Model settings (模型配置) → Local read-only API (本机只读 API) and use 登录并激活 to activate offline in this workspace. Guests cannot activate. The expiry date appears after activation. Keep the trial password, provider API key and read-only token separate. Never send them to the author, a chat, a feedback form or a repository.

### Connect your own provider

Choose 外部模型 → 自定义 · OpenAI 兼容. Enter a tool-capable model ID such as `vendor/model`, the full public HTTPS Chat Completions endpoint such as `https://gateway.example.org/v1/chat/completions` and a dedicated provider key. Keep credentials, query strings and fragments out of the URL. Review the recipient and costs, then check the acknowledgement. Testing sends a potentially billable request. Saving is local. Windows protects saved keys for the current OS user and excludes them from projects. Enter a new key when changing endpoints. Custom providers and third-party gateways require activation. Built-in official endpoints remain available.

Your chosen provider receives the key and request data, which can include your question, recent conversation, selected-object summaries and confirmed attachments. You manage provider fees, credentials and permission to disclose data. Verify output before applying or distributing it. You are responsible for your use and distribution. Each party retains its legal obligations, including any liability that cannot be excluded by law.

### Let a local assistant read a saved project

Save your project and open 本机只读 API. Review the scope, optionally enable object details, check the authorization box and press 生成只读令牌. Copy the one-time display of the token and note the port. Only non-browser clients on this computer can use it. Keep the token local. Do not forward the port. Clear your clipboard afterwards. Only pass authorized results to your assistant.

One grant covers one saved revision, including hidden layers. Later edits and project switches do not change it. Grants expire after 30 minutes and allow 60 requests per rolling minute. Issuing another grant replaces the previous one. Revoke with 立即撤销授权, sign out or restart the service. An expired trial blocks reads. Revocation cannot recall data already copied. Dimensions and summary statistics may still identify a project. There are no write, file, location, name, original ID, chat or key endpoints.

## 请求示例 / Local example

Python 3 · 使用界面显示的端口，令牌仅在本机终端隐藏输入。Use the displayed port and enter the token in a local terminal.

```python
import getpass
import http.client
import json

port = int(input("CityForm port > "))
token = getpass.getpass("Read-only token > ").strip()

def read(path):
    conn = http.client.HTTPConnection("127.0.0.1", port, timeout=5)
    try:
        conn.request("GET", path, headers={"Authorization": "Bearer " + token})
        response = conn.getresponse()
        if response.status != 200:
            raise RuntimeError(f"CityForm HTTP {response.status}")
        return json.load(response)
    finally:
        conn.close()

scene = read("/assistant/v1/scene")
print(scene)
if scene["objectsEnabled"]:
    print(read("/assistant/v1/objects?type=building&offset=0&limit=10"))
```

## 接口字段 / Reference

Use `Authorization: Bearer <token>` on every GET to `http://127.0.0.1:<port>`. No cookies, browser origin, forwarding headers or token in the URL. Responses are JSON.

| GET | 字段 / Fields |
| --- | --- |
| `/assistant/v1/scene` | `revision`, `unit` (m), `includesHidden`, `count`, `counts` by type, `objectsEnabled`, `buildings` with `count`, `maxHeight`, `meanHeight`. 无建筑时高度为 null / Heights are null when there are no buildings. |
| `/assistant/v1/objects` | 需勾选明细 / Requires explicit detail consent. Returns `revision`, `unit`, `total`, `offset`, `items`. Each item has `alias`, `type`, `width`, `height`, `depth`. 尺寸已含比例，未计算转后包围盒 / Scaled local dimensions before rotation. Aliases are per revision. |

Only `objects` accepts optional parameters. `type` ∈ `building`, `road`, `water`, `terrain`, `facility`, `tree`, `other`. `offset` = 0–999999 (default 0). `limit` = 1–100 (default 50). No duplicate keys.

| HTTP | 处理 / Action |
| --- | --- |
| 400 | 检查分页、类型及参数 / Check parameters. |
| 401 | 令牌缺失、无效、失效或已撤销 / Check the token or request a fresh grant. |
| 403 | 检查本机客户端、授权范围和试用有效期 / Check client, scope and activation. |
| 405 | 只支持 GET / Use GET. |
| 429 | 暂停至少一分钟再请求 / Pause for at least a minute. |
