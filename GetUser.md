[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Methods

```python
from onlinesimru import GetUser
```

# Example

```python
from onlinesimru import GetUser
import asyncio

def main():
    client = GetUser('YOUR_TOKEN')
    balance = client.balance()
    print(balance)

main()
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile
