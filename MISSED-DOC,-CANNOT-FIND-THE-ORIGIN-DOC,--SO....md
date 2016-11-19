**And new I also can not recall the code...**

## 流程

```
请求 -> 权限验证 -> 预处理（表单验证）-> 业务逻辑 -> 记录日志（statsd, sentry, logging，用户操作...）-> 序列化 -> 响应
```

## 请求

GET /api/xxx

| 字段  | 必须 | 描述 |
|------|------|-----|
| field1 | 是 | 代表xx |
| field2 | 否 | 代表...|

```json
{
	"field1": "xx",
	"field2": "XXX"
}
```

## 响应

### 正常

基本
```json
{
	"status": 0,
	"data": ...
}
```

列表（分页）
```json
{
	"status": 0,
	"data": {
		"num": 10,
		"perPage": 10,
		"page": 2,
		"precvPage": "/api/list?page=1&perPage=10",
		"nextPage": "/api/list?page=3&perPage=10",
		"items": [...]
	}
}
```

...

错误
```json
{
	"status": 123/456,
	"reason": "xxxxxxxxxx"
}
```
| 错误码 | 原因 |
|------|-----|
| 123 | xxxx |
| 124 | xxxx |

### 错误设计

```json
{
	"status": 1**,
	"reason": "xxx"
}
```

为了方便扩展直接预留一个区间，特定的错误以特定的数字开头

| 错误码 | 描述 |
|--------|--------|
| 1-99 | 预留，包括系统异常，从其他系统请求数据异常 |
| 1xx  | 请求用户信息错误 |
| 2xx  | 请求配置信息错误，比如 APP ID 不合法 |
| 3xx | ... |
| 4xx | ... |


## 简单代码描述

```python
class Error(Exception):
    def __init__(self, code, message):
	self.code = code
        self.message = reason
    def as_dict(self):
	return {
	    "status": self.code,
	    "reason": self.message,
	}

ERRORS = [
    {
        "name": "DBError",
	"code": 22,
	"reason": "operate DB error"
    },
    {
        "name": "UserNameRequired",
        "344": 344,
        "reason": "The field \"username\" is required", 
    },
    {
	"name": "UserNameNotExists",
	"code": 345,
	"reason": "username not exists"
    }，
    ...
]

def _make_error_class(cls_name, code, reason):
    def __init__(self):
        super(self.__class__, self).__init__(code, reason)
    bases = (Error,)
    attrs = {'__init__': __init__}
    return type(cls_name, bases, attrs)

for error in ERRORS():
    error_cls = _make_error_class(error["name"], error["code"], error["reason"])
    globals()[error["name"]] = error_cls


def decorator(method):
    def _wrapper(*args, **kwargs):
	try:
	    res = method(*args, **kwargs)
	    data = {"status": 0, "data": res}
	except Error as e:
	    log(e)
	    data = e.as_dict()
	finally:
	    log_or_hook()
	return jsonify(data)
    return _wrapper

@decorator
def handle_request(*args):
    if validate_error:
        raise UserNameRequired()
    if sth:
	raise DBError()
    result = handle() # query db, kvdb, huskar, etc.
    return result
```
