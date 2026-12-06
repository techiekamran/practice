adb shell pm clear com.shiaahumsafar.app
adb shell monkey -p com.shiaahumsafar.app -c android.intent.category.LAUNCHER 1



---

2026-12-06 15:18:44 | [33mWARNING[0m | app.core.exceptions:validation_exception_handler:41 | Validation error
2026-12-06T15:18:44.847Z	2026-12-06 15:18:44 | [32mINFO[0m | app.core.middleware:dispatch:60 | HTTP response

Surrounding logs

Expand

Side pane

@timestamp
2026-12-06T15:18:44.847Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/b5df82d8e1994b5b8774feb84bb67022

@message
2026-12-06 15:18:44 | [32mINFO[0m | app.core.middleware:dispatch:60 | HTTP response
2026-12-06T15:18:44.849Z	172.31.25.88:49956 - "PUT /api/v1/admin/announcements/a9c2f9f3-8835-47a1-8879-2e1178f3b961 HTTP/1.1" 422
2026-12-06T15:19:07.801Z	2026-12-06 15:19:07 | [32mINFO[0m | app.core.middleware:dispatch:60 | HTTP response
2026-12-06T15:19:07.802Z	172.31.39.142:28348 - "GET /api/v1/health/ready HTTP/1.1" 200
2026-12-06T15:19:07.950Z	2026-12-06 15:19:07 | [32mINFO[0m | app.core.middleware:dispatch:60 | HTTP response
2026-12-06T15:19:07.951Z	172.31.25.88:34906 - "GET /api/v1/health/ready HTTP/1.1" 200
2026-12-06T15:19:08.068Z	2026-12-06 15:19:08 | [32mINFO[0m | app.core.middleware:dispatch:60 | HTTP response
2026-12-06T15:19:08.069Z	172.31.7.102:22732 - "GET /api/v1/health/ready HTTP/1.1" 200
2026-12-06T15:19:17.940Z	2026-12-06 15:19:17 | [33mWARNING[0m | app.core.exceptions:validation_exception_handler:41 | Validation error
