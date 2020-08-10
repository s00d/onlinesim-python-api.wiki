[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetProxy.png "Workflow Diagram")

```python
from onlinesimru import Driver
driver = Driver('YOUR_TOKEN').proxy()
```

# Example

```python
from onlinesimru import Driver


def main():
    driver = Driver('YOUR_TOKEN').proxy()
    get = driver.get()
    print(get)

    state = driver.state()
    print(state)
    # or 
    state = driver.stateOne(tzid)
    print(state)

main()
```


## get [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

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

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get proxy list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $orderby   | no            | ASC or DESC |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeIp [[docs ru](https://onlinesim.ru/docs/api/ru#changeip)] [[docs en](https://onlinesim.ru/docs/api/en#changeip)]

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeType [[docs ru](https://onlinesim.ru/docs/api/ru#changetype)] [[docs en](https://onlinesim.ru/docs/api/en#changetype)]

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## setComment [[docs ru](https://onlinesim.ru/docs/api/ru#setcomment)] [[docs en](https://onlinesim.ru/docs/api/en#setcomment)]

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $comment   | no            | comment for proxy^ empty string for delete |