
# 2.1 请求体参数
## 2.1.1 请求体参数 查询参数

参数有三种类型：路径参数、查询参数和请求体参数。
如果一个单个参数不是路径中的参数，那么这个参数就会被默认是查询参数。
查询参数既可以用get请求，也可以用put请求。
新建一个requestBody.py文件。
```python
from fastapi import FastAPI
app = FastAPI()
@app.put("/items/")
async def read_item(item_id: int):
	return {"item_id": item_id}
```

在命令行中启动
```bash
 fastapi dev requestBody.py
```

输入网址，无法访问“detail，Not Found”
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/01.png)
添加/docs地址后，可以在Item_id填入2，并Execute。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/02.png)

备注：教程内容，实际中使用单元测试完成
```python
import requests
url = 'http://127.0.0.1:8009/items/?item_id=5' 
res = requests.put(url) 
res.text

# 在另一个ipynb文件中运行代码，会得到 '{"item_id":5}'
```

添加单元测试代码 test_requestBody.py
附件的单元测试代码使用通义，prompt 重点 pytest，代码覆盖正常异常场景。
```python
from fastapi.testclient import TestClient
from requestBody import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)


# 测试PUT请求，传入有效的item_id

def test_read_item_valid_id():
	response = client.put("/items/", params={"item_id": 1})
	assert response.status_code == 200
	assert response.json() == {"item_id": 1}

# 测试PUT请求，传入无效的item_id（例如非整数）
def test_read_item_invalid_id():
	response = client.put("/items/", params={"item_id": "not_an_int"})
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

  

# 测试PUT请求，不传入item_id
def test_read_item_missing_id():
	response = client.put("/items/")
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

  

# 测试PUT请求，传入负数的item_id

def test_read_item_negative_id():
	response = client.put("/items/", params={"item_id": -1})
	assert response.status_code == 200 # 负数id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": -1}
```
执行tox
```bash
tox
```
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/03.png)
source control 将代码推送到github。

##  2.1.2 请求体参数 多个查询参数
新建一个requestBody2.py文件。
```python
from fastapi import FastAPI
app = FastAPI()
@app.put("/items/")
async def read_item(item_id: int, name: str):
    return {"item_id": item_id, "name": name}
```

在命令行中启动
```bash
 fastapi dev requestBody2.py
```

输入网址，无法访问“detail，Not Found”
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/04.png)
添加/docs地址后，可以在Item_id填入2,name填入tony，并Execute。

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/05.png)

备注：教程内容，实际中使用单元测试完成
```python
import requests
url = 'http://127.0.0.1:8009/items/?item_id=5&name=张三' 
res = requests.put(url) 
res.text

# 在另一个ipynb文件中运行代码，会得到 '{"item_id":5}'
```

添加单元测试代码 test_requestBody2.py
附件的单元测试代码使用通义，prompt 重点 pytest，代码覆盖正常异常场景。
```python
from fastapi.testclient import TestClient
from requestBody2 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端

client = TestClient(app)


# 测试PUT请求，传入有效的item_id和name
def test_read_item_valid_input():
	response = client.put("/items/", params={"item_id": 1, "name": "Foo"})
	assert response.status_code == 200
	assert response.json() == {"item_id": 1, "name": "Foo"}


# 测试PUT请求，传入无效的item_id（例如非整数）
def test_read_item_invalid_item_id():
	response = client.put("/items/", params={"item_id": "not_an_int", "name": "Foo"})
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

  
# 测试PUT请求，传入无效的name（例如空字符串）
def test_read_item_invalid_name():
	response = client.put("/items/", params={"item_id": 1, "name": ""})
	#assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity
	assert response.status_code == 200 # 实际执行时，空字符串并不会报错，依然正确执行

  
# 测试PUT请求，不传入item_id
def test_read_item_missing_item_id():
	response = client.put("/items/", params={"name": "Foo"})
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

  

# 测试PUT请求，不传入name
def test_read_item_missing_name():
	response = client.put("/items/", params={"item_id": 1})
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

  

# 测试PUT请求，传入负数的item_id
def test_read_item_negative_item_id():
	response = client.put("/items/", params={"item_id": -1, "name": "Foo"})
	assert response.status_code == 200 # 负数id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": -1, "name": "Foo"}

  

# 测试PUT请求，传入非常大的item_id
def test_read_item_large_item_id():
	response = client.put("/items/", params={"item_id": 9999999999999999999, "name": "Foo"})
	assert response.status_code == 200 # 非常大的id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": 9999999999999999999, "name": "Foo"}
```
执行tox
```bash
tox
```
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/06.png)
source control 将代码推送到github。

###  2.1.3 单个请求体参数
新建一个requestBody3.py文件。

```python
from fastapi import Body, FastAPI
from typing import Annotated
app = FastAPI()
@app.put("/items/")
async def read_item(item_id: Annotated[int, Body()]):
    return {"item_id": item_id}
```

在命令行中启动
```bash
 fastapi dev requestBody3.py
```
添加/docs，可以在Request body填入5 并Execute。
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/07.png)

备注：教程内容，实际中使用单元测试完成
```python
import requests
url = 'http://127.0.0.1:8009/items/' 
res = requests.put(url, json=5) 
res.text

# 在另一个ipynb文件中运行代码，会得到 '{"item_id":5}'
```


添加单元测试代码 test_requestBody3.py
附件的单元测试代码使用通义，prompt 重点 pytest，代码覆盖正常异常场景。
```python
from fastapi.testclient import TestClient
from requestBody3 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)

# 测试PUT请求，传入有效的item_id
def test_read_item_valid_id():
	response = client.put("/items/", json={"item_id": 1})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 422
	#assert response.json() == {"detail":[{"loc":["string",0],"msg":"string","type":"int_type"}]}

# 测试PUT请求，传入无效的item_id（例如非整数）
def test_read_item_invalid_id():
	response = client.put("/items/", json={"item_id": "not_an_int"})
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

# 测试PUT请求，不传入item_id
def test_read_item_missing_id():
	response = client.put("/items/", json={})
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

# 测试PUT请求，传入负数的item_id
def test_read_item_negative_id():
	response = client.put("/items/", json={"item_id": -1})
	assert response.status_code == 422 # 负数id仍然会被接受，但实际应用中可能需要进一步处理
	#assert response.json() == {"item_id": -1}

# 测试PUT请求，传入非常大的item_id
def test_read_item_large_id():
	response = client.put("/items/", json={"item_id": 9999999999999999999})
	assert response.status_code == 422 # 非常大的id仍然会被接受，但实际应用中可能需要进一步处理
	#assert response.json() == {"item_id": 9999999999999999999}
```
执行tox
```bash
tox
```

上述代码报错，查看代码，发现代码将json的传入值写错了，手动修改

```python
from fastapi.testclient import TestClient
from requestBody3 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)

# 测试PUT请求，传入有效的item_id

def test_read_item_valid_id():
	response = client.put("/items/", json=1)
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200
	assert response.json() == {"item_id": 1}
	#assert response.json() == {"detail":[{"loc":["string",0],"msg":"string","type":"int_type"}]}

# 测试PUT请求，传入无效的item_id（例如非整数）
def test_read_item_invalid_id():
	response = client.put("/items/", json="not_an_int")
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity
	assert response.json() == {'detail': [{'type': 'int_parsing', 'loc': ['body'], 'msg': 'Input should be a valid integer, unable to parse string as an integer', 'input': 'not_an_int'}]}

# 测试PUT请求，不传入item_id
def test_read_item_missing_id():
	response = client.put("/items/", json={})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity
	assert response.json() == {'detail': [{'type': 'int_type', 'loc': ['body'], 'msg': 'Input should be a valid integer', 'input': {}}]}

# 测试PUT请求，传入负数的item_id
def test_read_item_negative_id():
	response = client.put("/items/", json=-1)
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200 # 负数id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": -1}

# 测试PUT请求，传入非常大的item_id
def test_read_item_large_id():
	response = client.put("/items/", json=9999999999999999999)
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200 # 非常大的id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": 9999999999999999999}
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/08.png)
AI 生成的测试代码不一定全对。
source control 将代码推送到github。

## 2.1.4 多请求体参数

新建一个requestBody4.py文件。

```python
from fastapi import Body, FastAPI
from typing import Annotated
app = FastAPI()
@app.put("/items/")
async def read_item(item_id: Annotated[int, Body()], name: Annotated[str, Body()]):
    return {"item_id": item_id, "name": name}
```

在命令行中启动
```bash
 fastapi dev requestBody3.py
```
添加/docs，可以在Request body填入{"item_id": 5,"name": "张三"} 并Execute。

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/09.png)

备注：教程内容，实际中使用单元测试完成
```python
import requests
url = 'http://127.0.0.1:8009/items/' 
data = {"item_id": 5, "name": "张三"}
res = requests.put(url, json=data) 
res.text

# 在另一个ipynb文件中运行代码，会得到 '{"item_id":5}'
```

添加单元测试代码 test_requestBody4.py
附件的单元测试代码使用通义，prompt 重点 pytest，代码覆盖正常异常场景。

```python
from fastapi.testclient import TestClient
from requestBody4 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)

# 测试PUT请求，传入有效的item_id和name
def test_read_item_valid_input():
	response = client.put("/items/", json={"item_id": 1, "name": "Foo"})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200
	assert response.json() == {"item_id": 1, "name": "Foo"}

# 测试PUT请求，传入无效的item_id（例如非整数）
def test_read_item_invalid_item_id():
	response = client.put("/items/", json={"item_id": "not_an_int", "name": "Foo"})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

# 测试PUT请求，传入无效的name（例如空字符串）

def test_read_item_invalid_name():
	response = client.put("/items/", json={"item_id": 1, "name": ""})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200 # 验证错误应返回422 Unprocessable Entity

# 测试PUT请求，不传入item_id

def test_read_item_missing_item_id():
	response = client.put("/items/", json={"name": "Foo"})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

# 测试PUT请求，不传入name

def test_read_item_missing_name():
	response = client.put("/items/", json={"item_id": 1})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 422 # 验证错误应返回422 Unprocessable Entity

# 测试PUT请求，传入负数的item_id

def test_read_item_negative_item_id():
	response = client.put("/items/", json={"item_id": -1, "name": "Foo"})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200 # 负数id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": -1, "name": "Foo"}

# 测试PUT请求，传入非常大的item_id

def test_read_item_large_item_id():
	response = client.put("/items/", json={"item_id": 9999999999999999999, "name": "Foo"})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200 # 非常大的id仍然会被接受，但实际应用中可能需要进一步处理
	assert response.json() == {"item_id": 9999999999999999999, "name": "Foo"}
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/10.png)
source control 将代码推送到github。
## 2.1.5 单个Pydantic模型请求体参数

新建一个 requestBody5.py文件。
```python
from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
@app.put("/items/")
async def read_item(item: Item):
    return {"name":item.name, "price":item.price}
```



![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/11.png)

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/12.png)


测试代码
1. MarksCode AI
```python
import pytest
from fastapi.testclient import TestClient
from.requestBody import app

client = TestClient(app)

def test_create_item():
	response = client.post("/items/", json={"name": "test", "description": "test description"})
	assert response.status_code == 200
	assert response.json() == {"name": "test", "description": "test description"}
```


2. seepdeek
```python
from fastapi.testclient import TestClient
from requestBody import app, Item

client = TestClient(app)

def test_create_item():
    item_data = {
        "name": "Foo",
        "description": "An optional description",
        "price": 45.2,
        "tax": 3.5
    }
    response = client.post("/items/", json=item_data)
    assert response.status_code == 200
    assert response.json() == item_data

def test_create_item_without_description():
    item_data = {
        "name": "Bar",
        "price": 23.0
    }
    response = client.post("/items/", json=item_data)
    assert response.status_code == 200
    assert response.json() == {
        "name": "Bar",
        "price": 23.0,
        "description": None,
        "tax": None
    }

def test_create_item_without_tax():
    item_data = {
        "name": "Baz",
        "description": "Another optional description",
        "price": 12.5
    }
    response = client.post("/items/", json=item_data)
    assert response.status_code == 200
    assert response.json() == {
        "name": "Baz",
        "description": "Another optional description",
        "price": 12.5,
        "tax": None
    }

def test_create_item_missing_required_field():
    item_data = {
        "description": "Missing name and price",
        "tax": 1.0
    }
    response = client.post("/items/", json=item_data)
    assert response.status_code == 422  # 422 Unprocessable Entity
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/13.png)

3. tongyi
```python
import pytest
from fastapi.testclient import TestClient
from requestBody5 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)

# 测试PUT请求，传入有效的Item对象
def test_read_item_valid_input():
	response = client.put("/items/", json={
		"name": "Foo",
		"description": "A very nice Item",
		"price": 35.4,
		"tax": 3.2
	})
print(f"Response JSON: {response.json()}")
assert response.status_code == 200
assert response.json() == {"name": "Foo", "price": 35.4}

# 使用parametrize来测试多种异常场景
@pytest.mark.parametrize("payload, expected_status", [
({"name": "Foo", "description": "A very nice Item", "price": "not_a_float", "tax": 3.2}, 422), # 无效的price
({"name": "", "description": "A very nice Item", "price": 35.4, "tax": 3.2}, 200), # 无效的name
({"description": "A very nice Item", "price": 35.4, "tax": 3.2}, 422), # 缺少name
({"name": "Foo", "description": "A very nice Item", "tax": 3.2}, 422), # 缺少price
({"name": "Foo", "description": "A very nice Item", "price": -35.4, "tax": 3.2}, 200), # 负数的price
({"name": "Foo", "description": "A very nice Item", "price": 9999999999999999999.0, "tax": 3.2}, 200), # 非常大的price
])

def test_read_item_invalid_input(payload, expected_status):
	response = client.put("/items/", json=payload)
	print(f"Response JSON: {response.json()}")
	assert response.status_code == expected_status
```

```bash
tox
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch2/14.png)
source control 将代码推送到github。

## 2.1.6 混合使用Path、Query和请求体参数

```python
from fastapi import Body, FastAPI
from typing import Annotated
app = FastAPI()
@app.put("/items/{name}")
async def read_item(name: str, age: int, item_id: Annotated[int, Body()]):
    return {"name": name, "age": age, "item_id": item_id}
```

## 2.1.7 多个Pydantic 模型请求体参数

```python
from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

class User(BaseModel):
    username: str
    full_name: str | None = None
@app.put("/items/")
async def read_item(item: Item, user: User):
    return {"name":item.name, "price":item.price, "user": user}
```

## 2.1.8 嵌入单个请求体参数

```python
from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
@app.put("/items/")
async def read_item(item: Item = Body(embed=True)):
    return {"name":item.name, "price":item.price}
```

# 2 额外参数信息
## 2.2 模型属性使用 Field
添加代码requestBody6.py
```python
from typing import Annotated
from fastapi import Body, FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class Item(BaseModel):
    name: str
    description: str | None = Field(
        default=None, title="The description of the item", max_length=300
    )
    price: float = Field(gt=0, description="The price must be greater than zero")
    tax: float | None = None

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Annotated[Item, Body(embed=True)]):
    results = {"item_id": item_id, "item": item}
    return results
```
添加单元测试代码test_requestBody.py
```python
import pytest
from fastapi.testclient import TestClient
from requestBody6 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)


# 测试PUT请求，传入有效的Item对象
def test_update_item_valid_input():
	response = client.put("/items/1", json={
		"item": {
			"name": "Foo",
			"description": "A very nice Item",
			"price": 35.4,
			"tax": 3.2
		}
	})

print(f"Response JSON: {response.json()}")
	assert response.status_code == 200
	assert response.json() == {
		"item_id": 1,
		"item": {
			"name": "Foo",
			"description": "A very nice Item",
			"price": 35.4,
			"tax": 3.2
		}
	}

# 使用parametrize来测试多种异常场景
@pytest.mark.parametrize("payload, expected_status", [
	({"item": {"name": "Foo", "description": "A very nice Item", "price": -1.0, "tax": 3.2}}, 422), # 价格小于0
	({"item": {"name": "", "description": "A very nice Item", "price": 35.4, "tax": 3.2}}, 200), # 名称为空
	({"item": {"description": "A very nice Item", "price": 35.4, "tax": 3.2}}, 422), # 缺少名称
	({"item": {"name": "Foo", "description": "A very nice Item", "tax": 3.2}}, 422), # 缺少价格
	({"item": {"name": "Foo", "description": "A very long description that exceeds the maximum length of 300 characters. A very long description that exceeds the maximum length of 300 characters. A very long description that exceeds the maximum length of 300 characters."}}, 422), # 描述超过最大长度
	({"item": {"name": "Foo", "description": "A very nice Item", "price": 0, "tax": 3.2}}, 422), # 价格等于0
])

def test_update_item_invalid_input(payload, expected_status):
	response = client.put("/items/1", json=payload)
	print(f"Response JSON: {response.json()}")
	assert response.status_code == expected_status
```
 执行tox
![[Pasted image 20241116010429.png]]
提交代码github

## 2.2.2 模式的额外信息

```python
from typing import Annotated
from fastapi import Body, FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class Item(BaseModel):
    name: str
    description: str | None = Field(
        default=None, title="The description of the item", max_length=300
    )
    price: float = Field(gt=0, description="The price must be greater than zero")
    tax: float | None = None
    model_config = {
        "json_schema_extra": {
            "examples": [
                {
                    "name": "Foo",
                    "description": "A very nice Item",
                    "price": 35.4,
                    "tax": 3.2,
                }
            ]
        }
    }
```

## 2.2.3 Field的附加参数

在 Field, Path, Query, Body 和其他你之后将会看到的工厂函数，你可以为JSON 模式声明额外信息，你也可以通过给工厂函数传递其他的任意参数来给JSON 模式声明额外信息，比如增加 example:
请记住，传递的那些example不会添加任何验证，只会添加注释，用于文档的目的。

```python
from typing import Annotated
from fastapi import Body, FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class Item(BaseModel):
    name: str = Field(examples=["Foo"])
    description: str | None = Field(default=None, examples=["A very nice Item"])
    price: float = Field(examples=[35.4])
    tax: float | None = Field(default=None, examples=[3.2])

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Annotated[Item, Body(embed=True)]):
    results = {"item_id": item_id, "item": item}
    return results
```

## 2.2.4 Body 额外参数

可以通过传递额外信息给 Field 同样的方式操作Path, Query, Body等。
比如，你可以将请求体的一个 example 传递给 Body:
```python
from typing import Annotated
from fastapi import Body, FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None

body_examples = {
    "name": "细胞生物学",
    "description": "考研书籍",
    "price": 35.8,
    "tax": 0.6,
}

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Annotated[Item, Body(embed=True,example=body_examples)]):
    results = {"item_id": item_id, "item": item}
    return results
```

关于 example 和 examples... 如果参数用example，比如Body(embed=True,example=body_examples) 那么就只需要传入一个字典，这个字典就是一个例子。

如果参数用examples，比如Body(embed=True,examples=body_examples) 那么例子必须被放入列表中，可以放多个，但是docs中只会显示第一个。
##  2.2.5 额外数据类型

可以使用更复杂的数据类型。
下面是一些你可以使用的其他数据类型:
UUID: 一种标准的 "通用唯一标识符" ，在许多数据库和系统中用作ID。 在请求和响应中将以 str 表示。 datetime.datetime: 一个 Python datetime.datetime. 在请求和响应中将表示为 ISO 8601 格式的 str ，比如: 2008-09-15T15:53:00+05:00. datetime.date: Python datetime.date. 在请求和响应中将表示为 ISO 8601 格式的 str ，比如: 2008-09-15. datetime.time: 一个 Python datetime.time. 在请求和响应中将表示为 ISO 8601 格式的 str ，比如: 14:23:55.003. datetime.timedelta: 一个 Python datetime.timedelta. 在请求和响应中将表示为 float 代表总秒数。 Pydantic 也允许将其表示为 "ISO 8601 时间差异编码" bool
```python
from datetime import datetime, time, timedelta
from typing import Annotated
from uuid import UUID
from fastapi import Body, FastAPI

app = FastAPI()

@app.put("/items/{item_id}")
async def read_items(
    item_id: UUID,
    start_datetime: Annotated[datetime | None, Body()] = None,
    end_datetime: Annotated[datetime | None, Body()] = None,
    repeat_at: Annotated[time | None, Body()] = None,
    process_after: Annotated[timedelta | None, Body()] = None,
):
    start_process = start_datetime + process_after
    duration = end_datetime - start_process
    return {
        "item_id": item_id,
        "start_datetime": start_datetime,
        "end_datetime": end_datetime,
        "repeat_at": repeat_at,
        "process_after": process_after,
        "start_process": start_process,
        "duration": duration,
    }
```

# 3 嵌套模型

## 3.1 嵌套模型

Pydantic 模型的每个属性都具有类型。
但是这个类型本身可以是另一个 Pydantic 模型。
因此，你可以声明拥有特定属性名称、类型和校验的深度嵌套的 JSON 对象。

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Image(BaseModel):
    url: str
    name: str

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
    image: Image | None = None

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item):
    results = {"item_id": item_id, "item": item}
    return results
```

 FastAPI 将期望类似于以下内容的请求体： { "name": "Foo", "description": "The pretender", "price": 42.0, "tax": ar"], "image": { "url": "[http://example.com/baz.jpg](http://example.com/baz.jpg)", "name": "The Foo live"
仅仅进行这样的声明，你将通过 FastAPI 获得：
对被嵌入的模型也适用的编辑器支持（自动补全等） 数据转换 数据校验 自动生成文档 } }

## 3.2 特殊的类型和校验
除了普通的单一值类型（如 str、int、float 等）外，你还可以使用从 str 继承的更复杂的单一值类型。
例如，在 Image 模型中我们有一个 url 字段，我们可以把它声明为 Pydantic 的 HttpUrl，而不是 str：
该字符串将被检查是否为有效的 URL，并在 JSON Schema / OpenAPI 文档中进行记录。

```python
from pydantic import BaseModel, HttpUrl
class Image(BaseModel):
    url: HttpUrl
    name: str
```

## 3.3 带有一组子模型的属性

还可以将 Pydantic 模型用作 list、set 等的子类型

```python
from fastapi import FastAPI
from pydantic import BaseModel, HttpUrl

app = FastAPI()

class Image(BaseModel):
    url: HttpUrl
    name: str

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
    images: list[Image] | None = None

@app.put("/items/{item_id}")
async def update_item(item_id: int, item: Item):
    results = {"item_id": item_id, "item": item}
    return results
```

这将期望（转换，校验，记录文档等）下面这样的 JSON 请求体： { "name": "Foo", "description": "The pretender", "price": 42.0, "tax": " ], "images": [ { "url": "[http://example.com/baz.jpg](http://example.com/baz.jpg)", "name": "The Foo live" }, { "url": "[http://example.com/dave.jpg](http://example.com/dave.jpg)", "name": "The Baz" } ] }

## 3.3深度嵌套模型

```python
from fastapi import FastAPI
from pydantic import BaseModel, HttpUrl

app = FastAPI()

class Image(BaseModel):
    url: HttpUrl
    name: str

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
    images: list[Image] | None = None

class Offer(BaseModel):
    name: str
    description: str | None = None
    price: float
    items: list[Item]

@app.post("/offers/")
async def create_offer(offer: Offer):
    return offer
```

## 3.4 纯列表请求体

如果你期望的 JSON 请求体的最外层是一个 JSON array（即 Python list），
则可以在路径操作函数的参数中声明此类型，就像声明 Pydantic 模型一样：
images: List[Image]

```python
from fastapi import FastAPI
from pydantic import BaseModel, HttpUrl

app = FastAPI()

class Image(BaseModel):
    url: HttpUrl
    name: str

@app.post("/images/multiple/")
async def create_multiple_images(images: list[Image]):
    return images
```

## 3.5 任意dict构成的请求体

可以将请求体声明为使用某类型的键和其他类型值的 dict。
无需事先知道有效的字段/属性（在使用 Pydantic 模型的场景）名称是什么。
如果你想接收一些尚且未知的键，这将很有用。
```python
from fastapi import FastAPI
app = FastAPI()

@app.post("/index-weights/")
async def create_index_weights(weights: dict):
    return weights
```

# 4 cookie参数

可以像定义 Query 参数和 Path 参数一样来定义 Cookie 参数。
```python
from typing import Annotated
from fastapi import Cookie, FastAPI
app = FastAPI()
@app.get("/items/")
async def read_items(ads_id: Annotated[str | None, Cookie()]):
    return {"ads_id": ads_id}
```
声明 Cookie 参数的结构与声明 Query 参数和 Path 参数时相同。
你需要使用 Cookie 来声明 cookie 参数，否则参数将会被解释为查询参数

```python
 url = 'http://127.0.0.1:8009/items/' 
headers = {"Cookie":"cka=111a;ckb=111b"}
res = requests.get(url, headers=headers) 
res.text

# 在另一个ipynb文件中运行代码，会得到 '{"ads_id":"你好"}'

# 不知为什么，无法识别Cookie，需要再探索探索
```

# 5 Header参数

可以使用定义 Query, Path 和 Cookie 参数一样的方法定义 Header 参数。
为了声明headers， 你需要使用Header, 因为否则参数将被解释为查询参数。
首先导入 Header:
然后使用和Path, Query and Cookie 一样的结构定义 header 参数
第一个值是默认值，你可以传递所有的额外验证或注释参数：
```python
from typing import Annotated
from fastapi import FastAPI, Header
app = FastAPI()
@app.get("/items/")
async def read_items(user_agent: Annotated[str | None, Header()] = None):
    return {"User-Agent": user_agent}
```

request

```python
url = 'http://127.0.0.1:8009/items/' 
headers = {"User-Agent": "test"}
res = requests.get(url, headers=headers) 
res.text

# 在另一个ipynb文件中运行代码，会得到 '{"User-Agent":"test"}'
```