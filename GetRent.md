[[<< go back](https://github.com/s00d/onlinesim-python-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png "Workflow Diagram")

```python
from onlinesimru import UserService

client = UserService('YOUR_TOKEN')
rent = client.rent()
```

# Example

```python
from onlinesimru import UserService


def main():
    client = UserService('YOUR_TOKEN')
    rent = client.rent()

    tariffs = rent.get_tariffs()
    print(tariffs)

    get = rent_new_number()
    print(get)

    state = rent.get_numbers()
    print(state)
    # or 
    state = rent.get_number(tzid)
    print(state)
    ...
    close = rent.revoke_number(tzid)
    close(state)

main()
```

## rent_new_number [[docs ru](https://onlinesim.ru/docs/api/ru/rent/getRentNum)] [[docs en](https://onlinesim.ru/docs/api/]/rent/getRentNum)]

Get new rent number

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $country      | 7             | country |
| $days         | 1             | count rent days |
| $extension   | false.         | auto extension |

***

## get_numbers [[docs ru](https://onlinesim.ru/docs/api/ru/rent/getRentState] [[docs en](https://onlinesim.ru/docs/api/en/rent/getRentState)]

Get numbers list

***

## get_number [[docs ru](https://onlinesim.ru/docs/api/ru/rent/getRentState)] [[docs en](https://onlinesim.ru/docs/api/ru/rent/getRentState)]

Get selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## extend_number_rental [[docs ru](https://onlinesim.ru/docs/api/ru/rent/extendRentState)] [[docs en](https://onlinesim.ru/docs/api/en/rent/extendRentState)]

Extend user number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $days   | 1            | days count |

***

## rent_new_number [[docs ru](https://onlinesim.ru/docs/api/ru/rent/tariffsRent)] [[docs en](https://onlinesim.ru/docs/api/en/rent/tariffsRent)]

Rent tariffs

***

## revoke_number [[docs ru](https://onlinesim.ru/docs/api/ru/rent/closeRentNum)] [[docs en](https://onlinesim.ru/docs/api/en/rent/closeRentNum)]

Close selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |