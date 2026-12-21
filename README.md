sa_webhook_helper
=================

Role to install [webhook](https://github.com/adnanh/webhook) helper on unix
based box — a lightweight incoming webhook server to run shell commands —
as a systemd service running under a dedicated unprivileged user.

Version is controlled by the `webhook_version` parameter (plus its pinned
`webhook_checksum`, the sha256 of the release tarball from the GitHub
release — bump both together).


Example:

Simple

```YAML


     - {
         role: "sa_webhook_helper",
       }

```

```YAML


     - {
         role: "sa_webhook_helper",
         webhook_version: "2.8.3",
         webhook_port: 8999,
         webhook_listen: "0.0.0.0"
       }

```

Hooks are data-driven: `webhook_hooks` is rendered verbatim into
`hooks.json` (upstream schema: [Hook
Definitions](https://github.com/adnanh/webhook/wiki/Hook-Definitions)),
so hook configuration lives with the rest of your playbook vars:

```YAML

     - {
         role: "sa_webhook_helper",
         webhook_hooks: [
           {
             "id": "deploy",
             "execute-command": "/usr/local/bin/deploy.sh",
             "command-working-directory": "/srv/app",
             "response-message": "Deploying...",
             "include-command-output-in-response": true,
             "pass-arguments-to-command": [
               { "source": "payload", "name": "branch" }
             ],
             "trigger-rule": {
               "match": {
                 "type": "value",
                 "value": "releasesecret",
                 "parameter": { "source": "header", "name": "X-Deploy-Token" }
               }
             }
           }
         ],
       }

```


Webhook binary parameters
-------------------------

```
  -cert string          path to the HTTPS certificate pem file (default "cert.pem")
  -cipher-suites string comma-separated list of supported TLS cipher suites
  -header value         response header to return, in name=value format, use multiple times
  -hooks value          path to the json file containing defined hooks the webhook
                        should serve, use multiple times to load from different files
  -hotreload            watch hooks file for changes and reload them automatically
                        (SIGUSR1/SIGHUP also reload)
  -http-methods string  comma-separated list of http methods allowed globally
  -ip string            ip the webhook should serve hooks on (default "0.0.0.0")
  -key string           path to the HTTPS certificate private key pem file (default "key.pem")
  -list-cipher-suites   list available TLS cipher suites
  -logfile string       path of the file the webhook logs to (implies -verbose)
  -max-multipart-mem int    maximum memory for multipart form parsing (default 1048576)
  -nopanic              do not panic if hooks cannot be loaded when not in verbose mode
  -pidfile string       path of the file the webhook writes its pid to
  -port int             port the webhook should serve hooks on (default 9000)
  -secure               use HTTPS instead of HTTP
  -socket string        path to a unix socket the webhook should serve on
  -template             parse hooks file as a Go template
  -tls-min-version string   minimum TLS version (1.0, 1.1, 1.2, 1.3) (default "1.2")
  -urlprefix string     url prefix to use for served hooks (protocol://yourserver:port/PREFIX/:hook-id) (default "hooks")
  -verbose              show verbose output
  -version              display webhook version and quit
  -x-request-id         use X-Request-Id header, if present, as request id
```

Extra binary parameters can be passed through the `webhook_params` variable,
e.g. `"-secure -cert /etc/ssl/cert.pem -key /etc/ssl/key.pem"`.


Consuming webhooks
------------------

Hook definitions go into the `webhook_hooks` list. Below are the classic
guarding patterns, each with a live curl transcript.

### Limit by ip whitelist

```YAML

webhook_hooks:
  - id: dateip
    execute-command: /bin/date
    command-working-directory: /tmp
    include-command-output-in-response: true
    include-command-output-in-response-on-error: true
    response-message: "Executing dateip script"
    pass-arguments-to-command: []
    trigger-rule:
      match:
        type: ip-whitelist
        ip-range: "192.168.88.1/24"

```

### Limit by header

```YAML

  - id: dateheader
    execute-command: /bin/date
    command-working-directory: /tmp
    include-command-output-in-response: true
    include-command-output-in-response-on-error: true
    response-message: "Executing dateip script"
    pass-arguments-to-command: []
    trigger-rule:
      match:
        type: value
        value: SOMETOKEN
        parameter:
          source: header
          name: X-Cypress-Token

```

```sh

curl -i -H "X-Cypress-Token: SOMETOKEN" http://192.168.88.11:8999/hooks/dateheader

HTTP/1.1 200 OK
Date: Mon, 27 Jan 2020 11:49:48 GMT
Content-Length: 29
Content-Type: text/plain; charset=utf-8

Mon Jan 27 11:49:48 UTC 2020
```

### Dummy hook with limit by get parameter

```YAML

  - id: dateget
    execute-command: /bin/date
    response-message: "Executing simple webhook..."
    include-command-output-in-response: true
    include-command-output-in-response-on-error: true
    trigger-rule:
      match:
        type: value
        value: "42"
        parameter:
          source: url
          name: token

```

```sh
curl -i http://192.168.88.11:8999/hooks/dateget?token=42

HTTP/1.1 200 OK
Date: Mon, 27 Jan 2020 12:12:15 GMT
Content-Length: 29
Content-Type: text/plain; charset=utf-8

Mon Jan 27 12:12:15 UTC 2020

```

More notes on webhook configurations

https://github.com/adnanh/webhook/tree/master/docs


You can either expose services directly on configured port,
or wrap it to some virtual folder of your webserver, for example, nginx:

```conf

location /cypress/ {

    proxy_set_header        Host $host;
    proxy_set_header        X-Real-IP $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header        X-Forwarded-Proto $scheme;

    proxy_pass          http://localhost:8999;
    proxy_read_timeout  900;

    rewrite  ^/cypress/(.*)  /$1 break;
}
```


Role variables
--------------

| variable            | default                | meaning                                                               |
|---------------------|------------------------|-----------------------------------------------------------------------|
| `webhook_version`   | `2.8.3`                | upstream release tag                                                  |
| `webhook_checksum`  | tarball sha256         | release integrity pin, update with the version                        |
| `webhook_dir`       | `/opt/webhook-helper`  | install layout root (versioned dirs + `current` symlink)              |
| `webhook_binary`    | `current/webhook`      | binary path used by the service                                       |
| `webhook_config_file` | `hooks.json` in dir  | rendered hooks definition                                             |
| `webhook_listen`    | `0.0.0.0`              | listen address                                                        |
| `webhook_port`      | `8999`                 | listen port, hooks are served at `/hooks/<id>`                        |
| `webhook_urlprefix` | `hooks`                | URL prefix                                                            |
| `webhook_user`      | `webhook`              | unprivileged service user; hook commands execute as this user         |
| `webhook_state_dir` | `/var/lib/webhook`     | writable working directory for the service                            |
| `webhook_hooks`     | `[]`                   | rendered verbatim into `hooks.json`                                   |
| `webhook_hotreload` | `true`                 | `-hotreload`: in-place hooks edits reload live (SIGUSR1/SIGHUP too); ansible re-renders restart the service |
| `webhook_params`    | `""`                   | extra CLI flags, e.g. `-secure -cert /path -key /path`                |
| `webhook_env`       | `{}`                   | environment variables for the service                                 |


Testing
-------

QEMU/libvirt molecule matrix (ubuntu2404, debian13). The verify step
proves the advertised functionality live: a full-featured hooks set is
deployed and exercised against a local
[go-httpbin](https://github.com/mccutchen/go-httpbin) echo upstream —
trigger rules (value + HMAC signature), custom mismatch/success response
codes, argument and environment passing, command output capture (also on
failure), http-methods restriction, and hot reload without a service
restart. A docker-based molecule scenario (install-only) runs in CI.

```bash
make molecule-libvirt          # full KVM/QEMU suite
make molecule-libvirt-converge # converge iteration gate
make molecule-docker           # CI-shaped docker scenario
```


Usage with ansible galaxy workflow
----------------------------------

If you installed the sa_webhook_helper role using the command

`
   ansible-galaxy install softasap.sa_webhook_helper
`

the role will be available in the folder library/softasap.sa_webhook_helper
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa_webhook_helper"
       }

```

requirements.yml snippet:

```YAML
- src: softasap.sa_webhook_helper
  name: sa_webhook_helper
```


Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html
