# Maltego Transform
## Supported haveibeenpwned APIv2 Endpoints
All haveibeenpwned APIv2 endpoints are supported that are applicable to Maltego Entities and includes the following:

1. [All breaches for an account i.e. e-mail and alias](https://haveibeenpwned.com/API/v2#BreachesForAccount)

1. [A single breached site](https://haveibeenpwned.com/API/v2#SingleBreach)

1. [All pastes for an e-mail](https://haveibeenpwned.com/API/v2#PastesForAccount)

## Maltego Configuration
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-haveibeenpwned.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-haveibeenpwned/master/Maltego-Configuration-haveibeenpwned.mtz).

### Maltego Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/haveibeenpwned`](https://cetas.paterva.com/TDS/runner/showseed/haveibeenpwned).

This Seed is shared with other Maltego CE end users.

### Maltego Transforms
All haveibeenpwned APIv2 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_Alias_" `maltego.Alias` To [`Breaches for Account`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Breaches for Account`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_Alias_" `maltego.EmailAddress` To [`Breaches for Account`](https://haveibeenpwned.com/API/v2#BreachesForAccount)
1. From "_Domain_" `maltego.Domain` To [`Breached`](https://haveibeenpwned.com/API/v2#SingleBreach)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Pastes`](https://haveibeenpwned.com/API/v2#PastesForAccount)

#### Maltego Entity Display Information
[`haveibeenpwned Deep Links`](https://haveibeenpwned.com/FAQs) are inserted into each "_E-mail Address_" and "_Alias_" entity.

[`haveibeenpwned Pwned Websites`](https://haveibeenpwned.com/PwnedWebsites) are inserted into each "_Domain_" entity.

### Maltego Transform Set
The Maltego Transforms for haveibeenpwned belong to the `haveibeenpwned` Transform Set.  This Transform Set allows concurrent execution of the `Breached [E-mail] Account` and `Pastes` Maltego Transforms.

### Maltego Machines
There are two Maltego Machines labelled `haveibeenpwned` and the difference is their Maltego Input Entity i.e. "_Alias_" `maltego.Alias` and "_E-mail Address_" `maltego.EmailAddress`.
  
# Recommended Workflow
1. Select all "_Alias_" `maltego.Alias` Maltego Entities and execute the `Breached Account` Maltego Transform.
1. Select all "_E-mail Address_" `maltego.EmailAddress` Maltego Entities and execute the `Breached` Maltego Transform Set.
1. Select all "_Domain_" `maltego.Domain` Maltego Entities and execute the `Breaches` Maltego Transform.

The `haveibeenpwned` Maltego Machines adhere to the above. 