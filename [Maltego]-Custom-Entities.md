# Custom Entities

The "_Node_" `cmlh.Node` hidden entity is added to support the `Not Found`, `Verified Breach`, [DataClasses](https://haveibeenpwned.com/API/v2#AllDataClasses) et al flags.

The "_Error_" `cmlh.Error` hidden entity is added to support error messages from [@haveibeenpwned API](https://haveibeenpwned.com/API/).

### haveibeenwpwned.Breach
The `haveibeenwpwned.Breach` entity represents the ["_name of a breached site_"](https://haveibeenpwned.com/api/v2/#SingleBreach).

| Display Name  | Short Description | Unique type name | Inheritance | Icons |
| --- | --- | --- | --- | --- |
| _Breach_ | _Breached Site_ | `hibp.v2.breach` | `maltego.Domain` | `Technology` -> `Organization` |

| Category |
| --- |
| _Penetration Testing_ |

| Name | Type | Required | Read Only | Display Name  | Description | Default Value | Sample Value|
| --- | --- | ---- | --- | --- | --- | --- | --- |
| `Breach` | `String` | `Checked`  | `Unchecked` | _Breach_ | _Breached Site_ | _Adobe_ | _Adobe_ |

| Plural Display Name | Palette item |
| --- | --- |
| _Breaches_     | `Unchecked`  |
