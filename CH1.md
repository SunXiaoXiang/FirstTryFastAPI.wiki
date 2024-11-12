# 1.1 路径参数
## 1.0 检查版本

输出版本信息的源代码simple.py

```python
import sys
print(sys.version)
```

添加这部分的测试代码test_simple.py
```python
import sys

def test_sys_version(capsys):

	# 调用 print(sys.version)
	print(sys.version)
	
	# 捕获标准输出
	captured = capsys.readouterr()
	
	# 断言输出是否符合预期
	assert captured.out.strip() == sys.version.strip()
```

代码检查并跑完测试
```bash
 uvx ruff check
 pytest
```
或直接执行tox
```bash
tox
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/01.png)

## http操作、幂等、非幂等

在 HTTP 请求中，“幂等”和“非幂等”是描述请求行为的两个重要概念。它们主要用于描述客户端对服务器资源的操作是否会产生副作用，以及这些操作是否可以安全地重复执行。

### 幂等（Idempotent）

一个 HTTP 方法是幂等的，意味着无论你调用这个方法多少次，结果都是相同的。换句话说，幂等方法不会改变服务器的状态，或者即使改变了服务器的状态，多次调用也不会产生额外的副作用。

#### 常见的幂等 HTTP 方法

- **GET**：获取资源，不会改变服务器状态。
- **HEAD**：与 GET 类似，但只返回响应头，不返回响应体。
- **PUT**：更新资源，如果资源不存在则创建。多次调用 PUT 方法更新同一个资源，结果是相同的。
- **DELETE**：删除资源。多次调用 DELETE 方法删除同一个资源，结果是相同的（资源不存在）。
- **OPTIONS**：获取资源支持的 HTTP 方法。

### 非幂等（Non-Idempotent）

一个 HTTP 方法是非幂等的，意味着多次调用这个方法可能会产生不同的结果。换句话说，非幂等方法可能会改变服务器的状态，并且多次调用可能会产生额外的副作用。

#### 常见的非幂等 HTTP 方法

- **POST**：创建资源。每次调用 POST 方法都会创建一个新的资源，多次调用会产生多个资源。
- **PATCH**：部分更新资源。多次调用 PATCH 方法可能会产生不同的结果，因为每次调用可能会更新不同的部分。

### 意义

1. **安全性**：幂等方法可以安全地重复调用，不会产生副作用。非幂等方法需要谨慎使用，因为多次调用可能会产生意外的结果。
2. **重试机制**：在网络通信中，请求可能会因为网络问题而失败。幂等方法可以安全地重试，因为多次调用不会改变结果。非幂等方法需要额外的机制来确保重试不会产生副作用。
3. **缓存**：幂等方法的结果可以被缓存，因为多次调用结果相同。非幂等方法的结果通常不能被缓存，因为多次调用可能会产生不同的结果。

### 示例

#### 幂等方法示例

```http
GET /resource/123 HTTP/1.1
Host: example.com
```

无论你调用多少次这个 GET 请求，服务器都会返回相同的资源，不会改变服务器状态。

```http
PUT /resource/123 HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "example"
}
```

无论你调用多少次这个 PUT 请求，服务器都会更新资源 `123`，多次调用不会产生额外的副作用。

#### 非幂等方法示例

```http
POST /resource HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "example"
}
```

每次调用这个 POST 请求，服务器都会创建一个新的资源。多次调用会产生多个资源。

```http
PATCH /resource/123 HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "example"
}
```

每次调用这个 PATCH 请求，服务器都会部分更新资源 `123`。多次调用可能会产生不同的结果，因为每次调用可能会更新不同的部分。

### 总结

- **幂等**：多次调用结果相同，不会产生副作用。
- **非幂等**：多次调用可能会产生不同的结果，可能会产生副作用。


## 1.1 Hello World

fastapi的helloworld代码，在simple.py中添加代码
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def HelloWorld():
	return {"message": "Hello World"}
```


使用Testclient 完成pytest的代码测试工作，需要安装httpx。
```bash
uv pip install httpx
```

在test_simple.py中添加单元测试代码
```python
from fastapi.testclient import TestClient
from simple import app

client = TestClient(app)

def test_HelloWorld():
	response = client.get("/")
	assert response.status_code == 200
	assert response.json() == {"message": "Hello World"}
```

代码检查并跑完测试
```bash
 uvx ruff check
 pytest
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/02.png)

运行并检查结果
```bash
uvicorn simple:app --reload
#命令简化了启动命令，你不需要手动指定 `uvicorn` 和 `--reload` 选项
fastapi dev simple.py
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/03.png)

在端口配置中设置该转发规则

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/03.png)

在浏览器中可以查看到fastapi的hello world。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/04.png)

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/05.png)

点击该接口，点击parameters 中 try it out，点击Execute，在server response中可以查看到代码中的 hello world。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/06.png)
## 1.2 路径参数
重构simple.py代码，将HelloWorld，改为read_root.
```python
@app.get("/")
async def read_root():
return {"message": "Hello World"}
```
添加路径参数的代码
```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
return {"item_id": item_id}
```

重构测试代码test_simple.py，将test_HelloWorld，改为test_read_root
```python
def test_read_root():
response = client.get("/")
assert response.status_code == 200
assert response.json() == {"message": "Hello World"}
```

添加路径参数的测试代码
```python
def test_read_item():
item_id = 21
response = client.get(f"/items/{item_id}")
assert response.status_code == 200
assert response.json() == {"item_id": item_id}
```

代码检查并跑完测试
```bash
 uvx ruff check
 pytest
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/07.png)

运行并检查结果
```bash
uvicorn simple:app --reload
```
在item_id中填入2，并Execute，返回正确结果。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/08.png)

在item_id中填入10.1（非int），并Execute，返回报错。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/09.png)
在item_id中填入path0（非int），并Execute，返回报错。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/010.png)


## 1.3 预设值
重构simple.py代码，添加预设值代码
```python
class ModelName(str, Enum):
    alexnet = "alexnet"
    resnet = "resnet"
    lenet = "lenet"

@app.get("/models/{model_name}")
async def get_model(model_name: ModelName):
    if model_name is ModelName.alexnet:
        return {"model_name": model_name, "message": "Deep Learning FTW!"}

    if model_name.value == "lenet":
        return {"model_name": model_name, "message": "LeCNN all the images"}

    return {"model_name": model_name, "message": "Have some residuals"}
```


运行并检查结果
```bash
uvicorn simple:app --reload
```

代码正确执行，编写测试代码。

```python
  
def test_get_model_alexnet():
	model_name = ModelName.alexnet
	response = client.get(f"/models/{model_name}")
	assert response.status_code == 200	
	assert response.json() == {"model_name": model_name, "message": "Deep Learning FTW!"}
	
def test_get_model_lenet():
	model_name = ModelName.lenet
	response = client.get(f"/models/{model_name}")
	assert response.status_code == 200	
	assert response.json() == {"model_name": model_name, "message": "LeCNN all the images"}

def test_get_model_resnet():
	model_name = ModelName.resnet
	response = client.get(f"/models/{model_name}")
	assert response.status_code == 200
	assert response.json() == {"model_name": model_name, "message": "Have some residuals"}
```


代码检查并跑完测试
```bash
 uvx ruff check
 pytest
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/11.png)

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/12.png)


## 1.4 获得枚举值
重构simple.py代码，添加预设值代码
```python
 @app.get("/files/{file_path:path}")
async def read_file(file_path: str):
    return {"file_path": file_path}
```
运行并检查结果
```bash
uvicorn simple:app --reload
```

代码正确执行，编写测试代码。

```python
def test_read_file():
	file_path = "some/file/path.txt"
	response = client.get(f"/files/{file_path}")
	assert response.status_code == 200
	assert response.json() == {"file_path": file_path}
```

代码检查并跑完测试
```bash
tox
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/13.png)

# 1.2 查询参数

## 1.2.1 默认查询参数

声明不属于路径参数的其他函数参数时，它们将被自动解释为"查询字符串"参数
查询字符串是键值对的集合，这些键值对位于 URL 的 ？ 之后，并以 & 符号分隔。
例如，在以下 url 中：
[http://127.0.0.1:8000/items/?skip=0&limit=10](http://127.0.0.1:8000/items/?skip=0&limit=10)
查询参数为：
skip：对应的值为 0 limit：对应的值为 10 由于它们是 URL 的一部分，因此它们的"原始值"是字符串。

重构simple.py代码，添加预设值代码

```python
fake_items_db = [{"item_name": "Foo"}, {"item_name": "Bar"}, {"item_name": "Baz"}]

@app.get("/items/")
async def read_item_db(skip: int = 0, limit: int = 10):
    return fake_items_db[skip : skip + limit]
```

运行并检查结果
```bash
uvicorn simple:app --reload
```

 访问路径“items/?skip=0&limit=2”，json返回为

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/14.png)
添加测试代码
```python
def test_read_item_default():
	response = client.get("/items/")
	assert response.status_code == 200
	assert response.json() == [{"item_name": "Foo"}, {"item_name": "Bar"}, {"item_name": "Baz"}]

def test_read_item_skip_1():
	response = client.get("/items/?skip=1")
	assert response.status_code == 200
	assert response.json() == [{"item_name": "Bar"}, {"item_name": "Baz"}]

def test_read_item_limit_1():
	response = client.get("/items/?limit=1")
	assert response.status_code == 200
	assert response.json() == [{"item_name": "Foo"}]

def test_read_item_skip_1_limit_1():
	response = client.get("/items/?skip=1&limit=1")
	assert response.status_code == 200
	assert response.json() == [{"item_name": "Bar"}]
```

代码检查并跑完测试
```bash
tox
```


![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/15.png)

## 1.2.2 必需查询参数

当你为非路径参数声明了默认值时（目前而言，我们所知道的仅有查询参数），则该参数不是必需的。
如果你不想添加一个特定的值，而只是想使该参数成为可选的，则将默认值设置为 None。
但当你想让一个查询参数成为必需的，不声明任何默认值就可以：

```python
@app.get("/items/{item_id}")
async def read_user_item(item_id: str, needy: str):
    item = {"item_id": item_id, "needy": needy}
    return item
```

运行并检查结果
```bash
uvicorn simple:app --reload
```

 访问路径“items/4?needy=yes”，json返回为

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/16.png)

 访问路径“items/4?needy=no”，json返回为

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/17.png)

 访问路径“items/4”，json返回为会报错 {"detail":[{"type":"missing","loc":["query","needy"],"msg":"Field required","input":null,"url":"[https://errors.pydantic.dev/2.5/v/missing"}]}"}](https://errors.pydantic.dev/2.5/v/missing%22%7D%5D%7D%22%7D)

代码检查并跑完测试
```bash
tox
```


![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch1/18.png)

## 1.2.3 可选查询参数

```python
@app.get("/items/{item_id}")
async def read_item(item_id: str, q: Union[str, None] = None):
    if q:
        return {"item_id": item_id, "q": q}
    return {"item_id": item_id}
```

浏览器输入 [http://127.0.0.1:8009/items/4](http://127.0.0.1:8009/items/4)
会看到 {"item_id":"4"}
输入 [http://127.0.0.1:8009/items/4?q=hello](http://127.0.0.1:8009/items/4?q=hello)
会看到 {"item_id":"4","q":"hello"}
当然，你也可以定义一些参数为必需的，一些具有默认值，而某些则完全是可选的：

## 1.2.4 多个路径和查询参数

```python
from typing import Union

@app.get("/users/{user_id}/items/{item_id}")
async def read_user_item(
    user_id: int, item_id: str, q: Union[str, None] = None, short: bool = False
):
    item = {"item_id": item_id, "owner_id": user_id}
    if q:
        item.update({"q": q})
    if not short:
        item.update(
            {"description": "This is an amazing item that has a long description"}
        )
    return item
```

浏览器输入 [http://127.0.0.1:8009/users/3/items/4?q=foo&short=yes](http://127.0.0.1:8009/users/3/items/4?q=foo&short=yes)
会看到 {"item_id":"4","owner_id":3,"q":"foo"}
浏览器输入 [http://127.0.0.1:8009/users/3/items/4?q=foo](http://127.0.0.1:8009/users/3/items/4?q=foo)
会看到 {"item_id":"4","owner_id":3,"q":"foo","description":"This is an amazing item that has a long description"}

# 1.3 路径参数校验

可以使用 Path 为路径参数声明类型的校验和元数据。
```python

from typing import Annotated
from fastapi import FastAPI, Path

@app.get("/items/{item_id}")
async def read_items(
    item_id: Annotated[int, Path(title="The ID of the item to get")]
):
    results = {"item_id": item_id}
    return results
```

数据校验 
gt：大于（greater tha n） ge：大于等于（greater than or equ al） lt：小于（less than） le：小于等于（less than or equal）
gt=5 后，item_id 将必须是一个大于（greater than）5 的整数
ge=5 后，item_id 将必须是一个大于（greater than）或等于（equal）5 的整数
lt=5 后，item_id 将必须是一个大于（less than）5 的整数
le=5 后，item_id 将必须是一个大于（less than）或等于（equal）5 的整数
数值校验同样适用于 float 值。

```python

from typing import Annotated
from fastapi import FastAPI, Path

@app.get("/items/{item_id}")
async def read_items(
    item_id: Annotated[float, Path(title="The ID of the item to get", ge=5.5)]
):
    results = {"item_id": item_id}
    return results
```

浏览器中输入 [http://127.0.0.1:8009/items/6](http://127.0.0.1:8009/items/6)
会看到 {"item_id":6}
如果输入 [http://127.0.0.1:8009/items/4](http://127.0.0.1:8009/items/4) 会看到 {"detail":[{"type":"greater_than_equal","loc":["path","item_id"],"msg":"Input should be greater than or equal to 5","input":"4","ctx":{"ge":5},"url":"[https://errors.pydantic.dev/2.5/v/greater_than_equal"}]}](https://errors.pydantic.dev/2.5/v/greater_than_equal%22%7D%5D%7D)

# 1.4 查询参数校验
```python
@app.get("/items/")
async def read_items(q: str | None = None):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```
如果在浏览器中输入 [http://127.0.0.1:8009/items/?q=test](http://127.0.0.1:8009/items/?q=test)
会看到 {"items":[{"item_id":"Foo"},{"item_id":"Bar"}],"q":"test"}
查询参数 q 的类型为 str，默认值为 None，因此它是可选的。
如果在浏览器中输入 [http://127.0.0.1:8009/items/](http://127.0.0.1:8009/items/)
会看到 {"items":[{"item_id":"Foo"},{"item_id":"Bar"}]}

额外的校验
1. 长度上限
我们打算添加约束条件：即使 q 是可选的，但只要提供了该参数，则该参数值不能超过5个字符的长度。
为此，首先从 fastapi 导入 Query：
现在，将 Query 用作查询参数的默认值，并将它的 max_length 参数设置为 5：

```python
@app.get("/items/")
async def read_items(q: str | None = Query(default=None, max_length=5)):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```
2. 长度下限
```python
@app.get("/items/")
async def read_items(q: str | None = Query(default=None, min_length=2)):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```
3. 正则表达式
```python
@app.get("/items/")
async def read_items(q: str | None = Query(default=None, min_length=3, max_length=5, pattern="^test.?$")):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```
这个指定的正则表达式通过以下规则检查接收到的参数值：
^：以该符号之后的字符开头，符号之前没有字符testery: 值精确地teste .?：零个或一个任意字符ry。 $: 到ery 之后没有更
根据上述规则，test、tests、testa、testb、testc、testd都是允许的字符。 testab、testabc、text则不是被允许的。多字符。
4. 声明为必需参数
```python
@app.get("/items/")
async def read_items(q: str = Query(min_length=3, max_length=5, pattern="^test.?$")):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```
如果在浏览器中输入 [http://127.0.0.1:8009/items/](http://127.0.0.1:8009/items/)
会看到 {"detail":[{"type":"missing","loc":["query","q"],"msg":"Field required","input":null,"url":"[https://errors.pydantic.dev/2.5/v/missing"}]}](https://errors.pydantic.dev/2.5/v/missing%22%7D%5D%7D)
5. 显式的声明一个值是必需
```python
@app.get("/items/")
async def read_items(q: str = Query(default=..., min_length=3)):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```
6. 声明更多元数据
可以添加 title：
Query(default=None, title="Query string", min_length=3)
以及 description：
Query(default=None, title="Query string", description="Query string for the items to search in the database", min_length=3)

