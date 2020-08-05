[[<< go back](https://github.com/s00d/onlinesim-js-api/wiki)]

# Methods

```python
from onlinesimru import GetUser
```

# Example

```python
from onlinesimru import GetFree, GetRent, GetProxy, GetForward, GetUser, GetNumbers
import asyncio

async def main():
    client = GetUser('YOUR_TOKEN')
    balance = await client.balance()
    print(balance)

asyncio.get_event_loop().run_until_complete(main())
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile
