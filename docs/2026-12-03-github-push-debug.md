# GitHub 推送不通的排查与解决

- 日期：2026-12-03
- 环境：Windows 10/11，Git for Windows 2.56.1，局域网 `192.168.0.0/24`（网关/路由器 `192.168.0.1`）
- 现象：`git push` 到 `github.com` 全部失败，但浏览器和另一些工具又能访问 GitHub，表现矛盾

## 一、现象

同一台机器上，不同的访问方式给出完全不同的结果：

```text
git push  → fatal: unable to access 'https://github.com/...': CONNECT tunnel failed, response 502
git push  → fatal: unable to access 'https://github.com/...': schannel: server closed abruptly (missing close_notify)
git push  → fatal: Failed to connect to github.com:443 after 21072 ms: Could not connect to server
```

而 `api.github.com` 却能正常返回 200。

## 二、逐层排查

### 1. ping 是通的，但具有误导性

```text
> ping github.com
来自 20.247.166.64 的回复: 字节=32 时间=134ms TTL=107
```

`ping` 成功只能证明"有主机回应 ICMP 包"，**不能证明 TCP 443 可用**，更不能证明回包的就是真正的 GitHub 入口。

### 2. 三家 DNS 解析结果不一致

```text
本地路由器 192.168.0.1  →  20.247.166.64
阿里 DNS   223.5.5.5    →  20.205.243.166
Google DNS 8.8.8.8      →  57.155.223.240
```

同一个域名三种答案，说明本地解析结果不可信。

### 3. 直连 443 卡在 TCP 连接阶段

```text
> curl --noproxy '*' -v https://github.com
*   Trying 20.247.166.64:443...
（21 秒后超时，无任何 TLS 握手输出）
```

连 TCP 都没建立起来，问题不在证书、不在认证，而在链路。

### 4. 强行指定真实 IP，仍然不稳定

用 `--resolve` 绕过 DNS，直接连 `20.205.243.166`：

```text
第 1 次：http=200  总耗时 17.1s
第 2 次：http=000  总耗时 21.0s（超时）
第 3 次：http=000  总耗时 21.0s（超时）
第 4 次：http=000  总耗时 21.0s（超时）
```

即使拿到正确 IP，HTTPS 443 也只能偶尔成功，不能作为稳定通道。

### 5. 换个域名，结论就变了

```text
api.github.com      → HTTP 200，0.45s     ✅
github.com:22       → 端口可连             ✅
ssh.github.com:443  → 端口可连             ✅
ssh -T git@ssh.github.com -p 443
                    → Permission denied (publickey)   ✅ 通道正常，仅缺授权
```

关键结论：**HTTPS（443）这条路被阻断，但 SSH 通道（22 端口、以及 `ssh.github.com` 的 443 端口）是通的。**

## 三、根因

| 层级 | 状态 | 说明 |
| --- | --- | --- |
| ICMP | 通 | 回包的地址不一定是真入口，不能作为判断依据 |
| DNS | 不可信 | 本地路由器返回的地址与权威解析不一致 |
| HTTPS 443（`github.com`） | 阻断/极不稳定 | git 的默认传输方式，因此 `push` 必然失败 |
| SSH 22（`github.com`） | 通 | 可用，但需要密钥授权 |
| SSH over 443（`ssh.github.com`） | 通 | 在 443 被针对性阻断时仍可用 |
| API（`api.github.com`） | 通 | 可用于仓库管理等 REST 操作 |

所以 `git push` 失败与账号密码、凭据、仓库权限**都无关**，纯粹是传输通道的问题。

## 四、解决方案 A：改用 SSH（推荐，一次性配置）

### 1. 生成密钥

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C "your-machine"
```

### 2. 把公钥加到 GitHub

复制 `~/.ssh/id_ed25519.pub` 的内容，打开 <https://github.com/settings/keys> → New SSH key → 粘贴 → 保存。

### 3. 让 `github.com` 的 SSH 走 `ssh.github.com:443`

当 22 端口或直连被干扰时，用 GitHub 官方提供的 443 备用入口：

```text
# ~/.ssh/config
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

### 4. 验证

```bash
ssh -T git@github.com
# Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

### 5. 切换远端地址

```bash
git remote set-url origin git@github.com:<owner>/<repo>.git
git push origin main
```

> 注意：GitHub 的 Personal Access Token 若只有 `repo` 权限，无法通过 API 添加 SSH 公钥（需要 `admin:public_key`），必须手动在网页添加。

## 五、解决方案 B：借一台能直连的机器中转（临时方案）

在无法添加 SSH 公钥、HTTPS 又不通的情况下，可以把本地提交打包，借同内网另一台能访问 GitHub 的机器完成推送。

```bash
# 1) 本地打包增量（关闭 delta 压缩，避免依赖本地缺失的历史对象）
git -c pack.window=0 -c pack.depth=0 bundle create ../inc.bundle <old-tip>..main

# 2) 传到中继机
scp inc.bundle user@relay-host:C:/temp/inc.bundle

# 3) 中继机上导入并推送
git clone --depth=1 --filter=blob:none --no-checkout git@github.com:<owner>/<repo>.git C:/temp/repo
git -C C:/temp/repo fetch C:/temp/inc.bundle main:sync
git -C C:/temp/repo push origin sync:main
```

本次 `brain` 与 `GATEWAY` 两个仓库的增量推送就是用这个方式完成的。

## 六、验证结果

```text
brain    6721e22..693374c  main -> main
GATEWAY  fac1be1..4b2ca3c  main -> main
```

远端 `refs/heads/main` 与本地 HEAD 一致，推送成功。

## 七、本次测试仓库的验证结果

本仓库自身就是这次排查的验证载体：

| 项 | 值 |
| --- | --- |
| 仓库 | <https://github.com/001heluoxi/edit>（public） |
| 首次推送 | `* [new branch] main -> main` |
| 远端 `refs/heads/main` | `4396abb` |
| 推送通道 | HTTPS + 本地代理 |
| 结论 | 小体积仓库可以通过代理推送成功；大仓库（数百 MB / 含 LFS）仍不稳定，因此 `brain`、`GATEWAY` 采用第五节的中继方案 |

这也反向印证了第三节的判断：**问题在传输通道的稳定性，不在认证**。同样的凭据，小仓库能过，大仓库过不去——差别是连接持续时间和数据量。

## 八、经验小结


1. **`ping` 通不代表能访问**。ICMP 与 TCP 是两条独立的路，判断服务可用性要看端口和协议层。
2. **DNS 结果要交叉验证**。多个公共 DNS 结果不一致时，说明本地解析不可信，排查时应使用 `--resolve` 或直接指定 IP 做对照。
3. **区分"认证失败"和"连不上"**。前者报 401/403，后者报 timeout / connection reset / 502，两者的排查方向完全不同。
4. **HTTPS 不通时先试 SSH**。GitHub 提供 `ssh.github.com:443` 作为备用入口，专门用于 443 受限的网络环境。
5. **partial clone 的坑**：`--filter=blob:none` 的仓库在 commit / bundle 时会按需抓取缺失对象，网络不通就会卡住；必要时用 `git add --renormalize` 把对象补齐，或用 `pack.window=0` 关闭 delta 压缩。

## 九、补记：真正的根因是"代理选错了"

前面把问题归到"链路不稳定"，方向没错但不够准确。后续定位到具体的错误来源。

### 1. 本机同时存在两个代理

| 代理 | 地址 | 表现 |
| --- | --- | --- |
| 环境变量 `http_proxy` / `https_proxy` | `127.0.0.1:<随机端口>`（63104 → 58581 → 65032 → 54129 → 64297，随会话变化） | 只服务于 Agent 自身，对外部 git 极不稳定，频繁返回 `502` |
| 本机 Clash 混合端口 | `127.0.0.1:7897` | 一直在线，稳定可用 |

### 2. 对照实测

```bash
curl -x http://127.0.0.1:7897 https://github.com   # 200，1.17s
curl          （走环境变量代理）https://github.com   # 502
```

同一个时刻、同一个地址，只换代理，结果完全不同。

### 3. 结论

不是 GitHub 不通，是 **git 用错了代理**。之前"edit 能推、brain 不能"的差异，本质是两次操作落在了不同代理状态的时间窗口里，与仓库本身无关。

### 4. 处理方式

给仓库显式指定可用代理（优先级高于环境变量）：

```bash
git config http.proxy  http://127.0.0.1:7897
git config https.proxy http://127.0.0.1:7897
```

### 5. 顺带把 partial clone 转成普通仓库

`brain` 早期是用 `--depth=1 --filter=blob:none` 克隆的，任何碰到历史对象的操作都会按需联网抓取，网络一抖整个操作就失败（`git commit`、`git bundle` 都中过招）。转正步骤：

```bash
git fetch --unshallow     # 补齐全部历史
git fetch --refetch       # 重新拉取全部对象（不再按 blob 过滤）
git config --unset remote.origin.promisor
git config --unset remote.origin.partialclonefilter
git config --unset extensions.partialclone
git gc --prune=now
```

结果：53,391 objects / 248.5 MiB，`git fsck` 无缺失，`git log`/`git show` 离线可读，push 不再触发按需抓取——行为与普通仓库完全一致。

### 6. 大文件的处理

`runtime/model-host/`（6.9 GB，模型权重与推理二进制）不纳入版本控制，写在本地 `.git/info/exclude`（只影响本机，不改变仓库策略）。其余文件与仓库保持一致。

### 7. 教训

排查"推送失败"时，除了看网络，还要看 **git 实际用了哪个代理**：

```bash
git config --get http.proxy     # 仓库级配置，优先级最高
echo $http_proxy $https_proxy   # 环境变量，容易被其他工具覆盖
```

环境变量代理是最容易被忽略的一层——它可能来自某个只在特定会话里运行的工具，而不是用户以为的那个。

## 十、最终状态：SSH 通道已启用

- 时间：2026-12-04
- 公钥：`ed25519`，已添加至 GitHub 账号（Settings → SSH and GPG keys）
- `~/.ssh/config` 将 `github.com` 映射到 `ssh.github.com:443`
- `D:/edit` 与 `D:/brain` 的 remote 均已改为 `git@github.com:001heluoxi/<repo>.git`

验证记录：

```text
ssh -T git@github.com
→ Hi 001heluoxi! You've successfully authenticated

edit    1a3f521..b0ee71a   main -> main     （推送测试）
edit    b0ee71a..b3277d9   main -> main     （revert 测试提交）
brain   693374c4..92959886 main -> main     （测试文件 测试.txt，验证后已撤回）
```

结论：推送不再依赖本机 Clash 代理，也不再需要借其他机器中转。

补充：brain 的 `92959886` 已在验证后撤回——用 `reset --hard 693374c4` 加 `push --force-with-lease` 强推，远端 `main` 回到 `693374c4`，`测试.txt` 从远端与本地同时移除。这是本仓库里唯一一次改写远端历史的操作，仅作用于只有一个使用者的私有仓库。
`http.proxy=127.0.0.1:7897` 作为 HTTPS 回退配置保留，SSH 模式下不生效。

## 十一、仓库迁入组织：为了"只看不改"

### 起因

个人账号的私有仓库，GitHub 只允许给外部协作者 **write** 一档，没有 read：

```text
PUT /repos/{owner}/{repo}/collaborators/{user}  {"permission":"read"}
→ 422  "You can only give write access to user-owned repositories"
```

要让协作者"能看不能改"，必须把仓库放到组织名下。

### 操作

```text
1. 创建免费组织：suiyuegroup
2. POST /repos/001heluoxi/brain/transfer  {"new_owner":"suiyuegroup"}   → 202
3. GuoYiShuo 权限 read                                                  → 204
4. 邀请 XiaoxiaoLi0023 / happyhappu，权限 read                           → 201
5. 关闭 forking（allow_forking=false）
6. 本地 remote 改为 git@github.com:suiyuegroup/brain.git
```

### 结果

| 项 | 状态 |
| --- | --- |
| 新地址 | `github.com/suiyuegroup/brain`（私有） |
| 旧地址 | 301 跳转到新地址 |
| 你 | owner / admin |
| GuoYiShuo | read（可看、可 clone，不可 push） |
| XiaoxiaoLi0023、happyhappu | 邀请中，read |
| Fork | 已关闭，不能再创建新 fork |
| 已存在的 fork | `GuoYiShuo/brain` 仍在其账号下（上游无权删除，需本人操作） |

### 注意

- read 权限可以 `git clone`，即"看了能带走"，这一点权限系统拦不住；
- 组织是免费计划，无限私有仓库、无限协作者，read 角色免费；
- 付费的是私有仓库的分支保护、强制 PR 审查等，本次不需要。
