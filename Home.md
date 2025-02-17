![](https://img.shields.io/badge/Python-3.9-brightgreen.svg)
[![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicolay-r/bulk-chain/blob/master/bulk_chain_tutorial.ipynb)
[![twitter](https://img.shields.io/twitter/url/https/shields.io.svg?style=social)](https://x.com/nicolayr_/status/1847969224636961033)
[![PyPI downloads](https://img.shields.io/pypi/dm/bulk-chain.svg)](https://pypistats.org/packages/bulk-chain)

A lightweight, no-strings-attached **framework**  for your LLM that allows applying [Chain-of-Thought](https://arxiv.org/abs/2201.11903)-alike prompt `schema` (See [related section](#chain-of-thought-schema)) towards a massive textual collections.

# Contents

* [API](#api)
* [Batching](#batching)


# API 

Download this provider:
```bash
wget https://raw.githubusercontent.com/nicolay-r/nlp-thirdgate/refs/heads/master/llm/replicate_104.py
```

This is a simple example of API usage:

```python
from bulk_chain.core.utils import dynamic_init
from bulk_chain.api import iter_content

llm = dynamic_init(class_dir=join("."),
                   class_filepath="replicate_104.py",
                   class_name="Replicate")(api_token="<API-KEY>")

content_it = iter_content(
    # 1. Your iterator of dictionaries
    data_it,
    # 2. Your third-party model implementation.
    llm=llm,
    # 3. Your schema.              
    schema="ext/schema/default.json")
    
for content in content_it:
    # Handle your LLM responses here ...
```


# Batching

You can enable batching support via the `support_batching` parameter.
```python
class YourLLM(BaseLM):

    def __init__(self, **kwargs):
        super(YourLLM, self).__init__(support_batching=True, **kwargs)
        # Any further initialization.
```