## Exit codes

| Code | Meaning |
|---|---|
| `0` | Converged (or nothing to do) |
| `1` | A bounce failed, the lock is held, the run was interrupted, `undo` had nothing to undo, or Docker/Compose returned an error |
| `2` | Configuration, validation or pull error, an unknown SERVICE name, or a bad flag; nothing changed |

On `1` from a failed bounce the old version is still serving: old replicas are only drained as new ones become happy.

## A new release never becomes healthy

```text
12:04:31 api: demo-api-app-3: not healthy within bounce_health_timeout
```

`up` removes every new replica that is not healthy and exits `1`; healthy new replicas and the remaining old ones keep serving. To find out why:

1. **Watch it come up.** Run `docker bouncer up` again and, in another terminal, `docker bouncer ps` (role `new`, Docker `HEALTH`) and `docker bouncer logs api --follow`.
2. **Check the health path.** Envoy sends `GET <healthcheck.uri>` (default `/health`) to the **first** port in `ports:`/`expose:` and expects exactly `200`. A redirect, a `204`, or a health endpoint on another port fails. From a container on the same network:

   ```sh
   docker run --rm --network demo_default curlimages/curl -si http://demo-api-app-3:8080/health
   ```

3. **Check the Docker healthcheck**, if the service has one. A replica is not put behind Envoy until Docker reports it `healthy`, and Docker's default interval is 30s. `docker inspect --format '{{json .State.Health}}' demo-api-app-3` shows the last results.
4. **Ask Envoy.** The proxy's admin interface listens on `127.0.0.1:9901` inside the proxy container (`19901` if the Service uses port 9901; the `bouncer.admin-port` label says which). The image has no curl, so use bash:

   ```sh
   docker exec demo-api-1 bash -c 'exec 3<>/dev/tcp/127.0.0.1/9901 &&
     printf "GET /clusters HTTP/1.1\r\nHost: x\r\nConnection: close\r\n\r\n" >&3 && cat <&3' | grep -E "hostname|health_flags"
   ```

   Each replica should show `health_flags::healthy` in every `port-<N>` cluster. `/failed_active_hc` means Envoy's check is failing.

5. **Give it more time** if the app is just slow to start: raise `bounce_health_timeout` (default `300s`).

## Bounce in progress (lock)

```text
bounce in progress by alice@host pid 4242 since 2026-10-03T12:00:00Z (use --force-unlock if it is gone)
```

Another `up` or `undo` holds the project's lock, or one was killed (SIGKILL, crash, power loss) without releasing it. `docker bouncer ls` shows the project as `bouncing` while the lock exists.

- If the owner is still running, wait for it.
- If it is gone, `docker bouncer up --force-unlock` takes the lock over and resumes the bounce. Or remove it by hand: `docker rm <project>-bouncer-lock`.
- Doing nothing also works: a lock older than `max(5m, bounce_health_timeout × number of Services)` is taken over by the next run.

Ctrl-C and SIGTERM release the lock; a second Ctrl-C kills the process and may leave it.

`lock image … is not present locally, pull it first`: the lock container is created from the proxy image. This happens with `--pull never` when that image is missing; run `docker bouncer pull` once.

## Proxy definition changed

```text
warning: api: proxy definition changed; recreating it interrupts traffic briefly
```

Something the proxy is built from changed, such as `proxy_image`, `ports:`, `expose:`, networks or aliases, `logging`, or `x-bouncer.healthcheck.uri`, or a new docker-bouncer version renders a different Envoy config. Compose recreates the proxy container before the bounce, so the Service is unreachable for the seconds Envoy takes to start and the replicas take to pass their first health check. Nothing else is lost: the replicas keep running and the new proxy's list is rebuilt by the same run. Make such changes in a quiet moment.

## Port collisions

- **Host port already in use.** The proxy publishes the Service's `ports:`. If another process or container holds a host port, Compose fails to start the proxy and `up` exits `1`. Under plain Compose the same file would fail the same way.
- **Two Services on the same container port** is fine: each has its own proxy and hostname (`api:8080`, `worker:8080`).
- **Port 9901.** Envoy's admin interface uses `127.0.0.1:9901` inside the proxy. A Service that serves on 9901 moves admin to `19901` automatically. A Service that uses both 9901 and 19901 is rejected: `admin port: both 9901 and 19901 are service ports`.
- **`<S>-app` already exists.** A Service `api` reserves the name `api-app` for its replicas; rename the other service.

## Envoy rejected or did not apply a list update

```text
envoy rejected the cluster update for api
envoy did not apply the cluster update for api within 10s
```

Bouncer writes the replica list into the proxy and waits for Envoy to confirm it. If Envoy rejects it or does not apply it within 10 seconds, the bounce stops before draining anything and `up` exits `1`. Look at `docker bouncer logs api --proxy`. A custom `proxy_image` that is not the official Ubuntu-based Envoy image is the usual cause.

`proxy not ready` means the proxy's admin interface did not answer within a minute of the run starting; check the proxy logs and that the container is running.

## A change did not trigger a bounce

- **Only a value inside an `env_file` changed.** Keys from env files are stripped from the stored spec (so secrets never land in labels), and so is their effect on the spec hash. Change something else in the service, such as a label, to roll the new values out.
- **Only `x-bouncer` settings changed.** They are not part of the replica spec; they apply to the next bounce.
- **Only `deploy.replicas` changed.** That scales without a bounce, by design.
- **`up SERVICE` named a different Service.** Only named Services are bounced.

## Clients see the proxy's address, not theirs (no X-Forwarded-For)

The proxy does not append `X-Forwarded-For` today: Envoy runs with its default `use_remote_address: false`, so it neither adds the client's address nor rewrites the header. What the app sees:

- the TCP peer is the proxy container;
- `X-Forwarded-For` and `X-Forwarded-Proto` sent by the client (or by a load balancer in front) pass through unchanged;
- `Host` is preserved;
- Envoy adds an `x-request-id` header.

If you need the client address, put a reverse proxy that sets `X-Forwarded-For` in front of the Service. Appending `X-Forwarded-For` in the proxy itself is planned.

## `docker compose` and Bouncer disagree

Plain `docker compose up` on the same project replaces the proxy with the app; see [Operations](Operations#recovering-from-plain-docker-compose-up). `docker bouncer config` output cannot be loaded by plain Compose either. Use the `docker bouncer` commands for Bouncer projects.
