# Decimal

A decimal field stores a decimal number (`decimal`). Back to [Field Types](Field-Types).

It has the same options as [Integer](Field-Types/Integer), with `decimal` values:

| Method           | Meaning                                                                      |
| ---------------- | ---------------------------------------------------------------------------- |
| `Default(value)` | The starting value.                                                          |
| `Min(value)`     | The smallest allowed value.                                                  |
| `Max(value)`     | The largest allowed value.                                                   |
| `Step(value)`    | The distance between valid values. Greater than 0.                           |
| `NoSlider()`     | Shows a number box instead of a slider. It changes only how the field looks. |

Write decimal values with the `m` suffix (`0.1m`).

```csharp
ConfigDefinition definition = ConfigBuilder
    .Create("anna", "volumes")
    .Decimal("volume", f => f.Label("Volume").Min(0).Max(1).Step(0.1m).Default(0.5m))
    .Decimal("factor", f => f.Label("Factor").NoSlider().Optional())
    .Build();
```
