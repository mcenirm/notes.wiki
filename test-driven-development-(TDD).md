
## types of test doubles

| name | state | behavior | comments |
| -- | -- | -- | -- |
| dummy | no | no | satisfy type or parameter list |
| fake | maybe | yes | narrow or limited behavior |
| stub | no | yes | bespoke for test |
| spy | yes | yes | tracks calls to spy, usually limited (eg, counts or sequences) |
| mock | maybe? | yes | verify contract |

[The Difference Between Mocks and Stubs](https://www.martinfowler.com/articles/mocksArentStubs.html#TheDifferenceBetweenMocksAndStubs)
