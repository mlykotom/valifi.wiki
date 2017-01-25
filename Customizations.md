There are lots of ways how to tweak library to work your way!

## Predefined validators
### Base
* addVerifyFieldValidator
* addCustomValidator

### ValiFieldText
* addExactLengthValidator
* addMaxLengthValidator
* addMinLengthValidator
* addNotEmptyValidator
* addPaternValidator
* addRangeLengthValidator

(more coming in future versions 👍 )

## Own validators
If you want to use your custom validator, just create a field and add custom validator:

```java
public final ValiFieldText customField = new ValiFieldText();

customField.addCustomValidator(new ValiFieldBase.PropertyValidator<String>() {
	@Override
	public boolean isValid(@Nullable String value) {
	  // specify semantic for your validation
	  return false;
	}
});
```

## Own fields
If you want to use your custom validation across all application, just inherit base field and add your app logic.

```java
public class MyValiFieldCaptcha extends ValiFieldText {
	public MyValiFieldCaptcha() {
		super();
		addMyValidator();
	}


	public MyValiFieldCaptcha(String defaultValue) {
		super(defaultValue);
		addMyValidator();
	}


	private void addMyValidator() {
		addCustomValidator("Captcha must be correct", new PropertyValidator<String>() {
			@Override
			public boolean isValid(@Nullable String value) {
				// custom validation rule
				return "captcha".equals(value);
			}
		});
	}
}
```


