# Hi, I'm Richy

**Linux 运维工程师** · 高可用 / 容器化 / 可观测性 / AIOps

我主要参与 Linux 业务系统的接入层与基础环境建设：使用 Nginx + Keepalived 保障入口稳定，通过 Docker 和 CI/CD 管理交付，借助 Prometheus、Grafana、Alertmanager 观察系统状态。相比把组件跑起来，我更关注它能否长期稳定地支撑业务。

## 核心项目

| 项目 | 重点 | 技术 |
| --- | --- | --- |
| [richy-dify-mysql-aiops](https://github.com/Ricardorich33/richy-dify-mysql-aiops) | 自然语言驱动 MySQL 运维：受控探查、SQL 分级执行、审计与结果总结 | Dify、MySQL MCP、MySQL、Docker |
| [ansible-linux-ops-demo](https://github.com/Ricardorich33/ansible-linux-ops-demo) | 批量巡检、主机基线与滚动发布，配置健康检查和失败即停 | Ansible、Nginx、Linux |
| [prometheus-monitoring-template](https://github.com/Ricardorich33/prometheus-monitoring-template) | 主机、容器和 HTTP 探针的一站式监控模板 | Prometheus、Grafana、Alertmanager、Blackbox |

## 项目导航

### 稳定性与可观测性

- [nginx-keepalived-ha](https://github.com/Ricardorich33/nginx-keepalived-ha)：Nginx + Keepalived 高可用配置与故障排查
- [monitoring-alerts](https://github.com/Ricardorich33/monitoring-alerts)：Prometheus 告警规则、Alertmanager 路由和 Grafana 看板
- [docker-compose-stacks](https://github.com/Ricardorich33/docker-compose-stacks)：监控、Web 应用、MySQL/Redis 的 Compose 模板

### 自动化与运维工具

- [ops-scripts](https://github.com/Ricardorich33/ops-scripts)：服务健康检查、容器状态、MySQL/Redis 备份、日志清理等脚本
- [ansible-playbooks](https://github.com/Ricardorich33/ansible-playbooks)：主机初始化、Nginx 和 Docker 自动化
- [server-init](https://github.com/Ricardorich33/server-init)：服务器初始化与 SSH、内核参数安全加固
- [ci-cd-examples](https://github.com/Ricardorich33/ci-cd-examples)：GitHub Actions 与 Jenkins 发布示例

### 实践记录

- [ops-notes](https://github.com/Ricardorich33/ops-notes)：Nginx、MySQL、Redis、Docker、Prometheus 实践笔记

## 技术栈

- **系统与接入**：Linux、Nginx、Keepalived、TCP/IP
- **容器与部署**：Docker、Docker Compose、镜像构建、CI/CD
- **数据与缓存**：MySQL、Redis 日常运维、备份恢复与问题处理
- **监控告警**：Prometheus、Grafana、Zabbix、Alertmanager
- **自动化**：Shell、Ansible、GitHub Actions、Jenkins

## 开源参与

- [devops-exercises #10675](https://github.com/bregman-arie/devops-exercises/pull/10675)：补充容器 OOM kill 与应用退出的排查题
- [Orbit #165](https://github.com/jianghailong-xy/orbit/pull/165)：补充 Compose 网关的 Caddy / nginx TLS 反向代理文档

## 联系

- GitHub：[@Ricardorich33](https://github.com/Ricardorich33)
- Email：richycala@163.com

欢迎交流 Linux 运维、监控告警、自动化与 AIOps。