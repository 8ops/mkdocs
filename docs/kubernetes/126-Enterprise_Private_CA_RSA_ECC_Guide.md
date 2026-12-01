# 企业私有 PKI：Root CA → Intermediate CA → Domain 证书签发方案（RSA / ECC）

> 适用范围：企业内部 HTTPS、API、Nginx、HAProxy、MySQL TLS、Java 服务及 mTLS。  
> 基线：OpenSSL 3.x（建议使用发行版仍受支持的版本）；OpenSSL 1.1.1 的配置语法大体兼容，但上线前必须在目标版本验证。  
> 日期：2026-11-30

---

## 1. 设计目标与证书链

本方案保留原文档采用的 `openssl ca` 数据库模型（`index.txt`、`serial`、`newcerts`），修正 CA 扩展、证书用途、SAN、有效期、私钥保护、吊销及验证流程。

```text
Offline Root CA
  basicConstraints = critical, CA:TRUE, pathlen:1
  keyUsage = critical, keyCertSign, cRLSign
        |
        | signs
        v
Online Intermediate CA
  basicConstraints = critical, CA:TRUE, pathlen:0
  keyUsage = critical, keyCertSign, cRLSign
        |
        | signs
        v
Domain / TLS Server Certificate
  basicConstraints = critical, CA:FALSE
  extendedKeyUsage = serverAuth
  subjectAltName = DNS:app.example.internal, DNS:*.example.internal
```

**pathlen 解释：**

- Root `pathlen:1`：允许其下存在一层非自签名中间 CA。
- Intermediate `pathlen:0`：不能再签发下级 CA，但可以签发终端服务器证书。
- Domain 证书必须是 `CA:FALSE`，不是 CA。

Root CA 私钥应离线保存，只用于签发/更新 Intermediate CA；日常域名证书由 Intermediate CA 签发。若 Intermediate CA 在线运行，应限制登录、备份、签发权限，并考虑 HSM。

## 2. 重要修正与互联网标准边界

### 2.1 对原方案的修正

| 原配置/做法 | 风险或问题 | 本方案 |
|---|---|---|
| Root `default_days=36500` | 100 年过长，不利于密钥轮换 | Root 建议 15～20 年 |
| CA 私钥未加密 | 私钥文件被复制后可直接使用 | Root/Intermediate 私钥加密，离线/HSM |
| `copy_extensions=copy` | CSR 可携带不应被 CA 接受的扩展 | `copy_extensions = none`，签发端显式配置扩展 |
| Intermediate `CA:FALSE` | 中间 CA 被错误标记为终端证书 | `CA:TRUE,pathlen:0` |
| Intermediate 使用 `serverAuth` EKU | 把 CA 用途与服务器证书用途混在一起 | Intermediate 不设置 serverAuth EKU |
| Domain 使用 `v3_ca` | 复用 CA 扩展，容易签出错误用途 | 独立 `server_cert` 扩展 |
| Domain 只依赖 CN | 现代 TLS 主机名校验依赖 SAN | SAN 必须明确列出 DNS/IP |
| Domain CSR 扩展直接复制 | 请求方可能注入 CA:TRUE、错误 EKU 等扩展 | CA 端独立定义签发扩展 |
| 只拼接证书后查看 | `openssl x509` 只解析第一个证书，不能验证整条链 | `openssl verify -untrusted` 验证链 |

### 2.2 CA/B Forum 要求是否适用？

CA/B Forum TLS Baseline Requirements（BR）主要适用于被广泛分发的根证书所信任的**公开受信任 TLS 服务器证书**。企业自建、仅部署到企业终端信任库的私有 CA，通常不属于该公开信任体系的直接强制范围；企业可以把其作为内部安全基线参考。

截至 2026-11-30，公开信任 TLS Subscriber Certificate 的最长有效期：
- 2026-03-15 至 2027-03-14：最多 200 天；
- 2027-03-15 至 2029-03-14：最多 100 天；
- 2029-03-15 起：最多 47 天。

本方案将企业内部 Domain 证书默认设置为 **90 天**，便于轮换；这属于内部建议，不代表私有 CA 被 CA/B Forum 认证或强制约束。若签发公网浏览器信任的证书，不能用本方案替代公开 CA 的完整 BR、审计、域名控制验证、CT 等要求。

参考：
- CA/B Forum 最新 TLS Baseline Requirements：<https://cabforum.org/working-groups/server/baseline-requirements/requirements/>
- OpenSSL `openssl-ca` 手册：<https://docs.openssl.org/3.5/man1/openssl-ca/>
- OpenSSL `openssl-req` 手册：<https://docs.openssl.org/3.5/man1/openssl-req/>
- RFC 5280：<https://www.rfc-editor.org/rfc/rfc5280>

## 3. 算法配置建议

建议把 RSA 和 ECC 作为两套独立 PKI 树部署、测试和分发 Root CA，不要在同一个 CA 数据库中混用不同签发策略。

| 层级 | RSA 方案 | ECC 方案 |
|---|---|---|
| Root CA | RSA 4096 | ECDSA P-384 |
| Intermediate CA | RSA 3072 | ECDSA P-384 |
| Domain 证书 | RSA 2048/3072 | ECDSA P-256（或 P-384） |
| 签名摘要 | SHA-256 | P-256 用 SHA-256；P-384 用 SHA-384 |
| 私钥保护 | AES-256 加密 PEM / HSM | AES-256 加密 PEM / HSM |

说明：

1. RSA 4096 的经典安全强度估算约为 140 bit；ECC P-384 约为 192 bit。两者安全强度并不相等。
2. ECC 证书/密钥更小，但必须先验证老旧 Java、操作系统、TLS 终端、负载均衡设备和客户端库的兼容性。
3. ECC 是算法家族；ECDSA 用于签名，ECDH/ECDHE 用于密钥协商。X25519 是密钥协商算法，不是 ECDSA 签名曲线。
4. 本方案的 ECC 证书使用 `prime256v1`（P-256）或 `secp384r1`（P-384），不使用不明确来源的自定义曲线。

---

## 4. 目录结构

下面以 RSA PKI 为例。ECC 使用相同结构，但单独使用 `/opt/pki-ecc`。

```text
/opt/pki-rsa/
├── root/
│   ├── certs/
│   ├── crl/
│   ├── newcerts/
│   ├── private/             # 仅离线 Root 主机可访问，0700
│   │   └── root.key.pem
│   ├── root.cnf
│   ├── index.txt
│   ├── index.txt.attr
│   ├── serial
│   ├── crlnumber
│   ├── root.csr.pem
│   ├── root.cert.pem
│   └── root.crl.pem
├── intermediate/
│   ├── certs/
│   ├── crl/
│   ├── csr/
│   ├── newcerts/
│   ├── private/             # 在线 CA，建议 HSM
│   │   └── intermediate.key.pem
│   ├── intermediate.cnf
│   ├── index.txt
│   ├── index.txt.attr
│   ├── serial
│   ├── crlnumber
│   ├── intermediate.csr.pem
│   ├── intermediate.cert.pem
│   └── intermediate.crl.pem
└── domains/
    └── app.example.internal/
        ├── domain.cnf
        ├── issue-ext.cnf
        ├── domain.key.pem
        ├── domain.csr.pem
        ├── domain.cert.pem
        └── chain.pem
```

**安全要求：**
- Root CA 最好在专用离线主机执行；不要把 Root 私钥放在 Web 服务器或日常签发服务器。
- 私钥目录 `0700`，私钥文件 `0400` 或 `0600`。
- CA 数据库文件也要限制写权限；`openssl ca` 不提供数据库并发锁，禁止多个签发进程同时操作同一个 CA 数据库。
- 不要把私钥、私钥密码、备份口令提交到 Git、工单或普通日志。

## 5. 环境准备

以下命令以 Bash、Linux、OpenSSL 3.x 为例。

```bash
openssl version -a
openssl list -providers
```

---

## 6. Part A：RSA 4096 Root → RSA 3072 Intermediate → RSA Domain

### 6.1 初始化目录

确认 OpenSSL 版本和 provider 正常。创建 RSA CA 目录：

```bash
export PKI_BASE=ca/pki-rsa
export ROOT_DIR="${PKI_BASE}/root"
export INT_DIR="${PKI_BASE}/intermediate"

install -d -m 700 \
  "${ROOT_DIR}/private" "${ROOT_DIR}/certs" "${ROOT_DIR}/crl" "${ROOT_DIR}/newcerts" \
  "${INT_DIR}/private" "${INT_DIR}/certs" "${INT_DIR}/crl" \
  "${INT_DIR}/csr" "${INT_DIR}/newcerts"

touch "${ROOT_DIR}/index.txt" "${INT_DIR}/index.txt"
echo 'unique_subject = no' | tee "${ROOT_DIR}/index.txt.attr" >/dev/null
echo 'unique_subject = no' | tee "${INT_DIR}/index.txt.attr" >/dev/null

echo 1000 | tee "${ROOT_DIR}/serial" "${ROOT_DIR}/crlnumber" \
  "${INT_DIR}/serial" "${INT_DIR}/crlnumber" >/dev/null

chmod 600 \
  "${ROOT_DIR}/index.txt" "${ROOT_DIR}/index.txt.attr" "${ROOT_DIR}/serial" "${ROOT_DIR}/crlnumber" \
  "${INT_DIR}/index.txt" "${INT_DIR}/index.txt.attr" "${INT_DIR}/serial" "${INT_DIR}/crlnumber"
```

实际生产中应由 CA 专用账户持有目录，不建议所有文件长期由 root 所有。上面的 `sudo` 仅用于展示初始化方式；后续命令应由受控 CA 账户执行。



### 6.2 Root CA 配置

创建 `${ROOT_DIR}/root.cnf`：

```ini
[ ca ]
default_ca = CA_default

[ CA_default ]
dir               = $ENV::ROOT_DIR
database          = $dir/index.txt
new_certs_dir     = $dir/newcerts
certificate       = $dir/root.cert.pem
private_key       = $dir/private/root.key.pem
serial            = $dir/serial
crlnumber         = $dir/crlnumber
crl               = $dir/root.crl.pem
crl_dir           = $dir/crl

default_md        = sha256
default_days      = 1825
default_crl_days  = 30
policy            = policy_ca
unique_subject    = no
copy_extensions   = none
email_in_dn       = no
preserve          = no
name_opt          = ca_default
cert_opt          = ca_default

[ policy_ca ]
countryName             = match
stateOrProvinceName     = optional
organizationName        = match
organizationalUnitName  = optional
commonName              = supplied
emailAddress            = optional

[ req ]
prompt              = no
distinguished_name  = root_dn
default_md          = sha256
string_mask         = utf8only
x509_extensions     = v3_root_ca

[ root_dn ]
C  = CN
O  = 8OPS Technology Co Ltd
OU = 8OPS Root CA Security
CN = Global 8OPS Enterprise Root CA

[ v3_root_ca ]
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid:always
basicConstraints       = critical, CA:true, pathlen:1
keyUsage               = critical, keyCertSign, cRLSign

[ v3_intermediate_ca ]
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid:always, issuer
basicConstraints       = critical, CA:true, pathlen:0
keyUsage               = critical, keyCertSign, cRLSign
```

注意：`C`、`O` 等 DN 字段应替换为企业真实、稳定的标识。Root 的 `policy_ca` 使用 `match` 要求中间 CA CSR 的国家和组织字段与 Root DN 一致；如企业 DN 规划不同，应同步调整 policy。

### 6.3 生成 Root RSA 4096 私钥和自签名证书

```bash
# 生成加密 RSA 4096 私钥；交互输入强口令
openssl genpkey \
  -algorithm RSA \
  -aes-256-cbc \
  -pkeyopt rsa_keygen_bits:4096 \
  -out "${ROOT_DIR}/private/root.key.pem"

chmod 400 "${ROOT_DIR}/private/root.key.pem"

# 生成 Root CSR
openssl req -new \
  -config "${ROOT_DIR}/root.cnf" \
  -key "${ROOT_DIR}/private/root.key.pem" \
  -out "${ROOT_DIR}/root.csr.pem"

# Root 自签名；20 年，按企业策略可缩短
openssl ca -selfsign -batch \
  -config "${ROOT_DIR}/root.cnf" \
  -extensions v3_root_ca \
  -days 7300 \
  -md sha256 \
  -in "${ROOT_DIR}/root.csr.pem" \
  -out "${ROOT_DIR}/root.cert.pem"

chmod 444 "${ROOT_DIR}/root.cert.pem"
```

Root 私钥密码应离线保管。若 Root 私钥丢失，无法继续签发；若泄露，则必须启动 Root CA 事件响应和信任锚替换计划。

### 6.4 Intermediate CA 配置

创建 `${INT_DIR}/intermediate.cnf`：

```ini
[ ca ]
default_ca = CA_default

[ CA_default ]
dir               = $ENV::INT_DIR
database          = $dir/index.txt
new_certs_dir     = $dir/newcerts
certificate       = $dir/intermediate.cert.pem
private_key       = $dir/private/intermediate.key.pem
serial            = $dir/serial
crlnumber         = $dir/crlnumber
crl               = $dir/intermediate.crl.pem
crl_dir           = $dir/crl

default_md        = sha256
default_days      = 90
default_crl_days  = 7
policy            = policy_loose
unique_subject    = no
copy_extensions   = none
email_in_dn       = no
preserve          = no
name_opt          = ca_default
cert_opt          = ca_default

[ policy_loose ]
countryName             = optional
stateOrProvinceName     = optional
localityName            = optional
organizationName        = optional
organizationalUnitName  = optional
commonName              = supplied
emailAddress            = optional

[ req ]
prompt              = no
distinguished_name  = intermediate_dn
default_md          = sha256
string_mask         = utf8only

[ intermediate_dn ]
C  = CN
O  = 8OPS Technology Co Ltd
OU = 8OPS Root CA PKI Operations
CN = Global 8OPS Enterprise Intermediate CA X1
```

### 6.5 生成 Intermediate RSA 3072 并由 Root 签发

在 Intermediate CA 主机执行：

```bash
# 生成加密私钥
openssl genpkey \
  -algorithm RSA \
  -aes-256-cbc \
  -pkeyopt rsa_keygen_bits:3072 \
  -out "${INT_DIR}/private/intermediate.key.pem"

chmod 400 "${INT_DIR}/private/intermediate.key.pem"

# 生成 CSR
openssl req -new \
  -config "${INT_DIR}/intermediate.cnf" \
  -key "${INT_DIR}/private/intermediate.key.pem" \
  -out "${INT_DIR}/csr/intermediate.csr.pem"
```

建议将 CSR 安全转移到离线 Root CA 主机。Root CA 主机执行：

```bash
openssl req -in "${INT_DIR}/csr/intermediate.csr.pem" -noout -verify -subject

# intermediate 自签名；5 年，按企业策略可缩短
openssl ca -batch \
  -config "${ROOT_DIR}/root.cnf" \
  -extensions v3_intermediate_ca \
  -days 1825 \
  -md sha256 \
  -in "${INT_DIR}/csr/intermediate.csr.pem" \
  -out "${INT_DIR}/intermediate.cert.pem"
```

将签发后的 `intermediate.cert.pem` 安全传回 Intermediate CA 主机，放入 `${INT_DIR}/intermediate.cert.pem`。Root 私钥不应离开 Root CA 环境。

验证 Intermediate：

```bash
openssl verify \
  -CAfile "${ROOT_DIR}/root.cert.pem" \
  "${INT_DIR}/intermediate.cert.pem"

openssl x509 -in "${INT_DIR}/intermediate.cert.pem" -noout -subject -issuer -dates -text
```

预期验证结果：`intermediate.cert.pem: OK`。检查扩展必须包含 `CA:TRUE, pathlen:0`、`Certificate Sign`、`CRL Sign`。

---

### 6.6 RSA Domain 证书签发

以下以 `app.example.internal` 为例。请替换域名及 SAN。通配符 `*.example.internal` 只匹配一个标签层级，不匹配 `a.b.example.internal`。

```bash
export DOMAIN=8ops.top
export DOMAIN_DIR="${PKI_BASE}/domains/${DOMAIN}"
install -d -m 700 "${DOMAIN_DIR}"
```

#### 6.6.1 生成 Domain 私钥和 CSR 配置

创建 `${DOMAIN_DIR}/domain.cnf`：

```ini
[ req ]
prompt              = no
distinguished_name  = domain_dn
req_extensions      = req_ext
default_md          = sha256
string_mask         = utf8only

[ domain_dn ]
C  = CN
O  = 8OPS Technology Co Ltd
OU = 8OPS Root CA PKI Application
CN = 8ops.top

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = 8ops.top
DNS.2 = *.8ops.top
```

生成 RSA 3072 私钥和 CSR：

```bash
openssl genpkey \
  -algorithm RSA \
  -pkeyopt rsa_keygen_bits:3072 \
  -out "${DOMAIN_DIR}/domain.key.pem"

chmod 600 "${DOMAIN_DIR}/domain.key.pem"

openssl req -new \
  -config "${DOMAIN_DIR}/domain.cnf" \
  -key "${DOMAIN_DIR}/domain.key.pem" \
  -out "${DOMAIN_DIR}/domain.csr.pem"

openssl req -in "${DOMAIN_DIR}/domain.csr.pem" -noout -verify -subject -text
```

服务器私钥通常需要由服务进程自动读取，因此本例未加密 Domain 私钥；应依靠文件权限、服务账户隔离、密钥管理系统或 HSM 保护。若业务支持交互式解锁，可使用加密私钥。

#### 6.6.2 定义 CA 端签发扩展

创建 `${DOMAIN_DIR}/issue-ext.cnf`：

```ini
[ server_cert ]
basicConstraints = critical, CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid, issuer
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @server_alt_names

[ server_alt_names ]
DNS.1 = 8ops.top
DNS.2 = *.8ops.top
```

RSA 证书使用 `digitalSignature, keyEncipherment`，兼容常见 RSA TLS 用途。若只支持现代 ECDHE 套件，`keyEncipherment` 不参与 TLS 1.3 密钥交换，但保留对部分旧客户端的兼容性。

**关键安全点：** CA 不从 CSR 自动复制扩展。CSR 的 SAN 与 CA 签发配置必须人工/自动核对一致；CA 端配置才是最终签发内容。不能让申请者通过 CSR 自行申请 `CA:TRUE`、任意 EKU 或不属于其授权范围的 SAN。

将 CA 配置与域名扩展配置合并成一次签发配置：

```bash
cat "${INT_DIR}/intermediate.cnf" "${DOMAIN_DIR}/issue-ext.cnf" \
  > "${DOMAIN_DIR}/issue.cnf"

chmod 600 "${DOMAIN_DIR}/issue.cnf"
```

#### 6.6.3 Intermediate 签发 Domain 证书

在 Intermediate CA 主机执行：

```bash
openssl ca -batch \
  -config "${DOMAIN_DIR}/issue.cnf" \
  -extensions server_cert \
  -days 90 \
  -md sha256 \
  -in "${DOMAIN_DIR}/domain.csr.pem" \
  -out "${DOMAIN_DIR}/domain.cert.pem"

chmod 444 "${DOMAIN_DIR}/domain.cert.pem"
```

`openssl ca` 会更新 Intermediate 的 `index.txt` 和 `serial`。不要并发运行多个 `openssl ca` 实例操作同一数据库。

#### 6.6.4 生成服务端证书链文件

服务端通常发送叶子证书和 Intermediate 证书，不发送 Root：

```bash
cat \
  "${DOMAIN_DIR}/domain.cert.pem" \
  "${INT_DIR}/intermediate.cert.pem" \
  > "${DOMAIN_DIR}/chain.pem"
```

Nginx 等服务的证书链文件应使用 `chain.pem`；私钥使用 `domain.key.pem`。Root CA 证书应通过企业配置管理/终端信任库单独分发。

---

## 7. Part B：ECC P-384 Root → ECC P-384 Intermediate → ECC P-256 Domain

ECC 的 CA 数据库、OpenSSL CA 配置、CSR 及签发流程与 RSA 相同；区别主要是密钥生成曲线和签名摘要。建议使用单独的 `/opt/pki-ecc`，不要覆盖 RSA CA 数据库。

### 7.1 初始化 ECC CA 目录

```bash
export PKI_BASE=ca/pki-ecc
export ROOT_DIR="${PKI_BASE}/root"
export INT_DIR="${PKI_BASE}/intermediate"

install -d -m 700 \
  "${ROOT_DIR}/private" "${ROOT_DIR}/certs" "${ROOT_DIR}/crl" "${ROOT_DIR}/newcerts" \
  "${INT_DIR}/private" "${INT_DIR}/certs" "${INT_DIR}/crl" \
  "${INT_DIR}/csr" "${INT_DIR}/newcerts"

touch "${ROOT_DIR}/index.txt" "${INT_DIR}/index.txt"
echo 'unique_subject = no' > "${ROOT_DIR}/index.txt.attr"
echo 'unique_subject = no' > "${INT_DIR}/index.txt.attr"
echo 1000 > "${ROOT_DIR}/serial"
echo 1000 > "${ROOT_DIR}/crlnumber"
echo 1000 > "${INT_DIR}/serial"
echo 1000 > "${INT_DIR}/crlnumber"
chmod 600 "${ROOT_DIR}/index.txt" "${ROOT_DIR}/index.txt.attr" "${ROOT_DIR}/serial" "${ROOT_DIR}/crlnumber" \
  "${INT_DIR}/index.txt" "${INT_DIR}/index.txt.attr" "${INT_DIR}/serial" "${INT_DIR}/crlnumber"
```

复用第 6.2 节 Root 配置和第 6.4 节 Intermediate 配置，建议把配置中的 `default_md`、`default_md` 对应签名摘要改为 `sha384`。ECC Root 和 Intermediate 使用 SHA-384 签名。

### 7.2 生成 ECC P-384 Root CA

```bash
# 复用cnf配置
cp ca/pki-rsa/root/root.cnf ca/pki-ecc/root/root.cnf
cp ca/pki-rsa/intermediate/intermediate.cnf ca/pki-ecc/intermediate/intermediate.cnf

openssl genpkey \
  -algorithm EC \
  -pkeyopt ec_paramgen_curve:secp384r1 \
  -aes-256-cbc \
  -out "${ROOT_DIR}/private/root.key.pem"

chmod 400 "${ROOT_DIR}/private/root.key.pem"

openssl req -new \
  -config "${ROOT_DIR}/root.cnf" \
  -key "${ROOT_DIR}/private/root.key.pem" \
  -sha384 \
  -out "${ROOT_DIR}/root.csr.pem"

openssl ca -selfsign -batch \
  -config "${ROOT_DIR}/root.cnf" \
  -extensions v3_root_ca \
  -days 7300 \
  -md sha384 \
  -in "${ROOT_DIR}/root.csr.pem" \
  -out "${ROOT_DIR}/root.cert.pem"

chmod 444 "${ROOT_DIR}/root.cert.pem"
```

### 7.3 生成 ECC P-384 Intermediate CA

```bash
openssl genpkey \
  -algorithm EC \
  -pkeyopt ec_paramgen_curve:secp384r1 \
  -aes-256-cbc \
  -out "${INT_DIR}/private/intermediate.key.pem"

chmod 400 "${INT_DIR}/private/intermediate.key.pem"

openssl req -new \
  -config "${INT_DIR}/intermediate.cnf" \
  -key "${INT_DIR}/private/intermediate.key.pem" \
  -sha384 \
  -out "${INT_DIR}/csr/intermediate.csr.pem"
```

将 CSR 送到离线 Root CA 签发：

```bash
openssl ca -batch \
  -config "${ROOT_DIR}/root.cnf" \
  -extensions v3_intermediate_ca \
  -days 1825 \
  -md sha384 \
  -in "${INT_DIR}/csr/intermediate.csr.pem" \
  -out "${INT_DIR}/intermediate.cert.pem"
```

将签发证书传回 Intermediate 主机，并验证：

```bash
openssl verify -CAfile "${ROOT_DIR}/root.cert.pem" "${INT_DIR}/intermediate.cert.pem"
```

### 7.4 生成 ECC P-256 Domain 证书

Domain CSR 配置可沿用 RSA 章节的 `domain.cnf`，调整默认摘要为 SHA-256，并按实际域名维护 SAN。

```bash
export DOMAIN=8ops.top
export DOMAIN_DIR="${PKI_BASE}/domains/${DOMAIN}"
mkdir -p "${DOMAIN_DIR}"
install -d -m 700 "${DOMAIN_DIR}"

# 复用domans cnf配置
cp ca/pki-rsa/domains/8ops.top/*.cnf ca/pki-ecc/domains/8ops.top/

# P-256 / prime256v1 服务器私钥
openssl genpkey \
  -algorithm EC \
  -pkeyopt ec_paramgen_curve:prime256v1 \
  -out "${DOMAIN_DIR}/domain.key.pem"

chmod 600 "${DOMAIN_DIR}/domain.key.pem"

openssl req -new \
  -config "${DOMAIN_DIR}/domain.cnf" \
  -key "${DOMAIN_DIR}/domain.key.pem" \
  -sha256 \
  -out "${DOMAIN_DIR}/domain.csr.pem"

openssl req -in "${DOMAIN_DIR}/domain.csr.pem" -noout -verify -subject -text
```

Domain 的 CA 端扩展配置与 RSA 相同，但 ECC 证书不需要 RSA 的 `keyEncipherment`：

```ini
[ server_cert ]
basicConstraints = critical, CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid, issuer
keyUsage = critical, digitalSignature
extendedKeyUsage = serverAuth
subjectAltName = @server_alt_names

[ server_alt_names ]
DNS.1 = 8ops.top
DNS.2 = *.8ops.top
```

将此配置保存为 `${DOMAIN_DIR}/issue-ext.cnf`，然后：

```bash
cat "${INT_DIR}/intermediate.cnf" "${DOMAIN_DIR}/issue-ext.cnf" \
  > "${DOMAIN_DIR}/issue.cnf"

openssl ca -batch \
  -config "${DOMAIN_DIR}/issue.cnf" \
  -extensions server_cert \
  -days 90 \
  -md sha256 \
  -in "${DOMAIN_DIR}/domain.csr.pem" \
  -out "${DOMAIN_DIR}/domain.cert.pem"

cat "${DOMAIN_DIR}/domain.cert.pem" "${INT_DIR}/intermediate.cert.pem" \
  > "${DOMAIN_DIR}/chain.pem"
```

若 ECC Domain 使用 P-384，则签发时可使用 `-md sha384`。P-256 使用 SHA-256 是常见且合理的搭配。

---

### 7.5 证书链与用途验证（RSA / ECC 通用）

建议把 Root、Intermediate、Domain 证书分别保存为独立 PEM 文件。不要用 `openssl x509 -in chain.pem -text` 来验证整条链；该命令通常只显示第一个证书。

#### 7.5.1 检查证书主体、签发者、有效期和扩展

```bash
openssl x509 -in "${ROOT_DIR}/root.cert.pem" -noout -subject -issuer -dates
openssl x509 -in "${INT_DIR}/intermediate.cert.pem" -noout -subject -issuer -dates -text
openssl x509 -in "${DOMAIN_DIR}/domain.cert.pem" -noout -subject -issuer -dates -text
```

检查 Domain SAN：

```bash
openssl x509 -in "${DOMAIN_DIR}/domain.cert.pem" -noout -ext subjectAltName
```

检查 Domain 用途：

```bash
openssl x509 -in "${DOMAIN_DIR}/domain.cert.pem" -noout -ext basicConstraints -ext keyUsage -ext extendedKeyUsage
```

#### 7.5.2 验证完整链及域名

```bash
openssl verify \
  -verbose \
  -show_chain \
  -purpose sslserver \
  -verify_hostname verify.8ops.top \
  -CAfile "${ROOT_DIR}/root.cert.pem" \
  -untrusted "${INT_DIR}/intermediate.cert.pem" \
  "${DOMAIN_DIR}/domain.cert.pem"
```

预期：
- 输出 `domain.cert.pem: OK`；
- 链显示 Domain → Intermediate → Root；
- `-verify_hostname` 与证书 SAN 中的 DNS 名称匹配。

验证另一个 SAN 时，把 `-verify_hostname` 替换成对应 DNS 名称。

#### 7.5.3 检查证书与私钥是否匹配

RSA 和 ECC 都可使用公钥摘要比较：

```bash
openssl pkey -in "${DOMAIN_DIR}/domain.key.pem" -pubout -outform DER \
  | openssl dgst -sha256

openssl x509 -in "${DOMAIN_DIR}/domain.cert.pem" -pubkey -noout \
  | openssl pkey -pubin -outform DER \
  | openssl dgst -sha256
```

两次摘要必须一致。

#### 7.5.4 检查算法和密钥长度

```bash
openssl x509 -in "${DOMAIN_DIR}/domain.cert.pem" -noout -text \
  | grep -E 'Public Key Algorithm|Public-Key:|Signature Algorithm'
```

---

## 8. CRL 吊销管理

证书被替换、私钥泄露、服务器退役或域名授权撤销时，应按内部流程吊销旧证书。

### 8.1 Intermediate CA 吊销 Domain 证书

在 Intermediate CA 主机执行：

```bash
openssl ca \
  -config "${INT_DIR}/intermediate.cnf" \
  -revoke "${DOMAIN_DIR}/domain.cert.pem" \
  -crl_reason keyCompromise
```

生成 CRL：

```bash
openssl ca -gencrl \
  -config "${INT_DIR}/intermediate.cnf" \
  -out "${INT_DIR}/intermediate.crl.pem"

openssl crl -in "${INT_DIR}/intermediate.crl.pem" -noout -text
```

验证证书是否被 CRL 吊销：

```bash
openssl verify \
  -CAfile "${ROOT_DIR}/root.cert.pem" \
  -untrusted "${INT_DIR}/intermediate.cert.pem" \
  -CRLfile "${INT_DIR}/intermediate.crl.pem" \
  -crl_check \
  "${DOMAIN_DIR}/domain.cert.pem"
```

未吊销时应为 `OK`；吊销后应报告 revoked。客户端是否实际执行 CRL/OCSP 检查取决于 TLS 软件及其配置，不能仅因为生成了 CRL 就认为客户端已启用吊销检查。

### .2 CRL 发布与更新

- 定期生成并发布 Intermediate CRL，建议每 7 天更新一次，并在到期前提前发布。
- 通过受控 HTTP 地址或企业内部配置管理分发 CRL。
- 证书中可配置 `crlDistributionPoints`；若要使用 OCSP，应部署并维护 OCSP responder。
- Root CA 的 CRL 用于检查 Intermediate CA 是否被吊销，应由 Root CA 离线签发并通过受控渠道发布。
- 吊销后应尽快替换服务证书，并确认服务端已加载新证书。

> 本示例未把 CRL Distribution Point / AIA URL 写死到证书扩展中，因为需要先确定企业内部实际发布地址。生产环境应规划稳定、可访问的 CRL/OCSP 地址，再将其加入 CA 签发配置。

---

## 9. 生产安全基线

| 项目 | 建议 |
|---|---|
| Root CA | 离线、专用主机、最小化软件和账号 |
| Root 私钥 | AES-256 加密 PEM 或 HSM；离线多份加密备份 |
| Intermediate CA | 限制网络访问、登录、签发权限；优先 HSM |
| 私钥文件权限 | CA 私钥 0400/0600；目录 0700 |
| CA 数据库 | 备份 `index.txt`、`serial`、`crlnumber`、证书及 CRL |
| 签发审批 | 域名所有权/业务授权审批，记录申请人、SAN、序列号、有效期 |
| CSR 扩展 | 不直接信任 CSR；CA 端显式生成 SAN、KU、EKU、Basic Constraints |
| Domain 有效期 | 默认 90 天；自动续期，避免临近到期才处理 |
| 时间同步 | CA 与服务端使用可靠 NTP |
| 算法 | SHA-1 禁用；RSA 至少 2048，新建 CA 建议 RSA 3072/4096；ECC 使用标准曲线 |
| 审计 | 保护签发日志、数据库、备份和审批记录 |
| 数据库并发 | 同一个 CA 数据库同一时间只允许一个 `openssl ca` 写操作 |
| 备份恢复 | 定期演练 Root/Intermediate 数据库恢复及证书链验证 |

### CA 数据库备份

在停止签发操作后，对数据库和配置做一致性备份：

```bash
tar --acls --xattrs -czf ca-intermediate-backup-$(date +%F).tar.gz \
  -C "${INT_DIR}" \
  index.txt index.txt.attr serial crlnumber intermediate.cnf \
  intermediate.cert.pem intermediate.crl.pem certs newcerts crl
```

私钥备份必须单独加密、访问隔离，并进行恢复演练。不要把未加密的私钥目录直接打包到普通备份位置。

---

## 10. 上线前检查清单

- [ ] Root 证书为自签名，`CA:TRUE,pathlen:1`。
- [ ] Intermediate 由 Root 签发，`CA:TRUE,pathlen:0`。
- [ ] Domain 证书由 Intermediate 签发，`CA:FALSE`。
- [ ] Domain 证书具有正确 SAN，不能只依赖 CN。
- [ ] Domain 证书 EKU 包含 `serverAuth`。
- [ ] Domain 证书 KU 与密钥算法/用途匹配。
- [ ] CA 不从未经审核的 CSR 自动复制扩展。
- [ ] `openssl verify -show_chain -purpose sslserver -verify_hostname ...` 验证通过。
- [ ] 服务端发送 Domain + Intermediate，不发送 Root。
- [ ] 客户端已通过受控方式安装 Root 信任锚。
- [ ] 已测试吊销、CRL 发布和客户端吊销检查行为。
- [ ] 已备份 CA 数据库、配置、证书和加密私钥，并完成恢复演练。
- [ ] 已验证目标 Linux、OpenSSL、Java、浏览器、负载均衡器和业务客户端兼容性。

## 11. 风险与回滚说明

1. **不要覆盖现有 CA 数据库。** 本方案建议先在新的 `/opt/pki-rsa`、`/opt/pki-ecc` 目录试运行；不要直接改造正在使用的 Root/Intermediate 数据库。
2. **不要在现有 CA 上直接更换算法或私钥。** CA 公钥变更意味着新的 CA 身份和信任链，需要重新分发 Root 信任锚或设计交叉签名迁移。
3. **CA 私钥丢失/泄露是重大事件。** 私钥泄露不能通过简单修改文件权限补救；应启动 CA 密钥事件响应、撤销下级 CA/证书并建立新信任链。
4. **配置回滚：** 修改 `openssl.cnf` 前先备份配置和数据库；不要只回滚配置而忽略 `index.txt`、`serial` 的变化。
5. **签发失败：** 检查 CA 数据库状态、CSR、证书有效期、DN policy、SAN 和扩展配置；不要随意删除 `newcerts` 或重置 serial。

---

## 12. 参考资料

1. CA/Browser Forum — TLS Baseline Requirements：<https://cabforum.org/working-groups/server/baseline-requirements/requirements/>
2. OpenSSL `openssl-ca`：<https://docs.openssl.org/3.5/man1/openssl-ca/>
3. OpenSSL `openssl-req`：<https://docs.openssl.org/3.5/man1/openssl-req/>
4. OpenSSL `openssl-genpkey`：<https://docs.openssl.org/3.5/man1/openssl-genpkey/>
5. RFC 5280 — Internet X.509 Public Key Infrastructure Certificate and CRL Profile：<https://www.rfc-editor.org/rfc/rfc5280>
6. NIST SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management：<https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>

---

## 附录 A：本方案与原文件的关键差异

原文件中 Intermediate CA 的 `[v3_ca]` 配置为 `CA:FALSE`，同时设置 `serverAuth`，这会把 Intermediate 错误签成终端服务器证书；签发 Domain 时又调用 `-extensions v3_ca`，存在证书用途错误风险。本方案将 CA 证书与服务器证书扩展彻底分离。

原文件的 `copy_extensions = copy` 改为 `none`，由 CA 端签发配置显式指定 SAN/KU/EKU，避免 CSR 请求方自行注入不受控扩展。

原文件 Domain 证书有效期 398 天的注释针对公开信任 TLS 证书的旧阶段；截至 2026-11-30，公开信任证书上限已是 200 天，但私有企业 PKI 不因该规则自动受其约束。本方案内部默认 90 天。

## 附录 B：执行前必须替换的变量

| 变量 | 示例值 | 说明 |
|---|---|---|
| `PKI_BASE` | `/opt/pki-rsa` | RSA PKI 根目录 |
| `ROOT_DIR` | `/opt/pki-rsa/root` | Root CA 目录 |
| `INT_DIR` | `/opt/pki-rsa/intermediate` | Intermediate CA 目录 |
| `DOMAIN` | `app.example.internal` | 要签发的域名 |
| `C` | `CN` | 国家/地区代码 |
| `O` | `Example Corporation` | 企业组织名称 |
| `OU` | `PKI Operations` | 部门名称 |
| SAN | `app.example.internal` | 证书实际授权的 DNS/IP 列表 |

签发前应确认每个 SAN 均属于申请业务且经过授权；不要直接把示例域名用于生产。
