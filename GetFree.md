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
import asyncio

async def main():
    client = GetFree('YOUR_TOKEN')
    countries = await client.countries()
    print(countries)

    numbers = await client.numbers(countries[0]['country'])
    print(numbers)

    messages = await client.messages(numbers[0]['number'])
    print(messages)

asyncio.get_event_loop().run_until_complete(main())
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