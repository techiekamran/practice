adb shell pm clear com.shiaahumsafar.app
adb shell monkey -p com.shiaahumsafar.app -c android.intent.category.LAUNCHER 1



---
hijab field error
return current.parent.switch(awaitable) # type: ignore[no-any-return,attr-defined] # noqa: E501
2026-12-06T08:15:03.954Z	^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-06T08:15:03.954Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/util/_concurrency_py3k.py", line 196, in greenlet_spawn
2026-12-06T08:15:03.954Z	value = await result
2026-12-06T08:15:03.954Z	^^^^^^^^^^^^
2026-12-06T08:15:03.954Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/dialects/postgresql/asyncpg.py", line 546, in _prepare_and_execute
2026-12-06T08:15:03.954Z	self._handle_exception(error)
2026-12-06T08:15:03.954Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/dialects/postgresql/asyncpg.py", line 497, in _handle_exception
2026-12-06T08:15:03.954Z	self._adapt_connection._handle_exception(error)
2026-12-06T08:15:03.954Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/dialects/postgresql/asyncpg.py", line 780, in _handle_exception
2026-12-06T08:15:03.954Z	raise translated_error from error
2026-12-06T08:15:03.954Z	sqlalchemy.exc.DBAPIError: (sqlalchemy.dialects.postgresql.asyncpg.Error) <class 'asyncpg.exceptions.InvalidTextRepresentationError'>: invalid input value for enum wear_hijab: "NO"
2026-12-06T08:15:03.954Z	[SQL: UPDATE profiles SET sub_caste_id=$1::INTEGER, recites_noha_hadeed=$2::yesno, wear_hijab=$3::wear_hijab, updated_at=now() WHERE profiles.id = $4::UUID]
2026-12-06T08:15:03.954Z	[parameters: (6, 'no', 'NO', UUID('5cc37847-36b6-4da0-b69f-3e551cd9ecf4'))]
2026-12-06T08:15:03.954Z	(Background on this error at: https://sqlalche.me/e/20/dbapi)
600 log(s)


---

family section error:

2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/engine/base.py", line 1967, in _exec_single_context
2026-12-06T08:18:37.612Z	self.dialect.do_execute(
2026-12-06T08:18:37.612Z	cursor.execute(statement, parameters)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/dialects/postgresql/asyncpg.py", line 568, in execute
2026-12-06T08:18:37.612Z	self._adapt_connection.await_(
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/util/_concurrency_py3k.py", line 132, in await_only
2026-12-06T08:18:37.612Z	return current.parent.switch(awaitable) # type: ignore[no-any-return,attr-defined] # noqa: E501
2026-12-06T08:18:37.612Z	^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-06T08:18:37.612Z	value = await result
2026-12-06T08:18:37.612Z	^^^^^^^^^^^^
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sqlalchemy/dialects/postgresql/asyncpg.py", line 546, in _prepare_and_execute
2026-12-06T08:18:37.612Z	self._handle_exception(error)
2026-12-06T08:18:37.612Z	self._adapt_connection._handle_exception(error)
2026-12-06T08:18:37.612Z	raise translated_error from error
2026-12-06T08:18:37.612Z	sqlalchemy.dialects.postgresql.asyncpg.AsyncAdapt_asyncpg_dbapi.Error: <class 'asyncpg.exceptions.InvalidTextRepresentationError'>: invalid input value for enum parent_employment: "RETIRED"
2026-12-06T08:18:37.612Z	The above exception was the direct cause of the following exception:
2026-12-06T08:18:37.612Z	Traceback (most recent call last):
2026-12-06T08:18:37.612Z	response = await call_next(request)
2026-12-06T08:18:37.612Z	^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/starlette/middleware/base.py", line 168, in call_next
2026-12-06T08:18:37.612Z	raise app_exc from app_exc.__cause__ or app_exc.__context__
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/starlette/middleware/base.py", line 144, in coro
2026-12-06T08:18:37.612Z	await self.app(scope, receive_or_disconnect, send_no_error)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sentry_sdk/integrations/starlette.py", line 298, in _sentry_exceptionmiddleware_call
2026-12-06T08:18:37.612Z	await old_call(self, scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sentry_sdk/integrations/starlette.py", line 200, in _create_span_call
2026-12-06T08:18:37.612Z	return await old_call(app, scope, new_receive, new_send, **kwargs)
2026-12-06T08:18:37.612Z	^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/starlette/middleware/exceptions.py", line 63, in __call__
2026-12-06T08:18:37.612Z	await wrap_app_handling_exceptions(self.app, conn)(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/starlette/_exception_handler.py", line 53, in wrapped_app
2026-12-06T08:18:37.612Z	raise exc
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/starlette/_exception_handler.py", line 42, in wrapped_app
2026-12-06T08:18:37.612Z	await app(scope, receive, sender)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/sentry_sdk/integrations/starlette.py", line 200, in _create_span_call
2026-12-06T08:18:37.612Z	return await old_call(app, scope, new_receive, new_send, **kwargs)
2026-12-06T08:18:37.612Z	^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/fastapi/middleware/asyncexitstack.py", line 18, in __call__
2026-12-06T08:18:37.612Z	await self.app(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/starlette/routing.py", line 660, in __call__
2026-12-06T08:18:37.612Z	await self.middleware_stack(scope, receive, send)
2026-12-06T08:18:37.612Z	await route.handle(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/fastapi/routing.py", line 1839, in handle
2026-12-06T08:18:37.612Z	await self.original_router.handle(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/fastapi/routing.py", line 2894, in handle
2026-12-06T08:18:37.612Z	await included_router._handle_selected(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/fastapi/routing.py", line 1850, in _handle_selected
2026-12-06T08:18:37.612Z	await route.handle(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/fastapi/routing.py", line 1839, in handle
2026-12-06T08:18:37.612Z	await self.original_router.handle(scope, receive, send)
2026-12-06T08:18:37.612Z	File "/usr/local/lib/python3.12/site-packages/fastapi/routing.py", line 2894, in handle
2026-12-06T08:18:37.612Z	await included_router._handle_selected(scope, receive, send)
2026-12-06T08:18:37.612Z	await route.handle(scope, receive, send)

