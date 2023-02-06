[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Methods

```python
from onlinesimru import UserService

client = UserService('YOUR_TOKEN')
user = client.user()
```

# Example

```python
from onlinesimru import UserService

def main():
    client = UserService('YOUR_TOKEN')
    user = client.user()
    print(user)

main()
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru/getBalance)] [[docs en](https://onlinesim.ru/docs/api/en/getBalance)]

Get user balance and income

***

## profile

Get User profile
