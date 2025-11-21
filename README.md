# Quick Start:

## Medusa1 training on vicuna-7b-v1.5

### package installing:

```
# basic: python==3.10
pip install \
accelerate==1.10.1 \
aiohappyeyeballs==2.6.1 \
aiohttp==3.13.2 \
aiosignal==1.4.0 \
annotated-doc==0.0.4 \
annotated-types==0.7.0 \
anyio==4.11.0 \
async-timeout==5.0.1 \
attrs==25.4.0 \
bitsandbytes==0.48.2 \
certifi==2025.10.5 \
charset-normalizer==3.4.4 \
click==8.1.8 \
deepspeed==0.18.2 \
einops==0.8.1 \
eval-type-backport==0.2.2 \
exceptiongroup==1.3.0 \
fastapi==0.121.2 \
filelock==3.19.1 \
frozenlist==1.8.0 \
fschat==0.2.36 \
fsspec==2025.10.0 \
gitdb==4.0.12 \
gitpython==3.1.45 \
h11==0.16.0 \
hf-xet==1.2.0 \
hjson==3.1.0 \
httpcore==1.0.9 \
httpx==0.28.1 \
huggingface-hub==0.36.0 \
idna==3.11 \
zipp==3.23.0

pip install -e .

pip install -e ".[train]"

```

### running instruction:

running in root:

```
bash ./scripts/train_vicuna_7b.sh
```
