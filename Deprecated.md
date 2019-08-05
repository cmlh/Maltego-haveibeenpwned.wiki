# "Have I Been Pwned?"

## API v1

The [single API v1 endpoint](https://haveibeenpwned.com/API/v1) was deprecated from 18 August 2019 as per [@troyhunt "Authentication and the Have I Been Pwned API" blog post](https://www.troyhunt.com/authentication-and-the-have-i-been-pwned-api/).

### HTTP Status Codes

The following [HTTP Status Codes](https://haveibeenpwned.com/API/v1) of API v1 are deprecated:
- `400 "Bad Request"` i.e. the e-mail address does not conform to RFC 822.
- `404 "Not Found"` i.e. the e-mail address has not been breached.

## API v2

All haveibeenpwned API v2 endpoints were deprecated from 18 August 2019 as per [@troyhunt "Authentication and the Have I Been Pwned API" blog post](https://www.troyhunt.com/authentication-and-the-have-i-been-pwned-api/) that integrate with [Maltego] entities and includes the following:

1. [All breaches for an account i.e. e-mail address and alias](https://haveibeenpwned.com/API/v2#BreachesForAccount), with and without the `truncateResponse` parameter.

1. [Getting all breached sites in the system](https://haveibeenpwned.com/API/v2#AllBreaches), with and without the `domain` parameter.

1. [Getting a single breached site](https://haveibeenpwned.com/API/v2#SingleBreach)

1. [Getting all pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount).

1. [Getting all data classes](https://haveibeenpwned.com/API/v2#AllDataClasses)

### HTTP Status Codes

The following [HTTP Status Codes](https://haveibeenpwned.com/API/v2#ResponseCodes) of API v2 are deprecated:
- `400 "Bad Request"` i.e. the e-mail address does not conform to RFC 822.
- `403 "Forbidden"` i.e. no [user agent](https://haveibeenpwned.com/API/v2#UserAgent) header was specified in the request to the "Have I been pwned?" API.
- `404 "Not Found"` i.e. the e-mail address or alias has not been breached or [the e-mail address is not] listed in a Paste.
- `429 "Too Many Requests"` i.e. the [rate limit](https://haveibeenpwned.com/API/v2#RateLimiting) of the "Have I been pwned?" API has been exceeded.
- `503 "Service Unavailable"` i.e. the [rate limit](https://haveibeenpwned.com/API/v2#RateLimiting) continues to be exceed ed over a period of time.

# Pwned Passwords

## API v1

The [single API v1 endpoint](https://web.archive.org/web/20180217182214/https://haveibeenpwned.com/API/v2#PwnedPasswords) was deprecated on 1 June 2018 as per [@cmlh comment to the Blog Post by @troyhunt]( https://www.troyhunt.com/enhancing-pwned-passwords-privacy-by-exclusively-supporting-anonymity/#comment-3886783676)

## API v2

The [Searching by Password v2](https://web.archive.org/web/20180526073019/https://haveibeenpwned.com/API/v2#SearchingPwnedPasswordsByPassword) was deprecated for [Searching by Range](https://haveibeenpwned.com/API/v2#SearchingPwnedPasswordsByRange) on 1 June 2018 as per this [Blog Post](https://www.troyhunt.com/enhancing-pwned-passwords-privacy-by-exclusively-supporting-anonymity/) and [prior Tweet](https://twitter.com/troyhunt/status/969009101232472064) by @troyhunt.

## Pwned Passwords List

`Version 1` through `Version 4` of [Pwned Passwords List](https://haveibeenpwned.com/Passwords) have been deprecated.

# Maltego

## Transforms

The following haveibeenpwned API v1 and [API] v2 endpoints that are applicable to Maltego Entities are deprecated and include the following:

1. From "_E-mail Address_" `maltego.EmailAddress` To [`Breaches for Account v1`](https://haveibeenpwned.com/API/v1)
1. From "_Alias_" `maltego.Alias` To [`Breaches for Account v1`](https://haveibeenpwned.com/API/v1)
1. From "_Breach_" `haveibeenpwned.breach` To "_Domain_" `maltego.Domain`
1. From "_Alias_" `maltego.Alias` To [`Breaches for Account v2`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Breaches for Account v2`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Pastes v2`](https://haveibeenpwned.com/API/v2#PastesForAccount)
1. From "_Breach_" `breach.Name` [`Getting a single breached site v2`](https://haveibeenpwned.com/API/v2#SingleBreach)
1. From "_Domain_" `maltego.Domain` To [`Getting all breached sites in the system v2`](https://haveibeenpwned.com/API/v2#AllBreaches)
1. From "_Password_" `haveibeenpwned.Password` To [`Pwned Passwords`](https://haveibeenpwned.com/API/v2#PwnedPasswords)
1. From "_SHA-1 Hash_" `maltego.Hash` To [`Pwned Passwords`](https://haveibeenpwned.com/API/v2#PwnedPasswords)

## Transform Set

The Maltego Transforms for haveibeenpwned belong to the `Breached` Transform Set which features concurrent execution of the `Pastes` Maltego Transforms of the [@haveibeenpwned API v2 endpoint](https://haveibeenpwned.com/API/v2). `Breached [E-mail] Account` of the [@haveibeenpwned API v1](https://haveibeenpwned.com/API/v1) (if imported) and [@haveibeenpwned API v2](https://haveibeenpwned.com/API/v2) endpoints.

## Machines

The two Maltego Machines labelled `haveibeenpwned` and the difference is their Maltego Input Entity i.e. "_Alias_" `maltego.Alias` and "_E-mail Address_" `maltego.EmailAddress` and either `v1` or `v2` of the @haveibeenpwned API are deprecated.