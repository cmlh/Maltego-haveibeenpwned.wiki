# Maltego Integration
# "Have I Been Pwned?"
## Supported API Endpoints
### "Have I Been Pwned?"
#### API v1

##### Deprecated

The [single API v1 endpoint](https://haveibeenpwned.com/API/v1) is deprecated from 18 August 2019 as per ["Authentication and the Have I Been Pwned API" blog post](https://www.troyhunt.com/authentication-and-the-have-i-been-pwned-api/):

#### API v2

All haveibeenpwned API v2 endpoints are supported that integrate with [Maltego] entities and includes the following:

1. ~[All breaches for an account i.e. e-mail address and alias](https://haveibeenpwned.com/API/v2#BreachesForAccount), with and without the `truncateResponse` parameter.~

1. [Getting all breached sites in the system](https://haveibeenpwned.com/API/v2#AllBreaches), with and without the `domain` parameter.

1. [Getting a single breached site](https://haveibeenpwned.com/API/v2#SingleBreach)

1. ~[Getting all pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount).~

1. [Getting all data classes](https://haveibeenpwned.com/API/v2#AllDataClasses)

##### Rate Limit

The [rate limit](https://haveibeenpwned.com/API/v2#RateLimiting) of the following of haveibeenpwned API v2 endpoints are supported:

1. [All breaches for an account](https://haveibeenpwned.com/API/v2#BreachesForAccount) i.e. e-mail address and alias.

1. [All pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount)

There is **no** rate limit to the [Getting all breached sites in the system](https://haveibeenpwned.com/API/v2#AllBreaches) ~and [v1](https://haveibeenpwned.com/API/v1)~ API endpoint.

##### Deprecated

The following of haveibeenpwned API v2 endpoints are deprecated from 18 August 2019 as per ["Authentication and the Have I Been Pwned API" blog post](https://www.troyhunt.com/authentication-and-the-have-i-been-pwned-api/):

1. [All breaches for an account](https://haveibeenpwned.com/API/v2#BreachesForAccount) i.e. e-mail address and alias.

1. [All pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount)

#### API v3

All haveibeenpwned API v3 endpoints are supported that integrate with [Maltego] entities and includes the following:

1. [All breaches for an account i.e. e-mail address and alias](https://haveibeenpwned.com/API/v2#BreachesForAccount), with and without the `truncateResponse` parameter.

1. [Getting all breached sites in the system](https://haveibeenpwned.com/API/v2#AllBreaches), with and without the `domain` parameter.

1. [Getting a single breached site](https://haveibeenpwned.com/API/v2#SingleBreach)

1. [Getting all pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount).

1. [Getting all data classes](https://haveibeenpwned.com/API/v2#AllDataClasses)

##### Rate Limit

The [rate limit](https://haveibeenpwned.com/API/v3#RateLimiting) of the following of haveibeenpwned API v3 endpoints are supported:

1. [All breaches for an account](https://haveibeenpwned.com/API/v2#BreachesForAccount) i.e. e-mail address and alias.

1. [All pastes for an e-mail address](https://haveibeenpwned.com/API/v2#PastesForAccount)

### "Pwned Passwords"
#### ~API v1~
~The [single API v1 endpoint](https://web.archive.org/web/20180217182214/https://haveibeenpwned.com/API/v2#PwnedPasswords) was deprecated on **1 June 2018** as per [@cmlh comment to the Blog Post by @troyhunt]( https://www.troyhunt.com/enhancing-pwned-passwords-privacy-by-exclusively-supporting-anonymity/#comment-3886783676)~
#### API v2
The [Searching by Range v2](https://haveibeenpwned.com/API/v2#SearchingPwnedPasswordsByRange) API v2 endpoint is supported.

~The [Searching by Password v2](https://web.archive.org/web/20180526073019/https://haveibeenpwned.com/API/v2#SearchingPwnedPasswordsByPassword) was deprecated for [Searching by Range](https://haveibeenpwned.com/API/v2#SearchingPwnedPasswordsByRange) on **1 June 2018** as per this [Blog Post](https://www.troyhunt.com/enhancing-pwned-passwords-privacy-by-exclusively-supporting-anonymity/) and [prior Tweet](https://twitter.com/troyhunt/status/969009101232472064) by @troyhunt.~
#### API v3
The [Searching by Range v3](https://haveibeenpwned.com/API/v2#SearchingPwnedPasswordsByRange) API v3 endpoint is supported.



##### Rate Limit

~The [rate limit](https://www.troyhunt.com/ive-just-launched-pwned-passwords-version-2/) of Pwned Passwords v1 endpoints is supported.~

There is **no** [rate limit](https://www.troyhunt.com/ive-just-launched-pwned-passwords-version-2/) for the API v2 and [API] v3 endpoints.


## HTTP Status Code 
### API v1
The following HTTP Status Codes of [API v1](https://haveibeenpwned.com/API/v1) are supported:
- `400 "Bad Request"` i.e. the e-mail address does not conform to RFC 822.
- `404 "Not Found"` i.e. the e-mail address has not been breached.
### API v2
The following [HTTP Status Codes](https://haveibeenpwned.com/API/v2#ResponseCodes) of API v2 are supported:
- `400 "Bad Request"` i.e. the e-mail address does not conform to RFC 822.
- `403 "Forbidden"` i.e. no [user agent](https://haveibeenpwned.com/API/v2#UserAgent) header was specified in the request to the "Have I been pwned?" API.
- `404 "Not Found"` i.e. the e-mail address or alias has not been breached or [the e-mail address is not] listed in a Paste.
- `429 "Too Many Requests"` i.e. the [rate limit](https://haveibeenpwned.com/API/v2#RateLimiting) of the "Have I been pwned?" API has been exceeded.
- `503 "Service Unavailable"` i.e. the [rate limit](https://haveibeenpwned.com/API/v2#RateLimiting) continues to be exceed ed over a period of time.

### API v3
The following [HTTP Status Codes](https://haveibeenpwned.com/API/v3#ResponseCodes) of API v3 are supported:
- `400 "Bad Request"` i.e. the e-mail address does not conform to RFC 822.
- `403 "Forbidden"` i.e. no [user agent](https://haveibeenpwned.com/API/v3#UserAgent) header was specified in the request to the "Have I been pwned?" API.
- `404 "Not Found"` i.e. the e-mail address or alias has not been breached or [the e-mail address is not] listed in a Paste.
- `429 "Too Many Requests"` i.e. the [rate limit](https://haveibeenpwned.com/API/v2#RateLimiting) of the "Have I been pwned?" API has been exceeded.


## Acceptable Use

It is possible to violate the "_Querying the data for purposes that are intended to cause harm to the victims of data breaches_" of the [Acceptable Use](https://haveibeenpwned.com/API/v2#AcceptableUse) policy.

@troyhunt can be reached for clarification at https://www.troyhunt.com/contact/


### License

The [Creative Commons Attribution 4.0 International License of haveibeenpwned](https://haveibeenpwned.com/API/v2#License) is supported.

# Maltego
## Installation

The **[Maltego Transform Hub](https://github.com/cmlh/Maltego-haveibeenpwned/wiki/Maltego-Integration#maltego-transform-hub) is the preferred installation method** for end users with Maltego clients from [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html) and onwards, including the "CE" (Community Edition), "Classic" and "XL" of ["m4"](http://maltego.blogspot.com/2016/05/maltego-4-its-finally-time.html).

The [Maltego Transform Hub](https://github.com/cmlh/Maltego-haveibeenpwned/wiki/Maltego-Integration#maltego-transform-hub) **does not install** [`Maltego-Configuration-HIBP.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/master/Maltego-Configuration/Maltego-Configuration-HIBP.mtz) and consequently this has to be [manually imported into Maltego](https://docs.paterva.com/en/user-guide/ribbon-menu/import-export-tab/#import-config).

End users with Maltego clients prior to the [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html), i.e. v3.3 "Radium", v3.4 "Tungsten" and v.3.5 "Carbon" are **no longer supported** due to the rotation of the X.509 Certificate in these versions [of the Maltego clients].
 
### Maltego Transform Hub
The haveibeenpwned Maltego integration can be installed with the Maltego Transform Hub by dragging the mouse over and then clicking the _"Install"_ button as per the following screenshot of the Maltego Client User Interface (UI):

![m4 Transform Hub](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/gh-pages/images/m4-haveibeenpwned-Transform_Hub-Select-Install.png) 

### Maltego Configuration Files
The Maltego Configuration Files are available on GitHub as [`Maltego-Configuration-haveibeenpwned.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/master/Maltego-Configuration/Maltego-Configuration-haveibeenpwned.mtz) and [`Maltego-Configuration-HIBP.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/master/Maltego-Configuration/Maltego-Configuration-HIBP.mtz)

## Maltego Configuration

### Entities
#### Custom Entities
The "_Link Analysis_" `cmlh.linkAnalysis` hidden entity is added to support the `Not Found`, `Verified Breach`, [DataClasses](https://haveibeenpwned.com/API/v2#AllDataClasses) et al flags.

The "_Error_" `cmlh.error` hidden entity is added to support error messages from [@haveibeenpwned API](https://haveibeenpwned.com/API/).

The "_Breach_" `haveibeenpwned.breach` entity is added to support the [@haveibeenpwned API v1](https://haveibeenpwned.com/API/v1) and the "Name" of the breach for ["Getting a single breached site"](https://haveibeenpwned.com/API/v2#SingleBreach).

~The "_Password_" `haveibeenpwned.Password` entity is added to support the [@haveibeenpwned API v2](https://haveibeenpwned.com/API/v2#PwnedPasswords).~


### Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/haveibeenpwned`](https://cetas.paterva.com/TDS/runner/showseed/haveibeenpwned) and [`https://cetas.paterva.com/TDS/runner/showseed/HIBP`](https://cetas.paterva.com/TDS/runner/showseed/HIBP)

### Transforms
All haveibeenpwned API v2 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_E-mail Address_" `maltego.EmailAddress` To [`Breaches for Account v1`](https://haveibeenpwned.com/API/v1)
1. From "_Alias_" `maltego.Alias` To [`Breaches for Account v1`](https://haveibeenpwned.com/API/v1)
1. From "_Breach_" `haveibeenpwned.breach` To "_Domain_" `maltego.Domain`
1. From "_Alias_" `maltego.Alias` To [`Breaches for Account v2`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Breaches for Account v2`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Pastes v2`](https://haveibeenpwned.com/API/v2#PastesForAccount)
1. From "_Breach_" `breach.Name` [`Getting a single breached site v2`](https://haveibeenpwned.com/API/v2#SingleBreach)
1. From "_Domain_" `maltego.Domain` To [`Getting all breached sites in the system v2`](https://haveibeenpwned.com/API/v2#AllBreaches)
1. ~From "_Password_" `haveibeenpwned.Password` To [`Pwned Passwords`](https://haveibeenpwned.com/API/v2#PwnedPasswords)~
1. ~From "_SHA-1 Hash_" `maltego.Hash` To [`Pwned Passwords`](https://haveibeenpwned.com/API/v2#PwnedPasswords)~

### Transform Set
The Maltego Transforms for haveibeenpwned belong to the `Breached` Transform Set which features concurrent execution of the `Pastes` Maltego Transforms of the [@haveibeenpwned API v2 endpoint](https://haveibeenpwned.com/API/v2). `Breached [E-mail] Account` of the [@haveibeenpwned API v1](https://haveibeenpwned.com/API/v1) (if imported) and [@haveibeenpwned API v2](https://haveibeenpwned.com/API/v2) endpoints.

### Machines
There are two Maltego Machines labelled `haveibeenpwned` and the difference is their Maltego Input Entity i.e. "_Alias_" `maltego.Alias` and "_E-mail Address_" `maltego.EmailAddress` and either `v1` or `v2` of the @haveibeenpwned API 

![Start a Maltego Machine](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/gh-pages/images/m4-haveibeenpwned-Start_a_Machine.png)

![Maltego Machines Menu](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/gh-pages/images/m4-haveibeenpwned-Machines.png)

### User Interface (UI) Messages

#### All Maltego Transforms

_"@haveibeenpwned is licensed under Creative Commons Attribution 4.0 International"_

#### "All breaches for an account" Maltego Transform

"_[Int] breached accounts added to haveibeenpwned for [String]"_

#### "All pastes for an e-mail address" Maltego Transform

_"[Int] e-mail addresses extracted by @haveibeenpwned for [String]"_

### Display Information
[`haveibeenpwned Deep Links`](https://haveibeenpwned.com/FAQs) are inserted into each "_E-mail Address_" and "_Alias_" entity.

[`haveibeenpwned Pwned Websites`](https://haveibeenpwned.com/PwnedWebsites) are inserted into each "_Domain_" entity.

[`haveibeenpwned Creative Commons Attribution 4.0 International License`](https://haveibeenpwned.com/API/v2#License) is inserted to each returned Maltego Entity.

### Bookmarks

#### Errors
* ~~Orange~~ Purple - E-mail address not RFC 822 conformant
* ~~Orange~~ Purple - Exceeded Rate Limit of API
* ~~Orange~~ Purple - No `User-Agent` Request Header specified
* ~~Orange~~ Purple - Unicode Encoding Error

#### "Have I been pwned?"
* Red - Retired breach
* Red - Sensitive breach
* Red - Verified breach
* ~~Orange~~ Purple - No Domain for Breach [Name]
* Yellow - Fabricated breach
* Yellow - Spam list
* Yellow - Unverified breach
* ~Green - E-mail address not found in pastes~
* ~Green - No breach recorded~

### Links

#### "Have I been pwned?"
* Red - Retired breach
* Red - Sensitive breach
* Red - Verified breach
* Yellow - Fabricated breach
* Yellow - Spam list
* Yellow - Unverified breach
* ~Green - E-mail address not found in pastes~
* ~Green - No breach recorded~

## Recommended Workflow

### "Have I Been Pwned?"
The `haveibeenpwned` [Maltego Machines](https://github.com/cmlh/Maltego-haveibeenpwned/wiki/Maltego-Integration#maltego-machines) follow these approaches.

The **recommended workflow** is [API v2](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#api-v2) rather than [API v1](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#api-v1).

#### API v1
1. Select all "_E-mail Address_" `maltego.EmailAddress` Maltego Entities and execute the [`Breached E-mail v1`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Select all "_Alias_" `maltego.Alias` Maltego Entities and execute the [`Breached Alias v1`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.

#### API v2
1. Select all "_Alias_" `maltego.Alias` Maltego Entities and execute the [`Breached Alias v2`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Select all "_E-mail Address_" `maltego.EmailAddress` Maltego Entities and execute the [`Breached E-mail v2`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Select all "_E-mail Address_" `maltego.EmailAddress` Maltego Entities and execute the [`Pastes v2`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Select all "_Domain_" `maltego.Domain` Maltego Entities and execute the [`Getting all breached sites in the system v2`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Select all "_Breach_" `haveibeenpwned.breach` Maltego Entities and execute the [`Getting a single breached site v2 `](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Select The _Red_, ~_Green_~ and _Yellow_  Bookmarks.

The [`Convert Breach to Domain v2`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform is not executed above as the `Domain` is already returned by the [`Getting all breached sites in the system v2`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.

### "Pwned Passwords"

For both API v1 and API v2 The [`hashed password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform is not executed as the `Hash` is already returned by the [`[cleartext] password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) related Maltego Transform.

The **recommended workflow** is [API v2](https://github.com/cmlh/Maltego-haveibeenpwned/wiki/Home/_edit#api-v2-1) rather than [API v1](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#api-v1-1).

#### API v1
1. ~Select all "_Hash_" `maltego.Hash` Maltego Entities and execute the [`v1 Is hashed password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.~
1. ~Select all "_Password_" `haveibeenpwned.Password` Maltego Entities and execute the [`v1 Is password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.~
#### API v2
1. ~Select all "_Hash_" `maltego.Hash` Maltego Entities and execute the [`v2 Is hashed password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.~
1. ~Select all "_Password_" `haveibeenpwned.Password` Maltego Entities and execute the [`v2 Is password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.~
1. ~Select all "_Hash_" `maltego.Hash` Maltego Entities and execute the [`v2 Is hashed password pwned?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.~
1. Select all "_Hash_" `maltego.Hash` Maltego Entities and execute the [`v2 What is the k-anonymity of SHA-1 Hash?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Click the ["_Ball size by Weight_"](https://www.paterva.com/web7/docs/userguides/user_guide.php#views)
![Ball size by Weight](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/gh-pages/images/m4-Ball_Size_by_Weight.png)  
#### API v3
1. Select all "_Hash_" `maltego.Hash` Maltego Entities and execute the [`v3 What is the k-anonymity of SHA-1 Hash?`](https://github.com/cmlh/Maltego-haveibeenpwned/wiki#transforms) Maltego Transform.
1. Click the ["_Ball size by Weight_"](https://www.paterva.com/web7/docs/userguides/user_guide.php#views)
![Ball size by Weight](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/gh-pages/images/m4-Ball_Size_by_Weight.png) 

## Example Graphs
The [`Maltego-Graphs` directory](https://github.com/cmlh/Maltego-haveibeenpwned/tree/master/Maltego-Graphs) contains the following:
- Historical test data from the [@haveibeenpwned API v1](https://haveibeenpwned.com/API/v1) and [v2](https://haveibeenpwned.com/API/v2) web pages.
- All `Breach` entities at the time that represent the [_Pwned Websites_ web page on @haveibeenpwned](https://haveibeenpwned.com/PwnedWebsites)

~~Both~~ the newer m4 `mtgx` ~~and older 3 `mtgl`~~ file formats are supported.

## Uptime Status
The uptime status web page has been published at https://stats.uptimerobot.com/GMwJ3hYMY