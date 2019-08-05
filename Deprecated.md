# API v1

The [single API v1 endpoint](https://haveibeenpwned.com/API/v1) was deprecated from 18 August 2019 as per [@troyhunt "Authentication and the Have I Been Pwned API" blog post](https://www.troyhunt.com/authentication-and-the-have-i-been-pwned-api/).

# API v2

All haveibeenpwned API v2 endpoints were deprecated from 18 August 2019 as per [@troyhunt "Authentication and the Have I Been Pwned API" blog post](https://www.troyhunt.com/authentication-and-the-have-i-been-pwned-api/) that integrate with [Maltego] entities and includes the following:

1. [All breaches for an account i.e. e-mail address and alias](https://haveibeenpwned.com/API/v2#BreachesForAccount), with and without the `truncateResponse` parameter.

1. [Getting all breached sites in the system](https://haveibeenpwned.com/API/v2#AllBreaches), with and without the `domain` parameter.

1. [Getting a single breached site](https://haveibeenpwned.com/API/v2#SingleBreach)

1. [Getting all pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount).

1. [Getting all data classes](https://haveibeenpwned.com/API/v2#AllDataClasses)

