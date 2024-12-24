![](https://img.shields.io/badge/Python-3.9-brightgreen.svg)
[![](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nicolay-r/bulk-chain/blob/master/bulk_chain_tutorial.ipynb)
[![twitter](https://img.shields.io/twitter/url/https/shields.io.svg?style=social)](https://x.com/nicolayr_/status/1847969224636961033)
[![PyPI downloads](https://img.shields.io/pypi/dm/bulk-chain.svg)](https://pypistats.org/packages/bulk-chain)

<p align="center">
    <img src="https://github.com/user-attachments/assets/d755e760-6690-4d1c-981f-8410b2b3c367">
</p>

A lightweight, no-strings-attached **framework**  for your LLM that allows applying [Chain-of-Thought](https://arxiv.org/abs/2201.11903)-alike prompt `schema` (See [related section](#chain-of-thought-schema)) towards a massive textual collections.

# Contents

* [API](#api)


# API 

This is a simple example of API usage:

```python
from bulk_chain.core.utils import dynamic_init
from bulk_chain.infer import iter_content

llm = dynamic_init(class_dir=join("."),
                   class_filepath="ext/replicate.py",
                   class_name="Replicate")(api_token="<API-KEY>")

responses_it = iter_content(
    # 1. Your iterator of dictionaries
    data_it,
    # 2. Your third-party model implementation.
    llm=llm,
    # 3. Your schema.              
    schema="ext/schema/default.json")
    
for data in responses_it:
    # Handle your LLM responses here ...
```