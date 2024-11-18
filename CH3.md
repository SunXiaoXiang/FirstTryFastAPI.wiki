# 3.1 响应模型

创建response1.py
```python
from fastapi import FastAPI
from pydantic import BaseModel, EmailStr

app = FastAPI()

class UserIn(BaseModel):
    username: str
    password: str
    email: EmailStr
    full_name: str | None = None

class UserOut(BaseModel):
    username: str
    email: EmailStr
    full_name: str | None = None

@app.post("/user/", response_model=UserOut)
async def create_user(user: UserIn):
    return user
```


创建test_response1.py
```python
import pytest
from fastapi.testclient import TestClient
from response1 import app # 导入你的FastAPI应用实例

# 创建一个测试客户端
client = TestClient(app)

# 测试POST请求，传入有效的UserIn对象
def test_create_user_valid_input():
	response = client.post("/user/", json={
		"username": "johndoe",
		"password": "secret",
		"email": "johndoe@example.com",
		"full_name": "John Doe"
	})
	print(f"Response JSON: {response.json()}")
	assert response.status_code == 200
	assert response.json() == {
		"username": "johndoe",
		"email": "johndoe@example.com",
		"full_name": "John Doe"
	}

# 使用parametrize来测试多种异常场景
@pytest.mark.parametrize("payload, expected_status", [
	({"username": "johndoe", "password": "secret", "email": "invalid_email"}, 422), # 无效的电子邮件
	({"username": "", "password": "secret", "email": "johndoe@example.com"}, 200), # 空的用户名
	({"username": "johndoe", "password": "", "email": "johndoe@example.com"}, 200), # 空的密码
	({"username": "johndoe", "email": "johndoe@example.com"}, 422), # 缺少密码
	({"password": "secret", "email": "johndoe@example.com"}, 422), # 缺少用户名
	({"username": "johndoe", "password": "secret", "email": "johndoe@example.com", "full_name": "x" * 1000}, 200), # 姓名过长
])

def test_create_user_invalid_input(payload, expected_status):
	response = client.post("/user/", json=payload)
	print(f"Response JSON: {response.json()}")
	assert response.status_code == expected_status
```
 
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch3/01.png)

# 3.2 多个模型


```python
from fastapi import FastAPI
from pydantic import BaseModel, EmailStr

app = FastAPI()
class UserIn(BaseModel):
	username: str
	password: str
	email: EmailStr
	full_name: str | None = None

class UserOut(BaseModel):
	username: str
	email: EmailStr
	full_name: str | None = None
	
class UserInDB(BaseModel):
	username: str
	hashed_password: str
	email: EmailStr
	full_name: str | None = None

def fake_password_hasher(raw_password: str):
	return "supersecret" + raw_password

def fake_save_user(user_in: UserIn):
	hashed_password = fake_password_hasher(user_in.password)
	user_in_db = UserInDB(**user_in.model_dump(), hashed_password=hashed_password)
	print("User saved! ..not really")
	return user_in_db


@app.post("/user/", response_model=UserOut)
async def create_user(user_in: UserIn):
	user_saved = fake_save_user(user_in)
	return user_saved
```

```python
import pytest
from fastapi.testclient import TestClient
from FirstTryFastAPI.response2 import app

client = TestClient(app)


@pytest.mark.parametrize("username, password, email, full_name, expected_status, expected_response", [
("testuser", "testpassword", "test@example.com", "Test User", 200, {
"username": "testuser",
"email": "test@example.com",
"full_name": "Test User"
}),
("testuser", "testpassword", "invalid-email", "Test User", 422, None) # Invalid email case
])

def test_create_user(username, password, email, full_name, expected_status, expected_response):
	response = client.post("/user/",json={
		"username": username,
		"password": password,
		"email": email,
		"full_name": full_name
		}
	)

	assert response.status_code == expected_status

if expected_response is not None:
	assert response.json() == expected_response
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch3/02.png)


![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch3/03.png)
# 3.3. 响应状态码

可以在以下任意的路径操作中使用 status_code 参数来声明用于响应的 HTTP 状态码
@app.get() @app.post() @app.put() @app.delete(
注意，status_code 是「装饰器」方法（get，post 等）的一个参数。不像之前的所有参数和请求体，它不属于路径操作函数。) 等等。

```python
from fastapi import FastAPI
app = FastAPI()

@app.post("/items/", status_code=201)
async def create_item(name: str):
    return {"name": name}
```

status_code 参数接收一个表示 HTTP 状态码的数字。
status_code 也能够接收一个 IntEnum 类型，比如 Python 的 http.HTTPStatus。

HTTP 状态码是服务器在响应客户端请求时返回的三位数字代码，用于指示请求的处理结果。状态码分为五个类别，每个类别代表不同的响应类型。以下是对各个类别及其常见状态码的简单介绍：
1. 信息性状态码 (1xx)
- 100 Continue：表示客户端可以继续发送请求的其余部分。
- 101 Switching Protocols：表示服务器正在切换协议。
2. 成功状态码 (2xx)
- 200 OK：请求成功，服务器返回所请求的数据。
- 201 Created：请求成功，服务器创建了新的资源。
- 204 No Content：请求成功，但没有返回任何内容。
 3. 重定向状态码 (3xx)
- 301 Moved Permanently：请求的资源已被永久移动到新位置，客户端应使用新 URL。
- 302 Found：请求的资源临时移动到新位置，客户端应使用新 URL。
- 304 Not Modified：资源未被修改，客户端可以使用缓存的版本。
4. 客户端错误状态码 (4xx)
- 400 Bad Request：请求无效，服务器无法理解。
- 401 Unauthorized：请求未授权，客户端需要提供身份验证信息。
- 403 Forbidden：服务器拒绝请求，客户端没有权限访问资源。
- 404 Not Found：请求的资源未找到。
- 422 Unprocessable Entity：请求格式正确，但无法处理（例如，验证失败）。
 5. 服务器错误状态码 (5xx)
- 500 Internal Server Error：服务器遇到意外情况，无法完成请求。
- 502 Bad Gateway：作为网关或代理的服务器收到无效响应。
- 503 Service Unavailable：服务器当前无法处理请求，通常是由于过载或维护。

可以使用来自 fastapi.status 的便捷变量。
它们只是一种便捷方式，它们具有同样的数字代码，但是这样使用你就可以使用编辑器的自动补全功能来查找它们。

```python
from fastapi import FastAPI, status
app = FastAPI()

@app.post("/items/", status_code=status.HTTP_201_CREATED)
async def create_item(name: str):
    return {"name": name}
```

常用的 HTTP 状态码便捷变量
- 成功状态码
- HTTP_200_OK：表示请求成功。
- HTTP_201_CREATED：表示请求成功并创建了新资源。
- HTTP_204_NO_CONTENT：表示请求成功但没有返回内容。
- 重定向状态码
- HTTP_301_MOVED_PERMANENTLY：表示资源已永久移动。
- HTTP_302_FOUND：表示资源临时移动。
- 客户端错误状态码
- HTTP_400_BAD_REQUEST：表示请求无效。
- HTTP_401_UNAUTHORIZED：表示未授权。
- HTTP_403_FORBIDDEN：表示禁止访问。
- HTTP_404_NOT_FOUND：表示未找到资源。
- HTTP_422_UNPROCESSABLE_ENTITY：表示请求格式正确但无法处理。
- 服务器错误状态码
- HTTP_500_INTERNAL_SERVER_ERROR：表示服务器内部错误。
- HTTP_502_BAD_GATEWAY：表示作为网关的服务器收到无效响应。
- HTTP_503_SERVICE_UNAVAILABLE：表示服务不可用。
