# CoreDNS for TOS

CoreDNS serves DNS records using a Corefile and plugins. Install the package for your NAS architecture on TOS 7 with Docker Engine.

From the NAS, use a DNS client such as `dig` to query the bundled record over UDP and TCP. Each command should return `192.0.2.53`, an address reserved for examples.

```sh
dig +short @127.0.0.1 -p 19232 status.tos.test A
dig +tcp +short @127.0.0.1 -p 19232 status.tos.test A
```

Find the Docker volume mounted at `/config` in the CoreDNS container. Replace `VOLUME_NAME` with its name, run the command below on the NAS, and edit `/tmp/coredns/Corefile` with `vi`. Restart CoreDNS after saving. Keep the configured DNS listener on container port 1053 for the existing port mappings.

```sh
docker run --rm -it --network none --user 65532:65532 -v VOLUME_NAME:/tmp \
  busybox:1.37.0@sha256:a7dbc319b1438115a207e11930dc4bb3e643dcb3ec0bdd694bb36cd8fad289ec sh
```

Back up the configuration volume. If you publish DNS for other devices, configure the port binding and network access for your intended clients. The sample zone is local and uses no external resolver.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。服务使用 NAS 本机回环的 TCP 和 UDP 端口 19232。可用上方命令查询示例记录 `status.tos.test`。

在 Docker 管理器中找到 CoreDNS 挂载到 `/config` 的卷名，替换上方命令的 `VOLUME_NAME`，在 NAS 终端执行后用 `vi /tmp/coredns/Corefile` 编辑配置。保存后重启。保留容器内 DNS 监听端口 1053，并备份配置卷。

[CoreDNS manual / 使用手册](https://coredns.io/manual/toc/) · [Hosts plugin / Hosts 插件](https://coredns.io/plugins/hosts/) · [Upstream license / 上游许可证](https://github.com/coredns/coredns/blob/v1.15.0/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
