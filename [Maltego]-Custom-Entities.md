# Custom Entities

## API v2

### hibp.v2.Password
The `hibp.v2.Password` entity represents a plaintext password submitted to ["_Pwned Passwords_"](https://haveibeenpwned.com/api/v2/#PwnedPasswords).

This design pattern is based on the expectation that end users will attempt to submit a value which is not related to a password, such as the value of all selected [`maltego.Phrase`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) entities on their [Maltego] graph.

The `hibp.v2.Password` entity inherits from the [`maltego.Hash`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) parent entity.  However, the "_Password_" rather than the inherited "_Hash_" [Entity] Value, is configured within the `Display Settings` Tab 

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Password_ | _Password_ | `hibp.v2.Password` | `maltego.Hash` | `Technology` -> `Password` |

| Category |
| --- |
| _Have I Been Pwned?_ |

| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `password` | `String` | `Checked`  | `Unchecked` | _Password_ | _Plaintext Password_ | _Password_ | _Password_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Passwords_     | `Checked`  |

### hibp.v2.Breach
The `hibp.v2.Breach` entity represents the ["_name of a breached site_"](https://haveibeenpwned.com/api/v2/#SingleBreach).

The `hibp.v2.Breach` entity inherits from the [`maltego.Domain`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) parent entity.  However, the "_Site_" rather than the inherited "_Domain Name_" [Entity] Value, is configured within the `Display Settings` Tab 

| Display Name  | Short Description | Unique type name | Inheritance | Icons |
| --- | --- | --- | --- | --- |
| _Breach_ | _Breached Site_ | `hibp.v2.breach` | `maltego.Domain` | `Technology` -> `Organization` |

| Category |
| --- |
| _Have I Been Pwned?_ |

| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `Breach` | `String` | `Checked`  | `Unchecked` | _Breach_ | _Breached Site_ | _Adobe_ | _Adobe_ |

| Plural Display Name | Palette item |
| --- | --- |
| _Breaches_     | `Unchecked`  |

## API v1
### hibp.v1.PwnedWebsite
The `hibp.v1.PwnedWebsite` entity represents the ["_Pwned Website_"](https://haveibeenpwned.com/API/v1).

| Display Name  | Short Description | Unique type name | Inheritance | Icons |
| --- | --- | --- | --- | --- |
| _Breach_ | _Pwned Website_ | `hibp.v2.PwnedWebsite` | None | `Technology` -> `WebDir` |

| Category |
| --- |
| _Have I Been Pwned?_ |

 
The "_Link Analysis_" `cmlh.linkAnalysis` hidden entity is added to support the `Not Found`, `Verified Breach`, [DataClasses](https://haveibeenpwned.com/API/v2#AllDataClasses) et al flags.

The "_Error_" `cmlh.error` hidden entity is added to support error messages from [@haveibeenpwned API](https://haveibeenpwned.com/API/).
