# Understanding the Ohm's law

The Ohm's law is one of the most fundamental law of electricity, it allows to calculate many things in a circuit by using other kwown values.

| Identifier | Name       | Unit       |
|------------|------------|------------|
| `U`        | Tension    | Volt (V)   |
| `I`        | Intensity  | Ampere (A) |
| `R`        | Resistance | Ohm (Ω)    |
| `U`        | Power      | Watt (W)   |

## The Ohm's law

First things first, this is the Ohm law to calculate the tension:

```
U = R x I
```

That means that the `tension` (in Volts) is equal to the `resistance` (in Ohms) multiplied by the `intensity` (in Amperes), so we can deduce:

```
I = U / R
```

`intensity` (in Amperes) is equal to `tension` (in Volts) divided by `resistance` (in Ohms), ans so:

```
R = U / I
```

`resistance` (in Ohms) is equal to `tension` (in Volts) divided by `intensity` (in Amperes)

So if we know 2 of the 3 values, we can easily calculate the third.

## Power calculation

The law:

```
P = U x I
```

That means that the `power` (in Watts) is equal to the `tension` (in Volts) multiplied by the `intensity` (in Amperes), so we can deduce:

```
I = U / P
```

`intensity` (in Amperes) is equal to `tension` (in Volts) divided by `power` (in Watts), ans so:

```
U = I / P
```

`tension` (in Volts) is equal to `intensity` (in Amperes) divided by `power` (in Watts).

As we can calculate U or I if we know the other one and the resistance, we just have to replace it by the Ohm's law, like:

```
P = (R x I) x I

P = U x (U / R)
```

## Conclusion

If we know 2 of the 4 values, we can calculate the 2 others.

that's it ! 🎉 