[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetForward.png "Workflow Diagram")

```python
from onlinesimru import GetForward
```

# Example

```python
from onlinesimru import GetForward
import asyncio

async def main():
    client = GetForward('YOUR_TOKEN')
    get = await client.get()
    print(get)

    state = await client.state()
    print(state)
    # or
    state = await client.stateOne(tzid)
    print(state)
    ...
    forwardingList = await client.forwardingList(tzid)
    print(forwardingList)
    ...
    callList = await client.callList(tzid)
    print(callList)
    ...
    close = await client.close(tzid)
    print(close)

asyncio.get_event_loop().run_until_complete(main())
```


## get [[docs ru](https://onlinesim.ru/docs/api/ru#getcallnumberlist)] [[docs en](https://onlinesim.ru/docs/api/en#getcallnumberlist)]

Get new number for forward

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $forward_numbers  | no             | array with numbers |
| $service          | unlimited_sms  | unlimited_sms or forward_without_sms |
| $region           | all            | region |
| $reject           | no             | exclusion list |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate17)] [[docs en](https://onlinesim.ru/docs/api/en#getstate17)]

Get list number for forward

| Params  | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate17)] [[docs en](https://onlinesim.ru/docs/api/en#getstate17)]

Get selected number for forward

| Params  | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## next [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationrevise18)] [[docs en](https://onlinesim.ru/docs/api/en#getstate17setoperationrevise18)]

select next message

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationok19)] [[docs en](https://onlinesim.ru/docs/api/en#setoperationok19)]

closes the operation, after closing forwarding will be enabled

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## setEnable [[docs ru](https://onlinesim.ru/docs/api/ru#setforwardstatusenable)] [[docs en](https://onlinesim.ru/docs/api/en#setforwardstatusenable)]

Enable selected number for forward

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## forwardingList [[docs ru](https://onlinesim.ru/docs/api/ru#forwardinglist)] [[docs en](https://onlinesim.ru/docs/api/en#forwardinglist)]

List active number for forward

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |
| $page | 1 | page number |
| $orderby | ASC | ASC or DESC |

## save [[docs ru](https://onlinesim.ru/docs/api/ru#forwardingsave)] [[docs en](https://onlinesim.ru/docs/api/en#forwardingsave)]

Update selected number for forward

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |
| $auto| true | page number |
| $forward_number| no | array with numbers for forward |

## remove [[docs ru](https://onlinesim.ru/docs/api/ru#forwardingremove)] [[docs en](https://onlinesim.ru/docs/api/en#forwardingremove)]

Close selected number for forward

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

## callList [[docs ru](https://onlinesim.ru/docs/api/ru#getcallnumberlist)] [[docs en](https://onlinesim.ru/docs/api/en#getcallnumberlist)]

History selected number for forward

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |
| $count| true | count in page |
| $page | 1 | page number |
| $orderby | ASC | ASC or DESC |