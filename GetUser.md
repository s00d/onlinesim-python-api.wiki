[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Methods

```python
from onlinesimru import Driver
driver = Driver('YOUR_TOKEN').user()
```

# Example

```python
from onlinesimru import Driver

def main():
    driver = Driver('YOUR_TOKEN').user()
    balance = driver.balance()
    print(balance)

main()
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile
