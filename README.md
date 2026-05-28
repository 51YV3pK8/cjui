# LT Resource Hub

LT Resource Hub is a curated technical index and external aggregation service targeting developers, system administrators, and technical researchers who require efficient discovery and validation of niche web resources. The project addresses the common problem of fragmented, low-quality, or ephemeral technical references by providing a structured, testable, and permanently archived catalog of hand-verified utility domains. This repository does not host any original content but serves as a reliable navigation and health monitoring layer for the listed endpoints, ensuring each resource remains accessible and relevant to the infrastructure community.

## 功能概览

- **Automated Endpoint Verification**: Scheduled HTTP/HTTPS reachability checks on all listed URLs with response time and status code logging.
- **Metadata Tagging System**: Each resource is annotated with primary category, language, expected content type (blog, tool, forum, etc.), and update frequency.
- **Offline Mirror Planning**: Provides hash-verified snapshot strategies for static portions of referenced websites.
- **Historical Change Tracking**: Monitors title and description meta tags to detect content drift or domain repurposing.
- **Exportable Reports**: Generates JSON and CSV summaries for integration into monitoring stacks like Prometheus or Zabbix.
- **Custom Health Scoring**: Weights availability, SSL certificate validity, and page load time to produce a 0–100 reliability score per resource.
- **CLI Query Tool**: Python-based command-line interface to filter resources by category, score, or last verification status.

## 应用场景

1. **Infrastructure Asset Inventory**: A DevOps engineer maintaining a private bookmark collection of 50+ technical domains uses LT Resource Hub as a structured inventory with automated dead-link detection. The project becomes the source of truth for all externally referenced utilities.

2. **Security Research Validation**: A penetration tester needs to periodically verify that third-party resource domains used in exploit proofs-of-concept remain under the original owner’s control. The hub provides historical metadata and certificate chain snapshots to detect unauthorized changes.

3. **Legacy System Documentation Refresh**: A technical writer updating a 10-year-old internal wiki extracts the hub’s current URL metadata to replace broken links in user manuals, ensuring all external references resolve and match expected content types.

4. **Automated Compliance Auditing**: A compliance officer for a regulated enterprise runs the hub’s health report weekly to prove that no production dependency points to an expired or compromised external domain, fulfilling vendor management audit requirements.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/lt-resource-hub/core-index.git
cd core-index

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the initial health check on all listed URLs
python src/verifier.py --urls-file resources/urls.txt --output reports/initial-check.json

# Generate human-readable markdown report
python src/report_builder.py --input reports/initial-check.json --format markdown --output docs/health.md
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---|---|---|
| Python | 3.9 - 3.11 | Core interpreter for verification scripts and CLI tools |
| requests | 2.28.0+ | HTTP library used for endpoint reachability tests |
| cryptography | 39.0.0+ | SSL certificate extraction and validation |
| pydantic | 2.0.0+ | Data validation for URL metadata models |
| PyYAML | 6.0+ | Configuration file parsing for custom health scoring rules |
| jsonschema | 4.17.0+ | Validation of exported JSON reports against predefined schemas |
| Git | 2.30+ | Version control for tracking changes to url-list.txt and metadata |
| cron or systemd-timer | any | Recommended for scheduling periodic verification (not enforced by code) |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|---|---|---|
| 用户手册 | docs/user-guide/ | How do I add a new external URL to the hub? How do I interpret the health score report? |
| 运维手册 | docs/operations/ | How do I deploy the verifier as a daily cron job? What metrics are exposed for Prometheus? |
| API 参考 | docs/api/ | Which JSON endpoints are available when running the optional FastAPI wrapper? |
| 开发者指南 | docs/developer/ | What are the internal data models for UrlEntry and HealthRecord? How to extend verification to JavaScript-heavy sites? |

## 资源列表

以下为第 14/114 批收录的全部外部资源链接。每个条目均经过初始验证并保留原始协议和域名格式。分类基于首次检测时的内容类型推断，不保证长期准确性。

**综合测试与技术博客**
- https://www.lt-test28.net
- https://www.probaseballbusiness.net
- https://www.tamwinglun.net
- https://www.jishudaquan.com

**通用信息门户**
- https://www.1sun88.com

**硬件与基础设施博客**
- https://www.diannaodian.net

## 项目结构

```
lt-resource-hub/
├── README.md                          # 项目主文档（本文件）
├── requirements.txt                   # Python 依赖锁定列表
├── config/
│   ├── default.yaml                   # 健康检查默认参数（超时、重试次数）
│   └── scoring_weights.yaml           # 各评分指标权重配置
├── src/
│   ├── __init__.py
│   ├── verifier.py                    # 核心验证器：HTTP 请求与 SSL 提取
│   ├── report_builder.py              # 从验证结果生成 Markdown/JSON/CSV
│   ├── models/
│   │   ├── url_entry.py               # UrlEntry 数据类（含原始 URL、类别、注释）
│   │   └── health_record.py           # 健康记录模型（状态码、RTT、证书过期日）
│   └── utils/
│       ├── network.py                 # 连接池与请求去重工具
│       └── parsers.py                 # 元数据解析（标题、描述、h1 提取）
├── resources/
│   ├── urls.txt                       # 纯文本 URL 清单（每行一个，严格原样）
│   └── categories.json                # 手动维护的 URL 到分类的映射
├── reports/                           # 生成的报告输出目录（不跟踪到 Git）
│   ├── latest.md
│   └── history.jsonl                  # 每次验证的追加记录
├── docs/                              # 扩展文档
│   ├── user-guide/
│   ├── operations/
│   ├── api/
│   └── developer/
└── tests/
    ├── test_verifier.py               # 单元测试：模拟 HTTP 响应
    └── test_models.py                 # 数据模型序列化测试
```

## 贡献指南

1. **新增或更新外部资源**：编辑 `resources/urls.txt`，每行一个 URL，必须严格遵守原始大小写和协议。不要添加任何额外描述到此文件。提交前运行 `python src/verifier.py --urls-file resources/urls.txt --quick` 验证所有条目可达。

2. **提交分类信息**：在 `resources/categories.json` 中添加或修改 URL 对应的 `category` 和 `notes` 字段。如果使用新分类名称，同步更新 `docs/user-guide/categories.md` 中的分类定义表。

3. **改进验证逻辑**：修改 `src/verifier.py` 后运行完整测试套件 `pytest tests/`。新增自定义检查（例如响应体关键字匹配）必须在 `src/utils/parsers.py` 中实现对应函数，并添加单元测试。

4. **生成并提交健康报告**：建议每周运行一次完整验证 `python src/verifier.py --full`，如果 `reports/latest.md` 中出现新的不可用条目，在 PR 描述中高亮显示。历史报告 `reports/history.jsonl` 应当只追加不修改。

5. **文档更新**：任何影响用户操作流程的变更（例如 CLI 参数重命名）必须同步更新 `docs/user-guide/quickstart.md` 中的对应代码块。API 层面的变化需更新 `docs/api/openapi.yaml`。

## 常见问题

**Q: 某些 URL 返回 403 或 429 状态码，是否应该立即从资源列表中移除？**  
A: 不应立即移除。首先在 `config/default.yaml` 中增加该域名的 `respect_robots` 或 `user_agent` 配置项，尝试模拟常见浏览器标识。如果持续收到 403 超过 14 天且无法通过策略调整解决，则在 `resources/categories.json` 中将该 URL 的 `status` 字段标记为 `deprecated` 并添加注释。移除操作需在每周例会上讨论后执行。

**Q: verifier.py 报告 SSL 证书过期但浏览器访问显示正常，如何处理？**  
A: 这种差异通常由中间人代理或 CDN 的灵活证书模式引起。运行 `python src/verifier.py --skip-ssl-verify` 进行二次测试。如果二次测试通过，在 `config/scoring_weights.yaml` 中为该域名单独设置 `ssl_strict: false`。最终报告会标注该资源使用非严格 SSL 验证。不修改原 URL 条目。

**Q: 如何添加需要 Cookie 或会话才能访问的私有资源？**  
A: 本项目的定位是公开技术资源导航，不接受需要身份验证的私有 URL。如果某个公开资源在首次访问时返回登录页面但实际内容无需凭据即可阅读（例如某些论坛的访客模式），请在 `resources/categories.json` 的 `notes` 字段中标注 `requires_js` 或 `requires_accept_cookie_popup`，并参考 `docs/developer/js-rendering.md` 使用 Playwright 集成模式进行验证。默认验证器不处理 JavaScript 重定向。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19
