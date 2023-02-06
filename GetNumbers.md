[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetNumber.png "Workflow Diagram")

```python
from onlinesimru import UserService

client = UserService('YOUR_TOKEN')
numbers = client.numbers()
```

# Example

```python
from onlinesimru import UserService


def main():
    client = UserService('YOUR_TOKEN')
    numbers = client.numbers()
    tariffs = numbers.tariffs()
    print(tariffs)

    get = numbers.get('3223')
    print(get)

    state = numbers.state()
    print(state)
    # or
    state = numbers.stateOne(tzid)
    print(state)

    # next message
    state = numbers.next(tzid)
    ...
    state = numbers.state(tzid)

    state = numbers.close(tzid)

main()
```

## get [[docs ru](https://onlinesim.ru/docs/api/ru/sms/getNum)] [[docs en](https://onlinesim.ru/docs/api/en/sms/getNum)]

Get new number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $service | no | https://onlinesim.ru/docs/api/ru/sms/getNumbersStats |
| $country | 7  | country |
| $reject  | no | exclusion list |

***

## price [[docs ru](https://onlinesim.ru/docs/api/ru/sms/getNum)] [[docs en](https://onlinesim.ru/docs/api/en/sms/getNum)]

Get service price

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $country | 7  | country |
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |


***

## state [[docs ru](https://onlinesim.ru/docs/api/ru/sms/getState)] [[docs en](https://onlinesim.ru/docs/api/en/sms/getState)]

Get list number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru/sms/getState)] [[docs en](https://onlinesim.ru/docs/api/en/sms/getState)]

Get selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## next [[docs ru](https://onlinesim.ru/docs/api/ru/sms/setOperationRevise)] [[docs en](https://onlinesim.ru/docs/api/ru/sms/setOperationRevise)]

select next message

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru/sms/setOperationOk)] [[docs en](https://onlinesim.ru/docs/api/en/sms/setOperationOk)]

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru/sms/getNumbersStats)] [[docs en](https://onlinesim.ru/docs/api/en/sms/getNumbersStats)]

List tariffs for number for service
