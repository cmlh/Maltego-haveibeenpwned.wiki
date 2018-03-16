# Custom Entities

The "_Node_" `cmlh.Node` hidden entity is added to support the `Not Found`, `Verified Breach`, [DataClasses](https://haveibeenpwned.com/API/v2#AllDataClasses) et al flags.

The "_Error_" `cmlh.Error` hidden entity is added to support error messages from [@haveibeenpwned API](https://haveibeenpwned.com/API/).

## "Pwned Password"

### haveibeenpwned.Password
The haveibeenpwned.Password` entity represents a plaintext password submitted to ["_Pwned Passwords_"](https://haveibeenpwned.com/api/v2/#PwnedPasswords).

This entity may be renamed as `pwnedpassword.password` in the future.

This design pattern is based on the expectation that end users will attempt to submit a value which is not related to a password, such as the value of all selected [`maltego.Phrase`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) entities on their [Maltego] graph.

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Password_ | _Password_ | `haveibeenpwned.Password` | `maltego.Hash` | `Technology` -> `Password` |

| Category |
| --- |
| _Penetration Testing_ |

| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `password` | `String` | `Checked`  | `Unchecked` | _Password_ | _Plaintext Password_ | _p@55w0rd_ | _p@55w0rd_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Passwords_     | `Checked`  |

### haveibeenpwned.Hash
The `haveibeenpwned.Hash` entity represents the SHA-1 Hash submitted to [_"Pwned Passwords" "Searching by password"_](https://haveibeenpwned.com/api/v2/#SearchingPwnedPasswordsByPassword) and the first five character of the SHA-1 Hash [_"Pwned Passwords" "Searching by range"_](https://haveibeenpwned.com/api/v2/#SearchingPwnedPasswordsByRange).

This entity may be renamed as `pwnedpassword.Hash` in the future.

The `haveibeenpwned.Hash entity inherits from the [`maltego.Hash`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) parent entity.

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Password_ | _Password_ | `haveibeenpwned.Hash` | `maltego.Hash` | `Technology` -> `Password` |

| Category |
| --- |
| _Penetration Testing_ |

| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `Range` | `String` | `Checked`  | `Unchecked` | _Range_ | _First 5 character of SHA-1 Hash_ | _21BD1_ | _21BD1_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Hashes_     | `Checked`  |

### haveibeenwpwned.Breach
The `haveibeenwpwned.Breach` entity represents the ["_name of a breached site_"](https://haveibeenpwned.com/api/v2/#SingleBreach).

This entity may be renamed`hibp.v2.Breach` in the future.

The `haveibeenpwned.Breach` entity inherits from the [`maltego.Domain`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) parent entity.  ~However, the "_Site_" rather than the inherited "_Domain Name_" [Entity] Value, is configured within the `Display Settings` Tab~ 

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
| _Breach_ | _Pwned Website_ | `hibp.v`1.PwnedWebsite` | None | `Technology` -> `WebDir` |~

| Category |
| --- |
| _Have I Been Pwned?_ |~