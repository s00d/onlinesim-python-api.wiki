[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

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
    countries = driver.countries()
    print(countries)

    numbers = driver.numbers(countries[0]['country'])
    print(numbers)

    messages = driver.messages(numbers[0]['number'])
    print(messages)

main()
```

## countries [[docs ru](https://onlinesim.ru/docs/api/ru/free/getFreeCountryList)] [[docs en](https://onlinesim.ru/docs/api/en/free/getFreeCountryList)]

Get country list

***

## numbers [[docs ru](https://onlinesim.ru/docs/api/ru/free/getFreePhoneList)] [[docs en](https://onlinesim.ru/docs/api/en/free/getFreePhoneList)]

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## messages [[docs ru](https://onlinesim.ru/docs/api/ru/free/getFreeMessageList)] [[docs en](https://onlinesim.ru/docs/api/en/free/getFreeMessageList)]

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |