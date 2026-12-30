# meerkat-config-template

Meerkat 部署实例的配置仓库模板：[Meerkat](https://github.com/mouriya-s-lab/meerkat) 的议会（`services/council`）、仓库问答（`services/qa`）、控制台（`apps/console`）与 omp-dispatch 的配置，以及使用公开 GHCR 镜像的三个 Docker Compose Stack。用 GitHub 的 **Use this template** 生成实例仓库，再填入下面的占位。

## 填写占位

占位写作 `<名字>`，都不是可用的值：`<project-number>` 不能解析为数字，其余占位在程序访问 GitHub、模型或主机时失败。`grep -rn '<[a-z-]*>' --include='*.yaml' .` 列出剩下的占位。

| 占位 | 含义 | 出现位置 |
|---|---|---|
| `<owner>` | 议题、代码、设计与配置仓库所在的 GitHub owner | `shared/repos.yaml`、`qa/prewarms.yaml`、`qa/routing.yaml`、`meerkat/meerkat.yaml`、`stacks/meerkat-web/compose.yaml` |
| `<agenda-repo>` | 议会读写议题的议程仓库 | `shared/repos.yaml` |
| `<project-number>` | `<owner>` 下承载议题的 GitHub Project 编号，字段见 `shared/project.yaml` | `shared/repos.yaml` |
| `<code-repo>`、`<design-repo>` | 仓库问答负责检索与答疑的代码仓库与设计仓库 | `shared/repos.yaml`、`qa/prewarms.yaml`、`qa/routing.yaml` |
| `<code-repo-checkout-on-operator-mac>` | 代码仓库在操作员 Mac 上的检出目录，omp-dispatch 在这里启动实现会话 | `shared/repos.yaml` |
| `<config-repo>` | 由本模板生成的实例仓库名；Meerkat 的配置页向它提交改动 | `meerkat/meerkat.yaml`、`stacks/meerkat-web/compose.yaml` |
| `<model>` | 模型 id（omp 为 `provider/model`，Antigravity 为 `agy/<modelId>[:<effort>]`），议会席位、仓库访问与仓库问答预热/路由使用 | `council/seats.yaml`、`council/repo-access.yaml`、`qa/prewarms.yaml`、`qa/routing.yaml` |
| `<host>` | 运行三个 Stack 的 Docker 主机，在局域网或 mesh 上的地址 | `meerkat/meerkat.yaml`、`dispatch/delivery.yaml` |
| `<operator-mac-address>` | 操作员 Mac 在 mesh 上的地址；web 版的 `/dispatch/*` 转到它的 47593 端口 | `stacks/meerkat-web/compose.yaml` |
| `<council-hook-hostname>` | 议会 webhook 的公网 HTTPS 主机名，反向代理或隧道把 `/webhook` 回源到 `app:7420` | 下方 Webhook 配置说明 |

`qa/prewarms.yaml` 与 `qa/routing.yaml` 各列一个代码仓库和一个设计仓库；仓库更多时按同样的形状加条目。

## 目录

| 路径 | 内容 | 读者 |
|---|---|---|
| `shared/` | `repos.yaml`、`project.yaml` | 所有程序 |
| `council/` | 议会配置、席位、仓库访问与 omp 提示词 | `meerkat-council` |
| `qa/` | 仓库问答角色、预热会话、路由与 omp 提示词 | `meerkat-qa` |
| `meerkat/` | `meerkat.yaml`（配置仓库与读者、各端地址、刷新与筛选）、`theme.json`（设计 token） | Meerkat（macOS 版以 `MEERKAT_CONFIG_DIR` 指向实例仓库检出；web 版由 Stack 挂载） |
| `dispatch/` | 交付设置 | `omp-dispatch`（插件设置 `meerkatConfigDir` 指向实例仓库检出，`omp plugin config set omp-dispatch meerkatConfigDir <path>`） |
| `stacks/<stack>/compose.yaml` | Stack `meerkat-qa`、`meerkat-council`、`meerkat-web` | Docker Compose / Stack 编排器 |

Stack 把 `shared/` 和各自的配置目录只读挂进容器，配置变更随 Stack 重新部署生效。

`council/omp/config.yml`、`qa/omp/config.yml` 设 `defaultThinkingLevel: low`；仓库问答的检索会话从预热会话分叉并沿用预热会话的思考级别，所以改动这一项并重新部署后，要对每个预热会话重新预热（`POST /v1/prewarms/{id}/rewarm`）才生效。

两份 omp 配置同时设 `providers.streamFirstEventTimeoutSeconds: 20`：omp 等待模型网关的首个流事件超过 20 秒即中止该请求并重试。默认的 300 秒会让网关偶发的数十秒首字节停顿变成议会与仓库问答会话干等，直到 `sessionTimeoutSeconds`（300 秒）耗尽。

`council/runtime.yaml`、`qa/runtime.yaml` 的 `omp.profile` 指定命名 omp profile，容器启动时把对应的 `omp/config.yml` 写入该 profile。omp 会话可用的工具由两份 `omp/config.yml` 限制；`council/seats.yaml`、`qa/qa.yaml` 的 `tools` 只作用于 `agy` 会话。改动 `qa/omp/config.yml` 并重新部署后，要对每个预热会话重新预热。

`council/council.yaml` 与 `qa/qa.yaml` 的 `launchLink` 取同一个值：议会与仓库问答建出的实现 issue 里的启动链接指向同一个 omp-dispatch，改 dispatch 的地址或前端时两处一起改。

## Meerkat Web

`meerkat-web` Stack 运行公开镜像 `ghcr.io/mouriya-s-lab/meerkat-web:latest`：镜像含 Meerkat 的 web 站点与 `apps/console/deploy/Caddyfile`，不含配置与凭据。compose 把实例仓库检出的 `meerkat/`、`shared/` 只读挂到 `/config/meerkat`、`/config/shared`（`CONFIG_DIR=/config`），页面启动时从 `/config/*` 读取，配置改动随 Stack 重新部署、刷新页面生效。站点在 `http://<host>:8088/`，即 `meerkat/meerkat.yaml` 的 `targets.web` 所指的源。

Meerkat 的配置页把改动提交到实例仓库 `main`（`config.repo`、`config.branch`）。web 版经 Caddy 的 `/gh/*` 转发 GitHub API：读请求放行，写请求只放行对 `CONFIG_REPO` 的 contents `PUT`，其余写入一律 `403`。`/council/*` 与 `/qa/*` 分别反代到本机的 `COUNCIL_URL` 与 `QA_URL`。dispatch 的配置校验也走站点同源代理：`targets.web.dispatch` 为 `http://<host>:8088/dispatch`，Caddy 把 `/dispatch/*` 转给 `DISPATCH_URL`，即操作员 Mac 上 omp-dispatch 校验监听器（omp-dispatch 的 `configCheckHost` 设为 `0.0.0.0` 才能从 mesh 访问）；macOS 版直连 `127.0.0.1:47593`。

## 部署与凭据

三个 Stack 直接拉取 `mouriya-s-lab/meerkat` 发布的公开镜像：

- `ghcr.io/mouriya-s-lab/meerkat-qa:latest`
- `ghcr.io/mouriya-s-lab/meerkat-council:latest`
- `ghcr.io/mouriya-s-lab/meerkat-web:latest`

### 1. 创建共享认证卷

议会 `daemon` 与仓库问答服务共同挂载外部持久卷 `meerkat_auth` 到 `/var/lib/meerkat-auth`（卷名可用 `MEERKAT_AUTH_VOLUME` 覆盖），保存 `omp/` 与 `agy/` 的登录凭据与认证锁，重建容器后登录状态保持不变。首次部署前在 Docker 主机上创建一次：

```sh
docker volume create meerkat_auth
```

容器启动后，在 Meerkat 控制台的运行状况页完成 `omp` 供应商与 `agy` 账号的远程登录、登出或 API 密钥配置。若在 `council/runtime.yaml` 或 `qa/runtime.yaml` 中启用 `agy`，将 `agy.dataDir` 设为 `/var/lib/meerkat-auth/agy`。

### 2. 准备凭据

镜像不含任何凭据。容器入口按顺序从环境变量、`<变量>_FILE` 指向的文件、`/run/secrets/meerkat_*` 读取凭据（同一变量不可同时设置环境变量与 `_FILE`）。三个 Stack 默认通过 Compose `secrets` 从 `MEERKAT_SECRETS_DIR`（默认 `/etc/meerkat/secrets`）只读挂载：

| 文件（`$MEERKAT_SECRETS_DIR` 下） | 对应变量 / secret | 使用者 |
|---|---|---|
| `gh_token` | `GH_TOKEN` / `/run/secrets/meerkat_gh_token` | `meerkat-qa`、`meerkat-council`（`daemon`）、`meerkat-web`（必需；须能读写议题、代码与配置仓库及议题 Project，`gh` 可用 `gh auth refresh -s project` 授权） |
| `auth_token` | `MEERKAT_AUTH_TOKEN` / `/run/secrets/meerkat_auth_token` | `meerkat-qa`、`meerkat-council`（`daemon`）、`meerkat-web`（操作员令牌，可选；不需要时留空文件） |
| `council_webhook_secret` | `COUNCIL_WEBHOOK_SECRET` / `/run/secrets/meerkat_council_webhook_secret` | `meerkat-council`（`app`），启动时写入 `council/runtime.yaml` 中 `app.webhookSecretFile` 指定路径 |

在 Docker 主机上生成凭据目录：

```sh
sudo install -d -m 700 /etc/meerkat/secrets
gh auth token | sudo tee /etc/meerkat/secrets/gh_token >/dev/null
openssl rand -hex 32 | sudo tee /etc/meerkat/secrets/auth_token >/dev/null
openssl rand -hex 32 | sudo tee /etc/meerkat/secrets/council_webhook_secret >/dev/null
sudo chmod 600 /etc/meerkat/secrets/*
```

### 3. 启动 Stack 与配置 Webhook

在实例仓库检出目录下分别拉取并启动三个 Stack（若凭据目录不在 `/etc/meerkat/secrets`，传入 `MEERKAT_SECRETS_DIR`）：

```sh
docker compose -f stacks/meerkat-qa/compose.yaml pull
docker compose -f stacks/meerkat-qa/compose.yaml up -d

docker compose -f stacks/meerkat-council/compose.yaml pull
docker compose -f stacks/meerkat-council/compose.yaml up -d

docker compose -f stacks/meerkat-web/compose.yaml pull
docker compose -f stacks/meerkat-web/compose.yaml up -d
```

运行 `meerkat-council` Stack 时不要同时开启监听同一议程仓库的 `gh webhook forward` 会话。若在同一台主机上只需要单份 Compose 编排全部组件，也可以参考 [Meerkat 仓库的 `deploy/compose.yaml`](https://github.com/mouriya-s-lab/meerkat/blob/main/deploy/compose.yaml)。

将 `meerkat-council` 的 `app`（端口 `7420`）通过 HTTPS 反向代理或隧道暴露为 `https://<council-hook-hostname>/webhook`，在议题仓库配置 GitHub Webhook：Payload URL 填该地址，Content type 选 `application/json`，Secret 填 `council_webhook_secret` 的内容，订阅 `issues`、`issue_comment`、`issue_dependencies`、`sub_issues` 事件。
