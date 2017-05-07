For validating credit cards numbers, one can use class ```ValiFieldCard```.

It will be checking if input:
- is parseable number
- passes Luhn algorithm test
- is among known card types

Known types are defaultly set as:
- MASTERCARD
- AMERICAN_EXPRESS
- VISA
- DISCOVER
- DINERS_CLUB
- JCB

It is possible to override the settings when installing the library:
```java
ValiFi.install(this, new ValiFi.Builder()
	.setKnownCardTypes(new ValiFiCardType("My custom card", "REGEX_FOR_VALIDATION"))
	.build()
);

```
