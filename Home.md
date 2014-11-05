# Maltego Transform
## Supported haveibeenpwned APIv2 Endpoints
All haveibeenpwned APIv2 endpoints are supported that are applicable to the Maltego Entities and include the following:

1. [Getting all breaches for an account](https://haveibeenpwned.com/API/v2#BreachesForAccount)

1. [Getting a single breached site](https://haveibeenpwned.com/API/v2#SingleBreach)

1. [Getting all pastes for an account](https://haveibeenpwned.com/API/v2#PastesForAccount)

## Maltego Transform Set
The Maltego Transforms for haveibeenpwned belong to the `Breached` Transform Set.  This Transform Set allows concurrent execution of the `Breached Account` and `Pastes` Maltego Transforms.
# Recommended Workflow
1. Select all "_Alias_" `maltego.Alias` Maltego Entities and execute the `Breached Account` Maltego Transform.
1. Select all "_E-mail Address_" `maltego.EmailAddress` Maltego Entities and execute the `Breached` Maltego Transform Set.
1. Select all "_Domain_" `maltego.Domain` Maltego Entities and execute the `Breaches` Maltego Transform. 