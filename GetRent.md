[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetRent.png "Workflow Diagram")

```python
from onlinesimru import GetRent
```

# Example

```python
from onlinesimru import GetRent
import asyncio

async def main():
    client = GetRent('YOUR_TOKEN')
    tariffs = await client.tariffs()
    print(tariffs)

    get = await client.get()
    print(get)

    state = await client.state()
    print(state)
    # or 
    state = await client.stateOne(tzid)
    print(state)
    ...
    close = await client.close(tzid)
    close(state)

asyncio.get_event_loop().run_until_complete(main())
```

## get [[docs ru](https://onlinesim.ru/docs/api/ru#getrentnum)] [[docs en](https://onlinesim.ru/docs/api/en#getrentnum)]

Get new rent number

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $country      | 7             | country |
| $days         | 1             | count rent days |
| $extension   | false.         | auto extension |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#getrentstate)]

Get numbers list

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#getrentstate)]

Get selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## extend [[docs ru](https://onlinesim.ru/docs/api/ru#extendrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#extendrentstate)]

Extend user number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $days   | 1            | days count |

***

## portReload [[docs ru](https://onlinesim.ru/docs/api/ru#portreload)] [[docs en](https://onlinesim.ru/docs/api/en#portreload)]

Reload selected port

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru#tariffsrent)] [[docs en](https://onlinesim.ru/docs/api/en#tariffsrent)]

Rent tariffs

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru#closerentnum)] [[docs en](https://onlinesim.ru/docs/api/en#closerentnum)]

Close selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |