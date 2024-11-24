
# 5.1 依赖注入

 创建 dependencies1.py 文件，并按照教程输入：

```python
from typing import Annotated
from fastapi import Depends, FastAPI
app = FastAPI()

async def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_items(commons: Annotated[dict, Depends(common_parameters)]):
    return commons

@app.get("/users/")
async def read_users(commons: Annotated[dict, Depends(common_parameters)]):
    return commons
```
1. common_parameters 是一个异步函数，接受三个参数：
	- q：可选的查询字符串参数，默认为 None。
	- skip：用于分页的跳过数量，默认为 0。
	- limit：用于分页的限制数量，默认为 100。
	函数返回一个字典，包含这些参数的值。
2. async def read_items(...)：路由处理函数，接收一个参数 commons。
	- commons: Annotated[dict, Depends(common_parameters)]：
	- 使用 Depends(common_parameters) 表示 commons 参数依赖于 common_parameters 函数。
	- Annotated[dict, ...] 用于指定 commons 的类型为字典。
	- 函数返回 commons，即调用 common_parameters 函数的返回值。
测试：
1. 访问 http://127.0.0.1:8000/items/?q=test&skip=10&limit=20，返回的 JSON 响应将是：
```json
{
	"q": "test",
	"skip": 10,
    "limit": 20
}
```
2. 访问 http://127.0.0.1:8000/users/?q=test，返回的 JSON 响应将是：
```json
{
	"q": "test",
	"skip": 0,
    "limit": 100
}    
```


有部分代码是重复的，可以做简化，并把Annotated变量存储在CommonsDep，简化代码调用
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

async def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

CommonsDep = Annotated[dict, Depends(common_parameters)]

@app.get("/items/")
async def read_items(commons: CommonsDep):
    return commons

@app.get("/users/")
async def read_users(commons: CommonsDep):
    return commons
```

编写测试用例 test_dependencies1.py
```python
import pytest
from fastapi.testclient import TestClient
from FirstTryFastAPI.dependencies1 import app # 导入 FastAPI 应用

@pytest.fixture
def client():
	"""创建一个测试客户端的 fixture"""
	return TestClient(app)

@pytest.mark.parametrize("path, params, expected", [
	("/items/", {"q": "test", "skip": 10, "limit": 20}, {"q": "test", "skip": 10, "limit":20}),
	("/users/", {"q": "test"}, {"q": "test", "skip": 0, "limit": 100}),
])

def test_routes(client, path, params, expected):
	"""测试多个路由的参数化测试"""
	response = client.get(path, params=params)
	assert response.status_code == 200
	assert response.json() == expected
```
执行
```bash
ruff check . --fix
pytest tests/test_dependencies1.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/01.png)

# 5.2 类作为依赖注入

依赖注入的关键项是**callable**, 函数，类，实例都可以做为依赖项。可调用对象可以有传入参数或无传入参数。

基于 5.1 dependencies1.py 文件做一些重构
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

async def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

CommonsDep = Annotated[dict, Depends(common_parameters)]

@app.get("/items/")
async def read_items(commons: CommonsDep):
    return commons

@app.get("/users/")
async def read_users(commons: CommonsDep):
    return commons
```

将common_parameters 改造为一个类CommonQueryParams
重构完的dependencies2.py
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

class CommonQueryParams:
    def __init__(self, q: str | None = None, skip: int = 0, limit: int = 100):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):
	return commons
```
编写测试代码
test_dependencies2.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.dependencies2 import app # 导入 FastAPI 应用

client = TestClient(app)

def test_read_items_with_query_params():
	response = client.get("/items/?q=test&skip=0&limit=10")
	assert response.status_code == 200
	assert response.json() == {
		"q": "test",
		"skip": 0,
		"limit": 10
	}


def test_read_items_without_query_params():
	response = client.get("/items/")
	assert response.status_code == 200
	assert response.json() == {
		"q": None,
		"skip": 0,
		"limit": 100
	}
```

执行
```bash
ruff check . --fix
pytest tests/test_dependencies2.py
```
结果截图

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/02.png)
比较重构完的dependencies2.py和教程上的写法（如下图）有一定的差异。
```python
from fastapi import Depends, FastAPI
app = FastAPI()

class CommonQueryParams:
    def __init__(self, q: str | None = None, skip: int = 0, limit: int = 100):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(commons: CommonQueryParams = Depends(CommonQueryParams)):
    return commons

@app.get("/users/")
async def read_users(commons: CommonQueryParams = Depends(CommonQueryParams)):
    return commons
```
不同点如下：
```python
# dependencies2。py
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):

# 教程
async def read_items(commons: CommonQueryParams = Depends(CommonQueryParams)):
```
写法其实没有不同，都可以

1. 使用了 Annotated 来明确指定 commons 的类型为 CommonQueryParams，并且它依赖于 Depends(CommonQueryParams)，提供了更明确的类型提示和元数据，适合需要为参数添加额外元数据的场景。
2. 直接使用 Depends(CommonQueryParams) 作为默认参数，直接在参数列表中定义了依赖项，更简洁直接。

两种写法都可以。

其他的变种写法
```python
# 变种写法 1
async def read_items(commons: Annotated[Any, Depends(CommonQueryParams)]):

# 变种写法 2
async def read_items(commons: Annotated[CommonQueryParams, Depends()]):
```

变种写法 1：
1. commons: Annotated[ CommonQueryParams, ... ]  , FastAPI 不会将其用于数据转换、验证等（因为它使用 `Depends（CommonQueryParams）` 来实现此目的）。 所有可以用 Any 替代CommonQueryParams。
2. 但是如果声明类型（替代CommonQueryParams），编辑器就会知道什么将作为参数 `commons` 传递，然后它可以帮助你进行代码补全、类型检查。使用 any 后编译器将无法知道类型，所以无法补全

变种写法 2：
1. 依赖项声明为参数的类型，并使用不带任何参数的 `Depends（`），而不必在 `Depends（CommonQueryParams）` 中再次编写完整的类 CommonQueryParams
2. FastAPI 的文档中这种写法可以，且 FastAPI 知道会怎么做，但是部分 LLM 中确判断这种写法不对，且 fastapi 不知道也不建议这么写。还是听FastAPI 文档的。


在FastAPI 的 Class as Dependencies 教程 https://fastapi.tiangolo.com/tutorial/dependencies/classes-as-dependencies/#classes-as-dependencies_1 中
新建dependencies3.py 文件
```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

fake_items_db = [{"item_name": "Foo"}, {"item_name": "Bar"}, {"item_name": "Baz"}]

class CommonQueryParams:
    def __init__(self, q: str | None = None, skip: int = 0, limit: int = 100):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):
    response = {}
    if commons.q:
        response.update({"q": commons.q})
    items = fake_items_db[commons.skip : commons.skip + commons.limit]
    response.update({"items": items})
    return response
```

有一段代码和教程不一致的：
```python
# FastAPI Class as Dependencies的写法
@app.get("/items/")
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):
    response = {}
    if commons.q:
        response.update({"q": commons.q})
    items = fake_items_db[commons.skip : commons.skip + commons.limit]
    response.update({"items": items})
    return response

# 教程写法
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):
	return commons
```

返回值是response的这段代码：
1. 返回 response，其中包含了查询参数 q 和 从 fake_items_db中获取的项目列表 items
2. 返回的内容是一个字典，包含了用户的查询条件和相应的数据，格式如下：
```json
	{
        "q": "用户的查询条件",
        "items": [
            {"item_name": "Foo"},
            {"item_name": "Bar"}
        ]
    }
```
3. 信息丰富性，返回的响应包含了与请求相关的所有信息，包括用户的查询条件和实际返回的数据。这使得响应更加丰富和有用。客户端可以直接看到哪些项目是根据用户的查询条件返回的。
4. 灵活性和扩展性，灵活易扩展，通过构建 response 字典，开发者可以灵活地添加更多的信息到响应中。例如，可以轻松地添加其他元数据（如总数、当前页码等），而不需要修改返回的结构。这种方式使得 API 更加灵活，能够适应未来的需求变化。
5. 用户体验，返回的响应更具上下文，用户可以清楚地看到他们的请求和返回的数据之间的关系。这种设计有助于提高用户体验。

返回值是commons 的这段代码
1. 返回 commons 对象，是一个包含查询参数的字典。
2. 返回内容是一个字典，包含了用户查询条件，格式如下：
```json
{
	"q": "用户的查询条件",	
	"skip": 0,
	"limit": 100
}
```
3. 信息的丰富性，只返回了查询参数，没有提供实际的数据内容。对于客户端来说，这可能不够直观，因为它无法直接看到与查询条件相关的结果。
4. 灵活性和扩展性，直接返回 commons 的对象，比较简单，在需要扩展响应内容时可能会受到限制。如果需要添加更多信息，可能需要重新设计返回的结构。
5. 用户体验，由于只返回查询参数，用户可能需要额外的请求来获取实际的数据，增加了交互的复杂性。
综上，在设计 API 时，通常建议返回更丰富的响应，以便客户端能够更好地理解请求的结果和上下文。（建议返回 response 的方式）

编写测试代码
test_dependencies3.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.dependencies3 import app # 导入 FastAPI 应用

client = TestClient(app)

def test_read_items_with_query_params():
	response = client.get("/items/?q=test&skip=0&limit=2")
	print("Response:", response.json()) # 输出响应内容
	assert response.status_code == 200
	assert response.json() == {"q": "test","items": [{"item_name": "Foo"},{"item_name": "Bar"}]}

def test_read_items_without_query_params():
	response = client.get("/items/")
	print("Response:", response.json()) # 输出响应内容
	assert response.status_code == 200
	assert response.json() == {
		"q": None,
		"items": [
			{"item_name": "Foo"},
			{"item_name": "Bar"},
			{"item_name": "Baz"}
		]
	}

def test_read_items_with_skip_and_limit():
	response = client.get("/items/?skip=1&limit=1")
	assert response.status_code == 200
	assert response.json() == {
		"q": None, 
		"items": [
		{"item_name": "Bar"}
	]
}
```
执行
```bash
ruff check . --fix
pytest tests/test_dependencies3.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/03.png)
测试未通过，检查代码后发现。LLM 生成的 pytest case 当 P 是默认值 None 时, 下面代码 if 为 false。
```python
# FastAPI Class as Dependencies的写法
@app.get("/items/")
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):
    response = {}
    if commons.q:
        response.update({"q": commons.q})
    items = fake_items_db[commons.skip : commons.skip + commons.limit]
    response.update({"items": items})
    return response
```
预计这不符合 response 的设计想法，修改代码:
```python
@app.get("/items/")
async def read_items(commons: Annotated[CommonQueryParams, Depends(CommonQueryParams)]):
	response = {}
	#修改代码，当不传入 q 或 q 取 默认值，response 将不包含 q 的默认值。
	#if commons.q:
	# response.update({"q": commons.q})
	response.update({"q": commons.q})
	items = fake_items_db[commons.skip : commons.skip + commons.limit]
	response.update({"items": items})
	return response
```
执行
```bash
ruff check . --fix
pytest tests/test_dependencies3.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/04.png)
结果通过。

# 5.3 子依赖项

Sub-dependencies

创建第一个依赖项
```python
from typing import Annotated
from fastapi import Cookie, Depends, FastAPI

app = FastAPI()

def query_extractor(q: str | None = None):
    return q

def query_or_cookie_extractor(
    q: Annotated[str, Depends(query_extractor)],
    last_query: Annotated[str | None, Cookie()] = None,
):
    if not q:
        return last_query
    return q

@app.get("/items/")
async def read_query(
    query_or_default: Annotated[str, Depends(query_or_cookie_extractor)],
):
    return {"q_or_cookie": query_or_default}
```

然后创建另一个依赖函数（“dependable”），同时声明自己的依赖（所以它也是一个 “dedependent”）：
subdependencies1.py
```python
from typing import Annotated
from fastapi import Cookie, Depends, FastAPI

app = FastAPI()

def query_extractor(q: str | None = None):
    return q

def query_or_cookie_extractor(
    q: Annotated[str, Depends(query_extractor)],
    last_query: Annotated[str | None, Cookie()] = None,
):
    if not q:
        return last_query
    return q
    
@app.get("/items/")
async def read_query(
    query_or_default: Annotated[str, Depends(query_or_cookie_extractor)],
):
    return {"q_or_cookie": query_or_default}
```

```mermaid
flowchart TD
    query_extractor --> query_or_cookie_extractor --> /items/
```

**FastAPI** 会知道它必须先解决`query_extractor`，然后在调用它时将结果传递给 `query_or_cookie_extractor`。
编写测试代码
test_subdependencies1.py
```python
import pytest
from fastapi.testclient import TestClient
from FirstTryFastAPI.subdependencies1 import app # 导入 FastAPI 应用

client = TestClient(app)

# 在测试客户端中设置默认 cookies
client.cookies.set("last_query", "cookie_value")

def test_read_query_with_query_param():
	response = client.get("/items/?q=test")
	assert response.status_code == 200
	assert response.json() == {"q_or_cookie": "test"}

def test_read_query_with_cookie():
	response = client.get("/items/") # 使用默认的 cookie
	assert response.status_code == 200
	assert response.json() == {"q_or_cookie": "cookie_value"}

def test_read_query_with_both():
	response = client.get("/items/?q=test") # 使用默认的 cookie
	assert response.status_code == 200
	assert response.json() == {"q_or_cookie": "test"}

def test_read_query_with_no_query_or_cookie():
	# 创建一个新的客户端实例，不带 cookies
	client_no_cookies = TestClient(app)
	response = client_no_cookies.get("/items/")
	assert response.status_code == 200
	assert response.json() == {"q_or_cookie": None}
```
执行
```bash
ruff check . --fix
pytest tests/test_subdependencies1.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/05.png)

多个依赖项有一个公共的子依赖项，**FastAPI** 将知道每个请求只调用该子依赖项一次。
它会将返回的值保存在 “cache” 中，并将其传递给该特定请求中需要它的所有 “依赖项”，而不是为同一请求多次调用依赖项。
在高级场景中，您知道需要在同一请求的每个步骤（可能多次）调用依赖项，而不是使用“缓存”值，您可以在使用 `Depends` 时设置参数 `use_cache=False`：
```python
async def needy_dependency(fresh_value: Annotated[str, Depends(get_value, use_cache=False)]):
    return {"fresh_value": fresh_value}
```

# 5.4 路径操作装饰器中的依赖项
在某些情况下，你实际上并不需要 _path 操作函数_中依赖项的返回值或者依赖项不返回值，但仍然需要执行/解决它。对于这些情况，你可以向_路径操作装饰器_添加`依赖项``列表`，而不是使用 `Depends` 声明_路径操作函数_参数。

向 path 操作装饰器添加依赖项
pathdependencies1.py
```python
from typing import Annotated
from fastapi import Depends, FastAPI, Header, HTTPException

app = FastAPI()

async def verify_token(x_token: Annotated[str, Header()]):
    if x_token != "fake-super-secret-token":
        raise HTTPException(status_code=400, detail="X-Token header invalid")

async def verify_key(x_key: Annotated[str, Header()]):
    if x_key != "fake-super-secret-key":
        raise HTTPException(status_code=400, detail="X-Key header invalid")
    return x_key

@app.get("/items/", dependencies=[Depends(verify_token), Depends(verify_key)])
async def read_items():
    return [{"item": "Foo"}, {"item": "Bar"}]
```

这些依赖项的执行/解决方式与普通依赖项相同。但是它们的值（如果它们返回任何值）不会传递给你的 _path 操作函数_。

可以声明请求需求（如 headers）或其他子依赖项：
```python
async def verify_token(x_token: Annotated[str, Header()]):

async def verify_key(x_key: Annotated[str, Header()]):
```

这些依赖项可以`引发`异常，与普通依赖项相同：
```python
        raise HTTPException(status_code=400, detail="X-Token header invalid")

        raise HTTPException(status_code=400, detail="X-Key header invalid")
```

这些依赖项可以`引发`异常，与普通依赖项相同：
```python
	return x_key
```

创建测试文件 test_pathdependencies1.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.pathdependencies1 import app # 导入 FastAPI 应用

client = TestClient(app)

def test_read_items_with_valid_headers():
	response = client.get("/items/", headers={"X-Token": "fake-super-secret-token", "X-Key": "fake-super-secret-key"})
	assert response.status_code == 200
	assert response.json() == [{"item": "Foo"}, {"item": "Bar"}]

def test_read_items_with_invalid_token():
	response = client.get("/items/", headers={"X-Token": "invalid-token", "X-Key": "fake-super-secret-key"})
	assert response.status_code == 400
	assert response.json() == {"detail": "X-Token header invalid"}

def test_read_items_with_invalid_key():
	response = client.get("/items/", headers={"X-Token": "fake-super-secret-token", "X-Key": "invalid-key"})
	assert response.status_code == 400
	assert response.json() == {"detail": "X-Key header invalid"}

def test_read_items_with_missing_headers():
	response = client.get("/items/")
	assert response.status_code == 422 # 由于缺少必要的头部，应该返回422错误
	assert "detail" in response.json() # 确保返回的 JSON 中包含 detail 字段
```
执行
```bash
ruff check . --fix
pytest tests/test_pathdependencies1.py
```
结果截图

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/06.png)

# 5.5 全局依赖
Global Dependencies
对于某些类型的应用程序，您可能希望向整个应用程序添加依赖项。与路径操作装饰器添加依赖项的方式类似，可以将它们添加到 FastAPI 应用程序中。

globaldependecies1.py
```python
from fastapi import Depends, FastAPI, Header, HTTPException
from typing_extensions import Annotated


async def verify_token(x_token: Annotated[str, Header()]):
    if x_token != "fake-super-secret-token":
        raise HTTPException(status_code=400, detail="X-Token header invalid")


async def verify_key(x_key: Annotated[str, Header()]):
    if x_key != "fake-super-secret-key":
        raise HTTPException(status_code=400, detail="X-Key header invalid")
    return x_key


app = FastAPI(dependencies=[Depends(verify_token), Depends(verify_key)])


@app.get("/items/")
async def read_items():
    return [{"item": "Portal Gun"}, {"item": "Plumbus"}]


@app.get("/users/")
async def read_users():
    return [{"username": "Rick"}, {"username": "Morty"}]
```

创建测试文件 test_globaldependecies1.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.globaldependecies1 import app # 导入 FastAPI 应用

client = TestClient(app)

def test_read_items_with_valid_headers():
	response = client.get("/items/", headers={"X-Token": "fake-super-secret-token", "X-Key": "fake-super-secret-key"})
	assert response.status_code == 200
	assert response.json() == [{"item": "Portal Gun"}, {"item": "Plumbus"}]

def test_read_items_with_invalid_token():
	response = client.get("/items/", headers={"X-Token": "invalid-token", "X-Key": "fake-super-secret-key"})
	assert response.status_code == 400
	assert response.json() == {"detail": "X-Token header invalid"}

def test_read_items_with_invalid_key():
	response = client.get("/items/", headers={"X-Token": "fake-super-secret-token", "X-Key": "invalid-key"})
	assert response.status_code == 400
	assert response.json() == {"detail": "X-Key header invalid"}

def test_read_items_with_missing_headers():
	response = client.get("/items/")
	assert response.status_code == 422 # 由于缺少必要的头部，应该返回400错误
	assert "detail" in response.json() # 确保返回的 JSON 中包含 detail 字段

def test_read_users_with_valid_headers():
	response = client.get("/users/", headers={"X-Token": "fake-super-secret-token", "X-Key": "fake-super-secret-key"})
	assert response.status_code == 200
	assert response.json() == [{"username": "Rick"}, {"username": "Morty"}]

def test_read_users_with_invalid_token():
	response = client.get("/users/", headers={"X-Token": "invalid-token", "X-Key": "fake-super-secret-key"})
	assert response.status_code == 400
	assert response.json() == {"detail": "X-Token header invalid"}

def test_read_users_with_invalid_key():
	response = client.get("/users/", headers={"X-Token": "fake-super-secret-token", "X-Key": "invalid-key"})
	assert response.status_code == 400
	assert response.json() == {"detail": "X-Key header invalid"}

def test_read_users_with_missing_headers():
	response = client.get("/users/")
	assert response.status_code == 422 # 由于缺少必要的头部，应该返回400错误
	assert "detail" in response.json() # 确保返回的 JSON 中包含 detail 字段
```

执行
```bash
ruff check . --fix
pytest tests/test_globaldependecies1.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch5/07.png)

