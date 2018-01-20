### Globally (for whole app)
```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
	ValiFi.install(this, 
		new ValiFi.Builder()
			.setErrorDelay(1000) // possibility of .setErrorDelay(ValiFiErrorDelay.NEVER)
			.setErrorResource(ValiFi.Builder.ERROR_RES_EMAIL, R.string.my_custom_email_error)
			.setPattern(ValiFi.Builder.PATTERN_EMAIL, Patterns.EMAIL_ADDRESS)
			.build()
	);
    }
}
```



### Locally (for specified field)

```java
public final ValiFieldEmail email = new ValiFieldEmail("default nullable value", "Custom error message");
```

### Specify your field by adding validators
```java
public final ValiFieldText fieldWithDifferentValidations = new ValiFieldText();

fieldWithDifferentValidations
	.addRangeLengthValidator(3, 10)
	.setEmptyAllowed(true)
	.addPatternValidator("pattern not valid", Patterns.IP_ADDRESS)
	.addCustomValidator("custom not valid", new ValiFieldBase.PropertyValidator<String>() {
		@Override
		public boolean isValid(@Nullable String value) {
			return whenThisIsValid;
		}
	});

```