# Chat Web 微服务工程规约（仓库内置版）

## 适用范围与工程基准

- 本文件已经复制到每个仓库内，独立生效；根目录 `AGENTS.md` 已废弃，不再作为开发依据。
- 用户明确点名服务、仓库或目录时，只修改点名目标；不得因共享包联动、依赖检查或关联关系擅自改动其他项目。发布共享包后，只更新用户明确要求联动的消费服务。
- `chat-web-skyline-service` 是微服务工程结构、编码格式和命名方式的基准项目（原基准 `chat-web-account-service` 已下线）。
- `chat-web-base-schema` 由本仓库内更具体的 Schema 规则和 `docs/schema-conventions.md` 管理。
- 新建服务时先复制基准工程配置，再删除不需要的业务模块；不要重新发明一套工程格式。

## 工程与工具链

- 使用 Node.js 22、Yarn 1.22.22、NestJS 11 和 TypeScript。
- `tsconfig.json`、`tsconfig.build.json`、`nest-cli.json`、`.prettierrc`、`.gitignore`、`.gitattributes` 和 `.dockerignore` 与账号服务保持一致。
- 内部源码使用 `@/*` 路径别名；同一项目不要混用多套别名前缀。
- 统一使用 4 空格、无分号、单引号、`printWidth: 140`、无尾随逗号。
- 源码和脚本使用 UTF-8；Shell、YAML、Dockerfile 提交为 LF。
- 业务源码和配置文件必须编写清晰、必要的中文注释；新增配置项必须同步说明用途，修改或格式化时必须保留既有注释，不得删除、覆盖或改写；注释中不得出现真实密码、Token、私钥等敏感信息。
- 仓库 `.gitattributes` 必须用 `* text=auto` 配合 `*.ts`、`*.cjs`、`*.json`、`*.md` 等 `eol=lf` 固定行尾，`.prettierrc` 显式声明 `"endOfLine": "lf"`；Git 安装默认的 system 级 `core.autocrlf=true` 会把工作区检出成 CRLF，导致本地 `format:check` 报出与 CI 不一致的假失败。克隆或修改行尾规则后如需修正已检出文件，删除 `src`、`test`、`scripts` 目录再 `git checkout --` 重新检出即可，不要用 `prettier --write` 批量改写无关文件。

## 目录与文件命名

- 通用入口固定为 `src/main.ts` 和 `src/app.module.ts`。
- 业务或基础设施模块放在 `src/modules/<module-name>/`。
- 文件名使用小写 kebab-case，并使用职责后缀：
  - `*.module.ts`
  - `*.controller.ts`
  - `*.service.ts`
  - `*.middleware.ts`
  - `*.interface.ts`
  - `*.constants.ts`
  - `*.options.ts`
- 一个模块的接口、常量和配置构造分别放入对应后缀文件，不与实现类混放。
- 测试文件与被测文件同名并使用 `*.spec.ts`；禁止提交生成目录、依赖目录和真实 `.env`。

## TypeScript 与 NestJS 命名

- 类、接口、类型、枚举和装饰器使用 PascalCase。
- 变量、函数、方法、参数和实例属性使用 camelCase。
- 常量和注入 Token 使用 UPPER_SNAKE_CASE。
- 环境变量使用 UPPER_SNAKE_CASE，并优先添加所属服务或模块前缀，例如 `SKYLINE_*`、`GATEWAY_*`。
- NestJS 类使用明确职责后缀，例如 `SkylineService`、`GatewayController`、`NacosModule`。
- 禁止无意义的导出别名，例如 `export { TbSkylineUser as tbSkylineUser }`。
- 从同一 interface、dto、schema 或类型定义模块具名导入的标识符超过 3 个时，一律改为 `import * as XxxDto from ...` 命名空间导入（仅类型用途时使用 `import type * as XxxTypes from ...`）；`vue`、`naive-ui`、`vue-router` 等框架和组件库无论数量多少一律保持具名导入，禁止写成 `Vue.defineComponent()`、`NaiveUI.NButton` 这类命名空间调用。
- 日志、校验消息、Swagger 描述和面向维护者的错误信息使用中文；代码标识符使用英文。
- `if`、`else`、`for`、`while` 的执行体必须使用花括号，禁止省略花括号写成单行。例如禁止 `if (!key) throw new BadRequestException('对象键不能为空')`，必须写成花括号块。

## 模块边界

- 网关只负责统一入口、路由、认证基础能力、限流、日志和服务发现，不连接业务数据库。
- 业务服务独立管理数据库连接；TypeORM 必须保持 `synchronize: false` 和 `migrationsRun: false`，数据库和表结构由外部 Schema SQL 管理。
- TypeORM Entity、完整字段 DTO 和表 SQL 统一由 `chat-web-base-schema` 管理，业务服务只安装并使用该包。
- 数据库和表由外部 SQL 创建或变更，服务启动过程不得自动建表或改表。
- 本地运行和 Docker 部署的环境都是测试环境，Schema 增量 SQL（`sql/changes/*.sql`）可以直接在对应测试库执行，不需要等待人工确认；执行前确认连接的是本服务测试库，执行后核对表结构并在汇报中说明已执行的 SQL 文件。
- Nacos 相关代码统一位于 `src/modules/nacos/`，配置项命名在所有服务中保持一致。
- 所有公开微服务路由和跨域白名单统一维护在 Nacos `chat-web-gateway-service.yaml`；新增服务必须追加 `gateway.routes`，不在网关源码中硬编码新代理。
- Nacos 配置中的 `gateway.cors.allowedOrigins` 使用完整 HTTP(S) Origin，禁止填写带路径的 URL；生产环境不得使用 `*`。

## HTTP 接口与日志

- Controller 只使用 `GET`、`POST`；禁止 `PUT`、`PATCH`、`DELETE` 和 `/:uid`、`/:keyId` 等路径参数。
- `GET` 只通过 `query` 接收入参，`POST` 只通过 `body` 接收入参；入参字段超过 3 个时必须使用 `POST` 和 `body`。
- 多选配置必须使用数组字段并通过 `POST` `body` 传输，禁止逗号分隔字符串。
- 分页接口统一使用 `page`（从 1 开始）和 `size`（默认 50、最大 100），响应统一使用 `page`、`size`、`total`、`list`；禁止使用 `pageSize`、`items`、`records` 或 `rows` 作为同义字段。
- 路由使用单数业务模块和动作式后缀，例如 `user/resolver`、`user/column`、`role/update/menu`；Controller 方法使用与 `nest-platform-service` 一致的 `httpBase<Service><Action><Resource>` 风格。
- 服务间 Feign 查询接口必须同时提供单条和多条两个版本：单条命名为 `httpBase<Service><Resource>Resolver`，路由 `/<resource>/resolve`，入参使用单个主键（如 `{ keyId }`、`{ uid }`），返回单个对象，记录不存在时抛 `NotFoundException`；多条命名为 `httpBase<Service>Column<Resource>Resolver`，路由 `/<resource>/column/resolve`，入参使用主键数组（如 `{ keyIds }`、`{ uids }`），单次上限 100 个，返回数组，不存在的主键直接忽略。两个接口返回同一个摘要类型，并在 Schema 的 Feign 契约、客户端、服务端实现和测试中同步补齐；列表回显统一通过 Schema `feign-<service>.utils.ts` 中的 `append<Service><Resource>Options` 工具调用多条接口。基准为 `httpBaseSkylineUserResolver`/`httpBaseSkylineColumnUserResolver`、`httpBaseFinanceBrandResolver`/`httpBaseFinanceColumnBrandResolver`。
- 管理端 `src/api/**/modules/*.service.ts` 必须保持为干净的传输层：接口函数接收与后端协议一致的类型，只负责发起请求并原样传递 `query`/`body`，禁止在 API 层做参数归一化、字段改名、默认值注入、类型转换、响应映射或响应包装。
- 管理端页面字段与接口字段不一致时，转换、兼容和业务默认值必须放在页面/业务域层（如 composable、store 或业务 service）；不得在 API 文件中增加私有转换函数、Adapter 或隐式适配逻辑。服务端协议转换应放在 DTO/业务层。
- HTTP 服务统一接入 `chat-web-base-schema` 的请求上下文和请求日志中间件；日志必须包含请求 ID、方法、URL、状态码、来源、入参和耗时，并隐藏密码、Token 等敏感字段。
- Docker Compose 统一使用 `json-file` 日志驱动，单文件最大 `20m`、保留 `30` 个文件；排障和轮转验证命令写入各服务 `deploy/RUNBOOK.md`。

## NestJS 业务接口编码基准

- `chat-web-skyline-service/src/modules/sheet/` 和 `src/modules/organization/` 是菜单、组织模块的 Controller、Service、DTO、Utils Service 与 Module 组织方式基准；下列规则必须完整写入每个 NestJS 仓库自己的 `AGENTS.md`，不得只依赖本工作区文件。
- Controller 必须保持为薄协议层：只声明路由、权限、Swagger/Apifox 元数据，接收 `query`、`body`、当前身份或必要请求/响应上下文，并将参数原样交给同名 Service 方法；禁止解构/改名业务参数、补业务默认值、拼装业务响应、访问 Repository 或编写业务判断。设置 Cookie、响应头、重定向和流式响应等纯 HTTP 协议操作可以保留在 Controller。
- Controller 与对应 Service 的公开接口方法必须统一使用 `public async`，并采用 `httpBase<Service><Action><Resource>` 命名；两层方法名必须完全一致。Controller 不得调用 `create`、`list`、`findOne`、`update` 等另一套简写方法名。
- Controller 的 `GET` 只接收 `@Query()` DTO，`POST` 只接收 `@Body()` DTO；局部变量使用 `query`、`body` 或 `input` 等能够准确表达来源的名称，无请求 DTO 的接口不制造空 DTO。每个接口都必须使用 `ApiServiceDecorator` 完整声明请求来源、请求 DTO、响应 DTO、数组标识和中文说明。
- Service 负责业务编排和事务边界，公开接口方法必须添加简洁中文职责注释并显式声明 `Promise<...>` 返回类型；入参优先接收完整 DTO，不得要求 Controller 拆字段或做协议转换。DTO 在 Service 中统一使用 `import * as XxxDto` 归组引用。
- 分页查询统一返回 `PageResult<Entity>`，使用 `DataBaseService.builder` 构造 QueryBuilder，别名统一为 `t`；筛选、排序、分页和 `getManyAndCount` 应在同一 builder 回调内清晰完成。禁止在业务模块重复封装 QueryBuilder 或创建无意义 Repository Adapter。
- 实体查找、存在性校验、唯一性校验、归属校验、身份解析、树校验、锁表等工具方法必须放入同模块 `<module>.utils.service.ts`（例如 `template.service.ts` 的 `resolveCustomerKeyId`、`assertCustomerApp`、`assertCustomerTemplate` 对应 `template.utils.service.ts`），使用 `@Injectable()` 并由 Module 注册注入；主 Service 只保留用例编排，不得把这类工具方法留成 Service 的 `private` 方法。不得把仅调用一次且没有复用价值的简单业务步骤机械拆成工具类。
- 多步写操作、唯一性检查、层级结构调整和关联关系替换必须由 Service 明确建立事务；需要并发保护时通过 Utils Service 锁定相关数据，再执行校验和写入。
- 普通业务入参中可选字段的空值判断统一使用 `class-validator` 的 `isEmpty`、`isNotEmpty`；禁止编写 `input.xxx !== undefined && ...` 或用隐式 truthy/falsy 代替该类入参判空。只有必须区分“字段未传”和“显式传入 null”的三态更新字段可以直接判断 `undefined`，且必须保留该语义说明；实体查询结果、基础设施配置解析、布尔值判断、枚举比较和两个已确认非空值之间的相等性比较不受此限制。
- DTO 必须放在模块 `dto/` 目录，优先通过 `PickType`、`PartialType`、`IntersectionType` 复用 `chat-web-base-schema` DTO；分页 DTO 继承公共 `PageDto`。字段必须具备 Swagger 示例/说明、必要的类型转换和中文校验消息。
- Module 按 `imports`、`controllers`、`providers`、`exports` 组织；新增 Utils Service 必须注册到 `providers`。不得改变既有公开路由、权限、响应结构和业务语义来迎合代码格式。

## Git 提交规范

- 所有提交信息必须使用 Conventional Commits 类型前缀，格式固定为 `<type>: 中文摘要`；如需填写作用域，使用 `<type>(<scope>): 中文摘要`。
- `type` 只能使用以下类型：`init`（项目初始化）、`feat`（添加新特性）、`fix`（修复缺陷）、`docs`（仅修改文档）、`style`（仅调整格式或样式）、`refactor`（代码重构）、`perf`（性能优化）、`test`（增加或调整测试）、`build`（构建或依赖变更）、`ci`（持续集成或部署配置）、`chore`（工程工具或其他维护性变更）。
- 提交摘要、正文和脚注必须使用中文；类型前缀保留上述英文小写关键字，代码标识符、命令和版本号可按实际需要保留原文。
- Agent 完成代码修改后默认不得执行 `git commit`，改动保留在工作区供用户 review；只有用户明确说出“提交”“commit”或等价表述时才允许提交，且授权只对当次请求有效。不得因改动较小、验证已通过或为了汇报方便而自行提交。
- 用户说“提交代码”“提交”或等价表述时，含义是提交并推送到远程仓库：在当前业务分支（通常为 `developer`）执行 `git commit` 后必须紧接着 `git push origin <当前分支>`，不得只停留在本地 commit；“提交”不等于“发布”，不得因此执行 `npm run deploy`/`yarn deploy`、合并 `main` 或触发部署流水线。
- 每个提交应聚焦单一目的，摘要使用动词开头并准确说明影响范围，禁止使用 `update`、`modify` 等无意义描述或整句英文提交信息。
- 示例：`feat: 新增客户归属人筛选`、`fix: 修复 Nacos 服务注册失败`、`docs: 补充部署回滚说明`。
- 日常开发在 `developer` 分支进行；`main` 只接收来自业务分支的合并，不直接提交。
- 发布统一执行 `npm run deploy`：同步远端、按需递增版本号、推送当前分支、创建或复用指向 `main` 的 PR 并合并、再把当前分支快进到 `main`。不得手工拆成多条命令执行。
- 版本号由发布脚本维护：当前 `package.json` 版本号已经存在于 `main` 时递增补丁号并生成 `chore(release): vX.Y.Z` 提交；上一次发布失败、版本号尚未进入 `main` 时沿用同一版本号重试，不得因反复发布把版本号越推越高。
- 快进这一步不可省略。GitHub 的 Merge commit 会在 `main` 上新建一条合并提交，当前分支指针不会移动；不快进就会一直显示 behind，其他设备在同一分支上同步不到最新代码。
- `npm run deploy` 在 `main` 分支或工作区有未提交改动时直接失败；最后的快进只做 fast-forward，不产生新的合并提交，也不会改动文件。
- 禁止为了消除分支落后提示而把 `main` 反向合并进业务分支产生多余的合并提交。

## 配置、文档与部署

- Company 部署机和 `chat-server-company` Runner 已废弃；所有 Docker 服务只部署到当前主机 `chat-home-server`，不得再为 Company 创建部署任务、矩阵项或恢复等待队列。
- GitHub Actions 的 Self-hosted Runner 选择标签统一使用 `chat-home-server`，部署环境继续使用 `production-home`；每个仓库仍使用独立 Runner 注册和独立 `/opt/<repository-name>` 部署目录。
- 流水线只构建并发布一次完整 Git SHA 镜像，然后部署到 `chat-home-server`；不得保留无实际目标的多机器部署矩阵。
- `chat-home-server` 上的部署必须执行容器健康检查、部署后端点验证和失败自动回滚；历史废弃机器的配置仅作为变更记录保留，不得作为当前运行基线。
- 每个环境变量都必须同时写入 `.env.example`；部署变量还要写入 `deploy/.env.example` 并提供中文说明。
- `.env.example` 只作为配置项清单，值使用稳定示例或明确占位符；只要求配置项不缺失，不得为了同步某台机器的 Namespace ID、端口或其他真实运行值而反复修改示例文件。
- `.env.example` 只保留连接 Nacos 所必需的启动参数和当前机器特有的覆盖项；端口、业务连接、路由、跨域、限流、超时、发现分组及服务名称放入对应 Nacos YAML。
- 真实密钥、Token 和生产 `.env` 不得提交；构建密钥使用 BuildKit Secret 或 GitHub Actions Secret。
- 每个服务提供 `/health`，容器健康检查优先使用不依赖下游服务的 `/health/live`。
- 每个 HTTP 服务提供 Swagger；公开路由、环境变量和部署方式必须同步更新 README。
- Docker 容器使用非 root 用户；所有业务服务归属同一个 `chat-web-service` Compose 项目并接入 `chat-web-infrastructure` 外部网络。
- 各服务由独立 Compose 文件部署时禁止使用 `--remove-orphans`，避免部署一个服务时删除同组的其他微服务。
- 服务部署完成后，必须把部署结果推送到已接入的微信机器人：仓库名、版本号、流水线结果和失败原因。推送走当前 DSH Host 的主动投递接口 `POST http://127.0.0.1:<Host端口>/api/dsh-im/delivery/messages`，请求体为 `{ botId, targetId, text }`。端口以 Host 启动时显示的地址为准，当前为 `54302`，不要使用已失效的 `57372`。调用参数固定为 `botId` `wx_50e70c12ef3b276b79c5cbfb`、`targetId` `tgt_510631a97058c782`，对应 `C:\Users\admin\.dsh\integrations\dsh-weixin\workspaces.json` 中已保存的投递目标。机器人离线或接口不可达时在会话中说明，不得因此判定部署失败，也不得把凭据、Token 或密钥写进推送内容。

## 代码验证与分支规则

- 日常开发使用 `developer` 分支；新服务合并到 `main` 后触发构建部署流水线。
- 远程仓库只保留 `main`、`developer` 两个长期分支；需求开发使用的临时分支必须先合并到 `developer`，发布时同步合并到 `main`，两边合并并验证通过后立即删除临时分支（远程和本地），不得保留其他长期或已完成分支。
- 单个小功能、样式调整或普通缺陷修复完成后，只提交并推送到 `developer`，不得立即合并 `main` 或触发构建部署流水线；应累计一批已完成且验证通过的改动后统一发布。只有用户明确要求发布/部署，或确属需要立即上线的紧急修复时，才允许单独合并 `main` 并触发流水线。
- 至少执行格式检查、TypeScript 类型检查和 Nest 构建。
- Agent 为验证自行启动的本地服务、watch 进程、临时容器或端口监听，验证结束后必须立即关闭，并确认端口不再监听；不得留给用户手动清理，也不得因此重启或停止用户原本正在运行的进程。
- 涉及代理、数据库、服务发现或部署时，必须增加对应的运行级验证。
- 修改公共工程规约时，同步检查所有现有微服务，避免只修新项目而留下配置分叉。

## 版本号与发布

- `package.json` 的 `version` 是本仓库唯一维护的发布版本号，格式固定为 `MAJOR.MINOR.PATCH`。
- 日常开发、缺陷修复和合并 `developer` 时不得改动 `version`。
- 发布和部署必须由用户明确指令触发。用户未明确要求发布时，Agent 只能修改工作区代码（用户明确要求提交时才可提交并推送当前业务分支到远程），不得执行 `npm run deploy`、不得在未要求提交时推送 `developer`、不得创建或合并 PR、不得修改 `version`、不得打标签、不得触发任何部署流水线；完成改动后应汇报状态并等待用户决定是否发布。
- 「修复这个问题」「处理一下」「写入规约」这类改代码指令不包含发布授权；只有用户说出发布、部署、上线、合并 main 或等价表述时才视为授权，且该授权只对当次请求有效，不得延续到后续请求。
- 用户授权范围内的仓库才允许发布。不得因为存在依赖联动就自行扩大到其他仓库，确有联动需要时先向用户说明再等待确认。
- 只有用户明确要求发布/部署并合并 `main` 时才变更版本号。每次发布必须自增一个修订号（小版本），规则与 `chat-web-base-schema` 一致：
    - 以当前 `package.json` 版本和已发布版本中的较大者为基准
    - 已发布版本：共享包核对 GitHub Packages；其他仓库核对 git tag `vX.Y.Z`
    - 若当前版本尚未发布，则直接使用当前版本
    - 若当前版本已发布，则 `PATCH + 1`（例如 `1.0.0` → `1.0.1`）
    - 当 `PATCH` 达到 `99` 时进位：`MINOR + 1` 且 `PATCH` 归 `0`（例如 `1.0.99` → `1.1.0`）
    - 不得发布已经存在的版本号，不得跳号、降版本或使用预发布标签
- `chat-web-base-schema` 由 `main` 上的 Publish 流水线自动计算版本、发布到 GitHub Packages、回写 `package.json` 并打 `vX.Y.Z` 标签；Agent 不得在本地修改共享包版本号，也不得执行 `npm publish`。
- 其他服务和管理端在合并 `main` 发布前，由 Agent 将 `package.json` 的 `version` 改为下一个修订号，提交信息使用 `chore(release): vX.Y.Z`，并同步打 `vX.Y.Z` 标签；Docker 镜像仍按 Git SHA 构建部署。

## 本仓库专属补充规约

以下规则在通用规约基础上适用于本仓库；如涉及本仓库专属边界，以本节的具体约束为准。

### 本仓库工程补充规则

- 使用 Node.js 22、Yarn 1.22.22、Vue 3、TypeScript 和本仓库锁定的 Naive UI 依赖；源码使用 UTF-8，Shell、YAML 和 Dockerfile 使用 LF。
- 统一使用 4 空格、无分号、单引号、`printWidth: 140`、无尾随逗号；内部源码统一使用 `@/*` 路径别名。
- 文件名使用小写 kebab-case；组件、类型和类使用 PascalCase，变量、函数和实例属性使用 camelCase，常量使用 UPPER_SNAKE_CASE。
- 页面接口只使用 GET、POST；GET 使用 query，POST 使用 body；多选参数必须是数组，禁止使用 `/:uid` 等路径参数。
- 面向用户的提示、校验、接口文档和维护错误信息使用中文，代码标识符使用英文。
- `.env.example` 只列出启动所需参数和明确占位符；真实密钥、Token、私钥和生产 `.env` 不得提交。
- 涉及接口、代理或部署的改动必须完成对应运行级验证；每次改动至少执行格式检查、TypeScript 类型检查和前端构建。

### 页面样式

- 能用 UnoCSS 原子类表达的样式必须使用原子类，写在模板 `class` 上。
- 禁止为间距、布局、字号、颜色、圆角、边框等原子类已能表达的样式再写 scoped CSS、全局 CSS 或等价内联 style。
- 只有原子类无法表达的部分才允许写 scoped CSS，例如复杂伪元素、关键帧动画、第三方组件深层选择器。能用真实元素替代伪元素的，优先用原子类。
- 多处重复的原子类组合写入 `uno.config.ts` 的 shortcuts，不要复制大段自定义样式。

### 组件与主题

- 能使用项目通用组件或 Naive UI 组件时必须优先使用，禁止用原生标签和自定义样式重复实现按钮、标签、卡片、输入框、进度条、代码块等已有组件。
- 颜色、边框、背景和文字层级必须走 Naive UI 现有主题变量或组件的 type、depth，禁止写死只适用于亮色或暗色的色值。
- 页面必须同时兼容亮色和暗黑模式。切换主题后，背景、文字、边框和状态色都要跟随主题，不得出现对比度失效。

### 部署变更记录

任何会影响 Docker 构建、站点启动、反向代理、端口、TLS、健康检查、Runner、部署目录或外部网络的修改，都必须在同一次改动中更新 `deploy/CHANGELOG.md`。

变更记录至少包含：日期、影响机器、关联版本、变更内容、机器侧操作、验证命令和回滚方法。禁止在文档中记录密码、Token、私钥、证书私钥或完整 `.env`。

排障命令和当前运行基线维护在 `deploy/RUNBOOK.md`。

### API 请求定义

- `src/api/**/modules/*.service.ts` 以 `src/api/modules/deploy/modules/datetask.service.ts` 为基准；API 文件只负责 HTTP 传输，每个接口函数保持单一职责，使用与后端协议一致的明确请求和响应类型，不新增专用的 `*.adapter.ts` 文件。
- 所有分页页面统一使用 `page`、`size` 请求字段和 `page`、`size`、`total`、`list` 响应字段；禁止在 API 层兼容或转换 `pageSize`、`items`、`records`、`rows`。
- 请求和响应类型必须直接描述后端接口协议；不得用 `Omix`、`any` 或其他宽泛类型掩盖页面字段与接口字段的差异。
- 每个接口函数应只发起一次 `request`，使用完整的字面量接口路径并显式声明 `method`，将调用方传入的 `params`/`data` 原样发送；禁止在 API 层做参数转换或响应适配，包括字段改名、`Number`/`String`/`Boolean` 类型转换、默认值注入、分页裁剪、数组重组、`map` 映射、响应包装和私有转换函数。
- GET 请求只通过 `params` 传递查询参数，POST 请求只通过 `data` 传递请求体；无入参时不添加空 `params` 或空 `data`。
- API 函数按 `httpBase<Service><Action><Resource>` 风格命名并添加中文职责注释，例如 `httpBaseSystemColumnDatetask`、`httpBaseSystemCreateSheetResource`。
- 接口统一使用 `export function` 声明，禁止写成 `export const xxx = (data: Omix) => {}` 箭头函数形式。
- `request` 入参一律展开为多行，每个字段独占一行并按 `url` → `method` → `params`/`data` 排序；禁止写成 `return request({ url: ..., method: ..., data })` 单行形式。
- `url` 直接写完整字面量路径，使用单引号，禁止抽取 `const XXX_API = '/api/...'` 常量再模板拼接，保证全文可直接搜索到接口路径。
- 每个接口函数上方使用 `/**中文职责**/` 单行注释，前后不加空格、句尾不加句号。
- 页面字段兼容、请求体转换和响应适配必须放在页面/业务域层（如页面 composable、store 或业务 service）处理；接口字段应通过请求/响应 DTO 或类型定义明确表达，API service 不得承担业务规则和数据加工。历史 API 文件在相关需求修改时按此规则逐步整理。

### 页面按钮权限

- `useColumnService` 的 `actions` 只登记表格操作列（`col_command`）内的按钮权限，例如编辑、删除、克隆；`showCommand` 依据 `actions` 中的全部权限计算，混入非操作列按钮会导致操作列显示错误。
- 顶部新增、导入、导出等不属于表格操作列的按钮，直接在 `common-base-authorize` 上写完整权限 key，例如 `<common-base-authorize key-name="chat:finance:frozen:sms:create">`，不得登记到 `actions`。
- 按钮权限 key 必须逐个写全，禁止通过遍历或字符串拼接生成。

### 自动发布与部署

- 用户已经明确要求完成发布或部署时，Agent 必须自行完成验证、提交、推送、创建 PR、合并和流水线跟踪，不得把这些步骤转交给用户；该条只在用户已授权发布的前提下生效，不构成主动发布的依据。
- 机器侧的云端证书、WireGuard 和 SSH 配置由 Agent 按 `deploy/RUNBOOK.md` 完成；证书私钥和 SSH 私钥只能保存在部署机器或 GitHub Secret，不得提交到仓库或输出到日志。
- 只有权限、认证、分支保护、目标机器不可达或持续失败的 CI 确实阻止自动完成时，才请求用户介入。

### 云端部署

- `chat-web-base-manager` 只部署到云服务器 `47.119.21.228`，开发机上的同名 Docker 容器和本地域名入口均视为废弃，不得恢复。
- 生产访问地址固定为 `https://chat.lisfes.cn`。云端 Nginx 负责 TLS、静态资源和 `/api/*` 到 WireGuard 本机 Gateway 的转发。
- 流水线只构建一次完整 Git SHA 镜像并部署到云端 `/opt/chat-web-cloud` 的 `chat-web-cloud-nginx` 容器；Nacos 等基础设施由云端基础设施 Compose 独立维护。
- 云端部署必须执行健康检查并支持失败自动回滚；运行基线、初始化、验证和回滚操作维护在 `deploy/RUNBOOK.md`。
