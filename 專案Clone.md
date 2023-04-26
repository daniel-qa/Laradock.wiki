laradock 專案如果複製至相同的主機，

則需要修改 .env 中的 COMPOSE_PROJECT_NAME，否則會與關連至原專案服務

```
# Define the prefix of container names.
# This is useful if you have multiple projects that use laradock to have separate containers per project.
COMPOSE_PROJECT_NAME=laradock_en
```