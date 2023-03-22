## Positives

| Target | Expected Result |
| ------ | --------------- |
| `1458062906000` | `2016-02-15 11:28:26 GMT-06:00` |
|                 | `2016-02-15 17:28:26 GMT` |
| `1458062906` | `2016-02-15 11:28:26 GMT-06:00` |
|              | `2016-02-15 17:28:26 GMT` |


## Negatives

| Target | Expected Result |
| ------ | --------------- |
| `111111111` | 9 Digits |
| `11111111111` | 11 Digits |
| `111111111111` | 12 Digits |
| `11111111111111` | 14 Digits |
| `11111a1111` | 10 Digits but non-numeric |
| `111111a111111` | 13 Digits but non-numeric |

