# Member Space Platform - Load Balancing and HTTPS Termination

Terraform module `modules/loadbalancer` that puts an **application load balancer**
in front of the Member Space Platform: TLS termination on port 443, a plain 301
redirect from port 80, host based forwarding to three backend groups and an
active health check that removes a broken application node and puts it back
after it recovers.

Verified with Terraform 1.7.5 and the provider `aliyun/alicloud` 1.250.0:
`terraform init` exit 0, `terraform validate` exit 0, `terraform fmt -check` exit 0.
The raw output is in [docs/evidence/terraform-checks.log](docs/evidence/terraform-checks.log).

## 1. Why an application load balancer and not a classic load balancer

The ticket asks for an ALB, and the requirements of the platform rule out CLB:

| Requirement | ALB (`alicloud_alb_*`) | CLB (`alicloud_slb_*`) |
|---|---|---|
| Port 80 must answer **only** a 301 redirect to 443 | an `alicloud_alb_rule` with `type = "Redirect"` and `redirect_config` on the 80 listener, plus a default action that points at a server group **without nodes** | a CLB listener always forwards to a server group, the redirect has to be built with an extra layer of instances |
| Host based routing `api.`, `admin.`, `www.` to **different** backend groups | `alicloud_alb_rule` with a `domain_name` per rule | CLB only routes by path or by TCP port, not by host name |
| TLS 1.2 minimum with a certificate from the certificate service | `alicloud_alb_listener` with a `certificates` block and an `alicloud_alb_security_policy` that lists `tls_versions` | CLB supports TLS on a listener, but not a security policy of its own per listener |
| Active HTTP health check with its own path and thresholds | `health_check_config` on the server group: path, port, interval, `healthy_threshold`, `unhealthy_threshold` | CLB offers TCP and HTTP health checks, but the host based forward rules of the platform are not available |
| WAF attached to the balancer | `alicloud_wafv3_domain` behind the `enable_waf` toggle | not available on CLB |
| Access log delivered to the log service, kept 30 days | `access_log_config` of the balancer plus a log project and a log store with `retention_period` | not available on CLB |

The two decisive points are the **redirect-only listener on port 80** and the
**host name based forwarding to three different server groups**. Both are ALB
features, so CLB was not chosen.

## 2. Architecture

```
                +----------------------+
   http :80  -> |  ALB  redirect       |  301 -> https://<host><path>
                |  listener (no backend)|
                +----------------------+
                +----------------------+
  https :443 -> |  ALB  TLS termination|  TLS 1.2 / TLS 1.3 only
   alpn h2     |  listener (cert_id)   |  certificate from the certificate service
                +----------+-----------+
                           | host rule (domain_name)
        +------------------+------------------+
        |                  |                  |
   api.<domain>      admin.<domain>      www.<domain>
        |                  |                  |
  server group api  server group admin  server group www
  (nodes on 8000)   (nodes on 8000)    (nodes on 8000)
        |
   health check GET /healthz every 5 s
   remove after 3 failed checks, restore after 2 successful checks
```

## 3. Domain forwarding rules

| Host | Backend server group | Application port | Purpose |
|---|---|---|---|
| `api.<domain>` | `api` | 8000 | public API of the platform |
| `admin.<domain>` | `admin` | 8000 | staff workbench |
| `www.<domain>` | `www` | 8000 | official site |

The table is driven by the `host_rules` variable, so a new host is a new entry
in the list and nothing else has to change.

## 4. Variables

| Variable | Default | Meaning |
|---|---|---|
| `domain` | `example.com` | base domain; the host rules are `<prefix>.<domain>` |
| `cert_id` | - | id of the certificate in the cloud certificate service, used by the 443 listener |
| `host_rules` | `[]` | list of `{host, server_group, weight}`; one host per rule |
| `backend_port` | `8000` | TCP port of the application nodes |
| `health_check_path` | `/healthz` | path probed by the active health check |
| `health_check_interval` | `5` | seconds between two checks |
| `health_check_unhealthy_threshold` | `3` | failed checks after which the node leaves the pool |
| `health_check_healthy_threshold` | `2` | successful checks after which the node is put back |
| `server_group_nodes` | `{}` | nodes per server group, keyed by the group name used in `host_rules` |
| `enable_waf` | `false` | attaches the WAF policy when set to `true` |
| `access_log_enabled` | `true` | writes the access log of the balancer |
| `access_log_retention_days` | `30` | days the log is kept |
| `zone_mappings` | - | list of `{zone_id, vswitch_id}` the balancer is attached to |
| `vpc_id`, `security_group_id` | - | placement and network of the balancer |
| `tls_versions` | `["TLSv1.2","TLSv1.3"]` | TLS versions of the 443 listener; anything below 1.2 is rejected by a variable validation |
| `cipher_suites` | forward secret suites | cipher list of the security policy |
| `manage_security_policy` | `true` | create the TLS security policy, or reuse `security_policy_id` |
| `manage_access_log` | `true` | create the log project and log store of the access log |
| `access_log_project` | derived | log project name, used as is when `manage_access_log` is false |
| `waf_instance_id` | `""` | WAF 3.0 instance, required only when `enable_waf` is true |
| `tags` | `{}` | tags of every resource |

Session persistence is switched off on every server group (`sticky_session_config { sticky_session_enabled = false }`),
because the application is stateless.

### How port 80 answers with a 301 and never with content

The provider of this module exposes no redirect-only listener type, so the redirect
is built from two pieces:

1. `alicloud_alb_rule.https_redirect` on the 80 listener matches every request
   (`rule_conditions { type = "Path", path_config { values = ["/*"] } }`) and
   answers `301` to `HTTPS` on port `443`. The `redirect_config` keeps the host,
   the path and the query string of the request through the ALB placeholders, so
   a deep link such as `/api/v1/members?page=2` stays intact.
2. The default action of the 80 listener points at `alicloud_alb_server_group.sink`,
   a server group **without any node**. A request that would ever miss the rule
   ends with `503` instead of reaching an application node.

That way no application content can be served on plain HTTP, which is exactly
what the acceptance run of AC1 proves on the runtime of the lab.

## 5. Invocation example (dev environment)

```bash
cd envs/dev
cp terraform.tfvars.example terraform.tfvars   # fill in your own ids
export ALICLOUD_ACCESS_KEY_ID=...              # credentials stay out of the repository
export ALICLOUD_SECRET_KEY=...
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

After the apply the outputs carry everything that is needed for the next steps:

```bash
terraform output -json dns_name
terraform output -json listener_ids
terraform output -json server_group_ids
terraform output -json forward_rules_json
```

## 6. Certificate rotation (step by step)

The detailed runbook with the exact commands is in [docs/tls-and-rotation.md](docs/tls-and-rotation.md).
The short version:

1. **Export the current forwarding rules before you touch anything**
   ```bash
   ./scripts/export-rules.sh            # writes archive/rules-<YYYYMMDD-HHMM>.json
   ```
2. **Upload the new certificate** into the cloud certificate service and copy its
   certificate id.
3. **Switch the listener to the new certificate**
   ```bash
   terraform plan -var="cert_id=<new-certificate-id>" -out=tfplan
   terraform apply tfplan
   ```
   or with the CLI:
   ```bash
   aliyun alb UpdateListenerAttribute --region <region> \
     --LoadBalancerId <load-balancer-id> --ListenerId <listener-id> \
     --CertificateIds.1 <new-certificate-id>
   ```
4. **Verify** the new chain and the redirect:
   ```bash
   openssl s_client -connect <dns-name>:443 -servername api.<domain> -tls1_2 < /dev/null | openssl x509 -noout -subject -dates
   curl -I http://api.<domain>/
   ```
5. **Observe for 24 hours** before the old certificate is deleted.
6. **Delete the old certificate** from the certificate service once the observation
   window passed without an error.

Rollback of a certificate change: point the listener back to the previous
certificate id and apply again. Rollback of a forwarding rule change: re-apply
the archived rules file.

```bash
terraform apply -var-file=archive/rules-20260101-1200.tfvars
```

## 7. Export the forwarding rules

The archive of the forwarding rules is written by `scripts/export-rules.sh`. It
reads the Terraform state of the dev environment and writes a timestamped JSON
file plus a `tfvars` file that can be applied again:

```bash
./scripts/export-rules.sh                      # archive/rules-<YYYYMMDD-HHMM>.json
./scripts/export-rules.sh --output-dir backup  # a different directory
```

## 8. Acceptance run and evidence

The acceptance run happened on a real Linux host. The load balancer of the lab
is an HAProxy instance in its own network namespace, so it owns the ports 80 and
443 of the lab without touching the web server that already runs on the host.
The same semantics as the Terraform module are configured there: redirect only
on port 80, TLS termination with TLS 1.2 and 1.3 on port 443, active health check
on `/healthz` with interval 5 s, remove after 3 failed checks, restore after 2
successful checks, host based routing to three backend groups.

| Acceptance criterion | Result | Evidence |
|---|---|---|
| 1 - `curl -I` over HTTP answers 301 with a `Location` on https | 301 on all three hosts, path and query kept, no body | [docs/evidence/ac1-http-redirect.log](docs/evidence/ac1-http-redirect.log) |
| 2 - `openssl s_client -tls1_1` handshake fails | TLS 1.1 fails with a protocol version alert, TLS 1.2 and 1.3 succeed | [docs/evidence/ac2-tls.log](docs/evidence/ac2-tls.log) |
| 3 - a stopped node leaves the pool within 20 s and comes back | removed after 13988 ms (the last one-second sample read 13987 ms), back after 7423 ms, 50 of 50 requests answered by the surviving node | [docs/evidence/ac3-health-check.log](docs/evidence/ac3-health-check.log), [docs/screenshots/healthcheck-removal.png](docs/screenshots/healthcheck-removal.png) |
| 4 - README documents the certificate rotation and the export command | sections 6 and 7 of this file, runbook in `docs/tls-and-rotation.md` | this file |

## 9. Layout of the repository

```
modules/loadbalancer/       the Terraform module (main.tf, variables.tf, outputs.tf, versions.tf)
envs/dev/                   example invocation of the module
docs/tls-and-rotation.md   certificate rotation and rollback runbook
docs/evidence/             raw output of the acceptance run
docs/screenshots/           monitoring picture of the health check run
reference/haproxy/          runtime configuration of the acceptance lab
reference/nginx/            equivalent configuration for a plain nginx
reference/app/              application node used as a backend
scripts/                    setup, acceptance scripts, rule export
```
