adb shell pm clear com.shiaahumsafar.app
adb shell monkey -p com.shiaahumsafar.app -c android.intent.category.LAUNCHER 1



---

2026-12-03T18:10:59.001Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
    return await dependant.call(**values)
2026-12-03T18:10:59.001Z	^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-03T18:10:59.001Z	File "/app/app/api/v1/endpoints/auth.py", line 148, in login_confirm_otp
2026-12-03T18:10:59.001Z	return await confirm_login_otp(session, payload)

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.001Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
    return await confirm_login_otp(session, payload)
2026-12-03T18:10:59.001Z	^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.001Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-03T18:10:59.001Z	File "/app/app/services/auth_service.py", line 802, in confirm_login_otp

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.001Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
  File "/app/app/services/auth_service.py", line 802, in confirm_login_otp
2026-12-03T18:10:59.001Z	await record_deletion_restored(session, user.id)

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.001Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
    await record_deletion_restored(session, user.id)
2026-12-03T18:10:59.001Z	^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-03T18:10:59.001Z	NameError: name 'record_deletion_restored' is not defined

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.001Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
NameError: name 'record_deletion_restored' is not defined
2026-12-03T18:10:59.581Z	2026-12-03 18:10:59 | [31mERROR[0m | app.core.exceptions:unhandled_exception_handler:62 | Unhandled exception

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.581Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
2026-12-03 18:10:59 | [31mERROR[0m | app.core.exceptions:unhandled_exception_handler:62 | Unhandled exception
2026-12-03T18:10:59.581Z	+ Exception Group Traceback (most recent call last):

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.581Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
  + Exception Group Traceback (most recent call last):
2026-12-03T18:10:59.581Z	| File "/usr/local/lib/python3.12/site-packages/starlette/_utils.py", line 85, in create_collapsing_task_group

Surrounding logs

Expand

Side pane

@timestamp
2026-12-03T18:10:59.581Z

@log
296760889289:/aws/ecs/default/matrimonial-api-staging-fafd

@logStream
ecs/Main/a20ffd5aa3b34ef09cec57e3534b0e11

@message
  |   File "/usr/local/lib/python3.12/site-packages/starlette/_utils.py", line 85, in create_collapsing_task_group
2026-12-03T18:10:59.581Z	| async with anyio.create_task_group() as tg:
2026-12-03T18:10:59.581Z	| ^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-03T18:10:59.581Z	| File "/usr/local/lib/python3.12/site-packages/anyio/_backends/_asyncio.py", line 815, in __aexit__
