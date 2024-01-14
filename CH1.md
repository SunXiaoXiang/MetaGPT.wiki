# 获得MetaGPT

## 系统需要Python 3.9 + 以上

```bash
python3 --verison
```

本地conda环境配置

```bash 
conda create -n metagpt python=3.11 
conda activate metagpt
```


本地环境中安装MetaGPT包
```bash
# 使用pip获取MetaGPT
pip install metagpt

# 使用pip获取MetaGPT(v0.5.2 本项目中推荐版本)
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple metagpt==0.5.2

# 获取最新版metagpt
pip install git+https://github.com/geekan/MetaGPT

# 通过github仓库获取MetaGPT
git clone https://github.com/geekan/MetaGPT.git
cd /your/path/to/MetaGPT
pip install -e .
```
# 配置MetaGPT

**MetaGPT将会按照下述优先级来读取你的配置：****`config/key.yaml > config/config.yaml > environment variable`**

## 利用`config.yaml`（或`key.yaml`）文件来配置OpenAI API服务的方法
1. 在当前项目的工作目录下，新建一个文件夹`config`并在该文件夹下添加一个`config.yaml`或`key.yaml`文件
2. 拷贝样例配置 [config.yaml](https://github.com/geekan/MetaGPT/blob/main/config/config.yaml) 中的内容到你的新文件中。
3. 在新文件内设置自己的OPENAI API KEY配置：
```Plaintext
OPENAI_API_KEY:"sk-..." # YOUR_API_KEYOPENAI_API_MODEL:"intended model" # gpt-4, gpt-3.5-turbo, etc.
```
## 系统环境变量中配置OpenAI API Key 

```
export OPENAI_API_KEY="sk-..."  填入你自己的OpenAI API key
export OPENAI_API_MODEL="intended model" 选择你要使用的模型，例如：gpt-4, gpt-3.5-turbo
export OPENAI_API_BASE="https://api.openai-forward.com/v1"
```
## Python代码中使用OS库，设定OpenAI API Key
```python
import os
os.environ["OPENAI_API_KEY"] = "sk-..."  # 填入你自己的OpenAI API key
os.environ["OPENAI_API_MODEL"] = "intended model" # 选择你要使用的模型，例如：gpt-4, gpt-3.5-turbo
os.environ["OPENAI_API_BASE"] = "https://api.openai-forward.com/v1"
```

# 首次启动

## 安装jupyter

```bash
conda install jupyter
```


# 操作部分

## 安装 miniconda
## metagpt

```
conda create -n metagpt python=3.9

pip install -i https://pypi.tuna.tsinghua.edu.cn/simple metagpt==0.5.2

conda install jupyter

jupyter notebook


conda deactivate

conda remove -n metagpt --all
```