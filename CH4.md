
**Prerequisites**

对 HTML 不熟悉或记忆模糊的，可参考
从“如何创建Web 表单”
https://developer.mozilla.org/en-US/docs/Learn/Forms/Your_first_form
到“客户端表单验证”
https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data
约 15 分钟可阅读完成。

以下将上述部分重点摘要，以方便本章节的学习
1. 表单允许用户输入数据，这些数据通常发送到 Web 服务器进行处理和存储。
2. 由一个或多个表单控件（有时称为小部件widgets）以及一些有助于构建整个表单的其他元素组成
3. 可以对表单控件进行编程，以强制输入特定格式或值（**表单验证**）
4. 表单元素 From element
	1. form (正式定义表单。它是一个容器元素。支持一些特定属性来配置表单的行为方式。它的所有属性都是可选的，但标准做法是始终至少设置 [`action`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#action) 和 [`method`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#method属性：)
		1. `action` 属性定义表单收集的数据在提交时应发送到的位置 （URL）。
		2. `method` 属性定义使用哪种 HTTP 方法发送数据（通常是 `get` 或 `post`）。
	2. 常用的 form 表单控件： [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form), [`<fieldset>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset), [`<legend>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/legend), [`<textarea>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea), [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label), [`<button>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button), and [`<input>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input).等。
```html
<form action="/submit" method="post">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" placeholder="Username"><br>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password" placeholder="Password"><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" placeholder="Email"><br>

    <label for="age">Age:</label>
    <input type="number" id="age" name="age" min="18" max="99"><br>

    <label for="description">Description:</label>
    <textarea id="description" name="description" placeholder="Describe yourself">
    </textarea><br>
    <label for="country">Country:</label>
    <select id="country" name="country">
        <option value="usa">USA</option>
        <option value="canada">Canada</option>
        <option value="uk">UK</option>
    </select><br>

    <label for="interests">Interests:</label><br>
    <input type="checkbox" id="sports" name="interests" value="sports">
    <label for="sports">Sports</label><br>
    <input type="checkbox" id="music" name="interests" value="music">
    <label for="music">Music</label><br>

    <label for="gender">Gender:</label><br>
    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Male</label><br>
    <input type="radio" id="female" name="gender" value="female">
    <label for="female">Female</label><br>

    <label for="birthday">Birthday:</label>
    <input type="date" id="birthday" name="birthday"><br>

    <label for="photo">Upload Photo:</label>
    <input type="file" id="photo" name="photo"><br>

    <input type="submit" value="Submit">
    <input type="reset" value="Reset">
</form>
```
	3. 每个表单控件提供了一个 `name` 属性。这些名称在客户端和服务器端都很重要;它们告诉浏览器为每条数据指定哪个名称，在服务器端，它们让服务器按名称处理每条数据。表单数据将作为名称/值对发送到服务器。
	4. 非文件表单控件的名称和值作为 `name=value` 对发送到服务器，并使用 & 符号连接。
	5. 如果使用get方法发送表单，则发送到服务器的数据将附加到 URL，包含一个问号 （`？`），后跟名称/值对，每个名称/值对由与号 （`&`） 分隔。（例如www.foo.com/?say=Hi&to=Mom）
	6. 如果使用post方法发送表单，则数据将附加到 HTTP 请求的正文中。（同样的表单用 post 发送）
```HTTP
POST / HTTP/2.0
Host: foo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 13

say=Hi&to=Mom

```
`Content-Length` 标头指示正文的大小
`Content-Type` 标头指示发送到服务器的资源类型，application/x-www-form-urlencoded：已编码为 URL 参数的表单数据
如果您需要发送密码（或任何其他敏感数据），切勿使用 `GET` 方法，否则可能会将其显示在 URL 栏中，这将非常不安全。
如果您需要发送大量数据，则首选 `POST` 方法，因为某些浏览器会限制 URL 的大小。此外，许多服务器会限制它们接受的 URL 的长度。
      8. 无论选择get 或 post 方法，服务器都会收到一个字符串，该字符串将被解析，以便将数据作为键/值对列表获取
      9. 使用 HTML 表单发送文件是一种特殊情况。文件是二进制数据 — 或被视为二进制数据 — 而所有其他数据都是文本数据。由于 HTTP 是一种文本协议，因此处理二进制数据有特殊要求。
	  1. 发送文件时，将 [`method`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#method) 属性设置为 `POST`，因为文件内容不能放在 URL 参数中
	  2. 发送文件时，将 [`enctype`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#enctype) 的值设置为 `multipart/form-data` ，因为数据将被拆分为多个部分，每个文件一个部分，一个用于表单正文中包含的文本数据（如果文本也输入到表单中）
	  3. 发送文件时，包括一个或多个 [`<input type=“file”>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file) 控件，以允许用户选择要上传的文件。

略过常用表单控件的属性、样式及验证方式等。

# 4.1 表单数据

FastAPI 的 `Form` 字段用于处理通过 HTML 表单提交的表单数据。
FastAPI 中的 `Form` 字段与 HTML 中的表单控件（如 `<input>`、`<textarea>` 等）相对应。

使用表单，需要安装python-multipart
```bash
uv pip install python-multipart
```

新增文件 postform1.py
```python
from fastapi import FastAPI, Form
app = FastAPI()
@app.post("/login/")
async def login(username: str = Form(), password: str = Form()):
    return {"username": username}
```

添加单元测试代码 test_postform1.py
```python
import pytest
from fastapi.testclient import TestClient
from FirstTryFastAPI.postform1 import app # 导入你的 FastAPI 应用实例

client = TestClient(app)

def test_login_success():
	data = {"username": "testuser", "password": "testpass"}
	response = client.post("/login/", data=data)
	assert response.status_code == 200
	assert response.json() == {"username": "testuser"}
	print("请求正文:", data) # 输出请求正文

def test_login_missing_username():
	data = {"password": "testpass"}
	response = client.post("/login/", data=data)
	assert response.status_code == 422 # FastAPI 会返回 422 Unprocessable Entity
	print("请求正文:", data) # 输出请求正文

def test_login_missing_password():
	data = {"username": "testuser"}
	response = client.post("/login/", data=data)
	assert response.status_code == 422 # FastAPI 会返回 422 Unprocessable Entity
	print("请求正文:", data) # 输出请求正文

def test_login_empty_fields():
	data = {"username": "", "password": ""}
	response = client.post("/login/", data=data)
	assert response.status_code == 200 # FastAPI 会返回 200 OK
	print("请求正文:", data) # 输出请求正文
```

执行
```bash
ruff check . --fix
pytest tests/test_postform1.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch4/01.png)
 推送代码到github。

# 4.2 请求文件
## 4.2.1 hardcoding 硬编码文件上传

上传文件的场景
创建 postfile1.py
```python
from fastapi import FastAPI, UploadFile
app = FastAPI()

@app.post("/uploadfile/")
async def create_upload_file(file: UploadFile):
    return {"filename": file.filename}
```
添加单元测试代码 test_postfile1.py

```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.postfile1 import app # 导入你的 FastAPI 应用实例
from io import BytesIO

client = TestClient(app)

def test_upload_file():
	# 创建一个模拟的文件对象
	file_content = b"Hello, this is a test file."
	file_name = "testfile.txt"
	
	# 使用 BytesIO 创建一个文件对象
	file_like = BytesIO(file_content)
	file_like.name = file_name # 设置文件名
	
	# 发送 POST 请求上传文件
	response = client.post("/uploadfile/", files={"file": (file_like.name, file_like, "text/plain")})

	# 验证响应
	assert response.status_code == 200
	assert response.json() == {"filename": file_name}
```

执行
```bash
ruff check . --fix
pytest tests/test_postfile1.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch4/02.png)
 推送代码到github。
 
## 4.2.2 可选文件上传 single

上传文件的场景
创建 postfile2.py
```python
from fastapi import FastAPI, UploadFile
app = FastAPI()

@app.post("/uploadfile/")
async def create_upload_file(file: UploadFile | None = None):
    if not file:
        return {"message": "No upload file sent"}
    else:
        return {"filename": file.filename}
```

添加单元测试代码 test_postfile2.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.postfile2 import app # 导入你的 FastAPI 应用实例
from io import BytesIO

client = TestClient(app)

def test_upload_file_success():
	# 创建一个模拟的文件对象
	file_content = b"Hello, this is a test file."
	file_name = "testfile.txt"
	
	# 使用 BytesIO 创建一个文件对象
	file_like = BytesIO(file_content)
	file_like.name = file_name # 设置文件名
	
	
	# 发送 POST 请求上传文件
	response = client.post("/uploadfile/", files={"file": (file_like.name, file_like, "text/plain")})
	
	# 验证响应
	assert response.status_code == 200
	assert response.json() == {"filename": file_name}


def test_upload_file_no_file():
	# 发送 POST 请求而不上传文件
	response = client.post("/uploadfile/")
	
	# 验证响应
	assert response.status_code == 200
	assert response.json() == {"message": "No upload file sent"}
```

执行
```bash
ruff check . --fix
pytest tests/test_postfile2.py
```
结果截图

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch4/03.png)
 推送代码到github。
 
## 4.2.3 可选文件上传 multi

上传文件的场景
创建 postfile3.py
```python
from fastapi import FastAPI, UploadFile
app = FastAPI()

@app.post("/uploadfiles/")
async def create_upload_files(files: list[UploadFile]):
    return {"filenames": [file.filename for file in files]}
```

添加单元测试代码 test_postfile3.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.postfile3 import app # 导入你的 FastAPI 应用实例
from io import BytesIO

client = TestClient(app)

def test_upload_multiple_files():
	# 创建多个模拟的文件对象
	file_contents = [b"Hello from file 1.", b"Hello from file 2."]
	file_names = ["file1.txt", "file2.txt"]
	
	# 使用 BytesIO 创建文件对象
	files = [
		(file_name, BytesIO(file_content), "text/plain")
		for file_name, file_content in zip(file_names, file_contents)
	]

	# 发送 POST 请求上传多个文件
	
	response = client.post("/uploadfiles/", files=[("files", (file_name, file_like, content_type)) for file_name, file_like, content_type in files])


	# 验证响应
	assert response.status_code == 200
	assert response.json() == {"filenames": file_names}

def test_upload_no_files():
	# 发送 POST 请求而不上传文件
	response = client.post("/uploadfiles/")
	
	# 验证响应
	assert response.status_code == 422 # FastAPI 会返回 422 Unprocessable Entity
```

执行
```bash
ruff check . --fix
pytest tests/test_postfile3.py
```
结果截图

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch4/04.png)
 推送代码到github。

# 4.3 请求表单和文件

上传表单和文件的场景
创建 postfile4.py
```python
from fastapi import FastAPI, File, Form, UploadFile
app = FastAPI()

@app.post("/files/")
async def create_file(
    file: UploadFile = File(), token: str = Form()
):
    return {
        "token": token,
        "file_name": file.filename,
    }
```

添加单元测试代码 test_postfile4.py
```python
from fastapi.testclient import TestClient
from FirstTryFastAPI.postfile4 import app # 导入你的 FastAPI 应用实例
from io import BytesIO

client = TestClient(app)

def test_create_file_with_token():
	# 创建一个模拟的文件对象
	file_content = b"Hello, this is a test file."
	file_name = "testfile.txt"
	# 使用 BytesIO 创建一个文件对象
	file_like = BytesIO(file_content)
	file_like.name = file_name # 设置文件名
	# 发送 POST 请求上传文件和 token
	response = client.post(
		"/files/",
		files={"file": (file_like.name, file_like, "text/plain")},
		data={"token": "test_token"}
	)
	# 验证响应
	assert response.status_code == 200
	assert response.json() == {
		"token": "test_token",
		"file_name": file_name,
	}

def test_create_file_without_token():
	# 创建一个模拟的文件对象
	file_content = b"Hello, this is a test file."
	file_name = "testfile.txt"
	
	# 使用 BytesIO 创建一个文件对象
	file_like = BytesIO(file_content)
	file_like.name = file_name # 设置文件名
	
	# 发送 POST 请求上传文件而不提供 token
	response = client.post(
		"/files/",
		files={"file": (file_like.name, file_like, "text/plain")}
	)
	# 验证响应
	assert response.status_code == 422 # FastAPI 会返回 422 Unprocessable Entity
```

执行
```bash
ruff check . --fix
pytest tests/test_postfile4.py
```
结果截图
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch4/05.png)
 推送代码到github。