
# conda 创建环境并安装

使用conda创建虚拟环境并安装jupyterlab，完成教程所有内容。

```bash
conda create -n fastapi_env python=3.10
conda activate fastapi_env
pip install fastapi jupyterlab
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/01.png)


## 测试 jupyter lab 和 fastapi 的安装
```bash
jupyter lab
```
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/02.png)


# UV创建环境并安装

按照fastapi(https://fastapi.tiangolo.com/zh/)的教程建议，使用uv安装虚拟环境，并完成本教程所有内容。

1. https://github.com/codespaces 在github codespaces 中选**Blank**，创建一个codespaces环境。
```bash
python --version
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/03.png)

2. codespaces 默认的环境是3.12.1。 教材中使用的是3.10，安装虚拟环境，并更换python版本

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

#mac 系统还可以如下安装
brew install uv
```
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/04.png)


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

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/05.png)

4. 安装uvicorn、fastapi、pytest、ruff等，（并未安装jupyterlab）, 并在vscode 扩展中安装 Ruff。

```bash
#启动虚拟环境
source .venv/bin/activate

uv pip install "fastapi[standard]" pytest ruff uvicorn
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/06.png)

5. 创建工作目录
```bash
uv init fastapi_demo
cd fastapi_demo
uv add ruff
uvx ruff check
```

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/07.png)

6. 为hello.py编写测试用例

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/08.png)

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/09.png)
7. 为hello.py测试用例覆盖度
```bash
uv pip install pytest-cov
pytest --cov=hello --cov-report=term-missing
```
![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/10.png)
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

![](https://github.com/SunXiaoXiang/FirstTryFastAPI/blob/main/imgs/ch0/11.png)

```bash
uv pip install "fastapi[standard]"

```









