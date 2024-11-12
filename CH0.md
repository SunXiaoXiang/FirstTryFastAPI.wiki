
# conda 创建环境并安装

使用conda创建虚拟环境并安装jupyterlab，完成教程所有内容。

```bash
conda create -n fastapi_env python=3.10
conda activate fastapi_env
pip install fastapi jupyterlab
```

![[Pasted image 20241110232938.png]]


## 测试 jupyter lab 和 fastapi 的安装
```bash
jupyter lab
```
![[Pasted image 20241110233810.png]]


# UV创建环境并安装

按照fastapi(https://fastapi.tiangolo.com/zh/)的教程建议，使用uv安装虚拟环境，并完成本教程所有内容。

1. https://github.com/codespaces 在github codespaces 中选**Blank**，创建一个codespaces环境。
```bash
python --version
```

![[Pasted image 20241111161023.png]]

2. codespaces 默认的环境是3.12.1。 教材中使用的是3.10，安装虚拟环境，并更换python版本

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

#mac 系统还可以如下安装
brew install uv
```
![[Pasted image 20241111161149.png]]


3. 适用uv安装虚拟环境，并安装python3.10。uv的文档地址 https://docs.astral.sh/uv
	1. 检查uv版本
	2. 安装python3.10
	3. 检查python环境
	4. 创建3.10的虚拟环境，命名为venv
	5. 激活虚拟环境
	6. 检查当前环境的python位置
	7. 检查当前环境python版本
```bash
uv --version
uv python install 3.10
uv python list
uv venv --python 3.10
source .venv/bin/activate
which python
python --version
```

![[Pasted image 20241111161819.png]]

4. 安装uvicorn、fastapi、pytest、ruff等，（并未安装jupyterlab）, 并在vscode 扩展中安装 Ruff。

```bash
#启动虚拟环境
source .venv/bin/activate

uv pip install "fastapi[standard]" pytest ruff uvicorn
```

![[Pasted image 20241111162744.png]]

5. 创建工作目录
```bash
uv init fastapi_demo
cd fastapi_demo
uv add ruff
uvx ruff check
```

![[Pasted image 20241111163603.png]]

6. 为hello.py编写测试用例

![[Pasted image 20241111164139.png]]

![[Pasted image 20241111164121.png]]
7. 为hello.py测试用例覆盖度
```bash
uv pip install pytest-cov
pytest --cov=hello --cov-report=term-missing
```
![[Pasted image 20241111203710.png]]
8. 使用tox配置
```ini
#tox.ini
[tox]
envlist = py310
#envlist = py310, py311, py312

[testenv]
deps =
	-r{toxinidir}/requirements.txt

commands =
	ruff check .
	pytest --cov=helloworld --cov=simple --cov-report=term-missing
```
9. 在githhub建立代码仓库，并将上述代码push到github上（忽略）
# 使用Marscode

使用网页版Marscode，配置github，将代码仓同步到Marscode，因默认python版本为3.12，故重新安装3.10的python环境.
使用pip时，marscode的环境比codespaces还是慢不少。


```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
uv python install 3.10
uv venv --python 3.10
source .venv/bin/activate
which python
python --version
uv pip install tox
tox
```
因依赖项都配置在requirements.txt中，在执行tox时会先安装所有依赖项，并执行代码检查和代码测试。

![[Pasted image 20241112083031.png]]

```bash
uv pip install "fastapi[standard]"

```









