[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetNumber.png "Workflow Diagram")

```python
from onlinesimru import Driver
driver = Driver('YOUR_TOKEN').numbers()
```

# Example

```python
from onlinesimru import Driver


def main():
    driver = Driver('YOUR_TOKEN').numbers()
    tariffs = driver.tariffs()
    print(tariffs)

    get = driver.get('3223')
    print(get)

    state = driver.state()
    print(state)
    # or
    state = driver.stateOne(tzid)
    print(state)

    # next message
    state = driver.next(tzid)
    ...
    state = driver.state(tzid)

    state = driver.close(tzid)

main()
```

## get [[docs ru](https://onlinesim.ru/docs/api/ru#getnum)] [[docs en](https://onlinesim.ru/docs/api/en#getnum)]

Get new number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |
| $country | 7  | country |
| $reject  | no | exclusion list |

***

## price [[docs ru](https://onlinesim.ru/docs/api/ru#getprice)] [[docs en](https://onlinesim.ru/docs/api/en#getprice)]

Get service price

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $country | 7  | country |
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |


***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate)] [[docs en](https://onlinesim.ru/docs/api/en#getstate)]

Get list number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate)] [[docs en](https://onlinesim.ru/docs/api/en#getstate)]

Get selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## next [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationrevise)] [[docs en](https://onlinesim.ru/docs/api/en#setoperationrevise)]

select next message

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationok)] [[docs en](https://onlinesim.ru/docs/api/en#setoperationok)]

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru#getnumbersstats)] [[docs en](https://onlinesim.ru/docs/api/en#getnumbersstats)]

List tariffs for number for service
