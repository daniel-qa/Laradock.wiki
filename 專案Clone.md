laradock 專案如果複製至相同的主機，

1.則需要修改 .env 中的 COMPOSE_PROJECT_NAME，否則會與關連至原專案服務

```
# Define the prefix of container names.
# This is useful if you have multiple projects that use laradock to have separate containers per project.
COMPOSE_PROJECT_NAME=laradock_en
```
2.修改 wokrkspace 的 port

```
WORKSPACE_VUE_CLI_SERVE_HOST_PORT

將預設 8088 改為不同的 port, 例如 8888

WORKSPACE_VUE_CLI_UI_HOST_PORT=8001

改為 8222

WORKSPACE_ANGULAR_CLI_SERVE_HOST_PORT=4200

改為 4201

WORKSPACE_BROWSERSYNC_UI_HOST_PORT=3000

改為 3300

WORKSPACE_BROWSERSYNC_HOST_PORT=3008

改為 3308

WORKSPACE_SSH_PORT=2222

改為 3222

PHP_FPM_XDEBUG_PORT=9003

改為 9004

VARNISH_BACKEND_PORT=81

改為 82

```