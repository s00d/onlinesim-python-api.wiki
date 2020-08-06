[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods

```python
from onlinesimru import GetUser
```

# Example

```python
from onlinesimru import GetFree


def main():
    client = GetFree('YOUR_TOKEN')
    countries = client.countries()
    print(countries)

    numbers = client.numbers(countries[0]['country'])
    print(numbers)

    messages = client.messages(numbers[0]['number'])
    print(messages)

main()
```

## countries [[docs ru](https://onlinesim.ru/docs/api/ru#getfreecountrylist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreecountrylist)]

Get country list

***

## numbers [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## messages [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |