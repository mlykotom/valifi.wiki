For number validation, one can use abstract class ```ValiFieldNumber<Type>``` which will force to implement ```parse(String value)``` method for getting number from string.

Defaultly implemented classes are Long, Integer, and Double.
This field adds possibility of adding number validators:
```java
final long requiredMinNumber = 13;
numLong.addNumberValidator("This number must be greater than 13", new ValiFieldNumber.NumberValidator<Long>() {
	@Override
	public boolean isValid(@NonNull Long value) {
		return value > requiredMinNumber;
	}
});
```
And if input is not parseable then it will set as invalid without the need of specifying the parser. 