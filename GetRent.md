[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png "Workflow Diagram")

```python
from onlinesimru import Driver
driver = Driver('YOUR_TOKEN').rent()
```

# Example

```python
from onlinesimru import Driver


def main():
    driver = Driver('YOUR_TOKEN').rent()
    tariffs = driver.tariffs()
    print(tariffs)

    get = driver.get()
    print(get)

    state = driver.state()
    print(state)
    # or 
    state = driver.stateOne(tzid)
    print(state)
    ...
    close = driver.close(tzid)
    close(state)

main()
```

## get [[docs ru](https://onlinesim.ru/docs/api/ru/rent/getRentNum)] [[docs en](https://onlinesim.ru/docs/api/]/rent/getRentNum)]

Get new rent number

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $country      | 7             | country |
| $days         | 1             | count rent days |
| $extension   | false.         | auto extension |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru/rent/getRentState] [[docs en](https://onlinesim.ru/docs/api/en/rent/getRentState)]

Get numbers list

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru/rent/getRentState)] [[docs en](https://onlinesim.ru/docs/api/ru/rent/getRentState)]

Get selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## extend [[docs ru](https://onlinesim.ru/docs/api/ru/rent/extendRentState)] [[docs en](https://onlinesim.ru/docs/api/en/rent/extendRentState)]

Extend user number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $days   | 1            | days count |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru/rent/tariffsRent)] [[docs en](https://onlinesim.ru/docs/api/en/rent/tariffsRent)]

Rent tariffs

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru/rent/closeRentNum)] [[docs en](https://onlinesim.ru/docs/api/en/rent/closeRentNum)]

Close selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |