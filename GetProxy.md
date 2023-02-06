[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetProxy.png "Workflow Diagram")

```python
from onlinesimru import UserService

client = UserService('YOUR_TOKEN')
proxy = client.proxy()
```

# Example

```python
from onlinesimru import UserService


def main():
    client = UserService('YOUR_TOKEN')
    proxy = client.proxy()
    get = proxy.get()
    print(get)

    state = proxy.state()
    print(state)
    # or 
    state = proxy.stateOne(tzid)
    print(state)

main()
```


## get [[docs ru](https://onlinesim.ru/docs/api/ru/proxy/getProxy)] [[docs en](https://onlinesim.ru/docs/api/en/proxy/getProxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $class    | days            | days or traffic |
| $type     | private         | proxy type  for days |
| $connect  | https           | connection type for days |
| $count    | 1               | days count  |
| $operator | any             | operator code |
| $country  | 7               | country |
| $city     | any             | city |
| $port_count | 1             | port count for muliport |
| $session    | true          | session for traffic |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru/proxy/getState)] [[docs en](https://onlinesim.ru/docs/api/en/proxy/getState)]

Get proxy list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $orderby   | no            | ASC or DESC |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru/proxy/getState)] [[docs en](https://onlinesim.ru/docs/api/en/proxy/getState)]

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeIp [[docs ru](https://onlinesim.ru/docs/api/ru/proxy/changeIp)] [[docs en](https://onlinesim.ru/docs/api/en/proxy/changeIp)]

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeType [[docs ru](https://onlinesim.ru/docs/api/ru/proxy/changeType)] [[docs en](https://onlinesim.ru/docs/api/en/proxy/changeType)]

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## setComment [[docs ru](https://onlinesim.ru/docs/api/ru/proxy/setComment)] [[docs en](https://onlinesim.ru/docs/api/en/proxy/setComment)]

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $comment   | no            | comment for proxy^ empty string for delete |