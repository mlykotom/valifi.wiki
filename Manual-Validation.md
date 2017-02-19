If you want to manually validate your forms/fields, you can do it by setting up few simple things.

### Setting up that validations never occur automatically:

```java
ValiFi.install(this, 
	new ValiFi.Builder()
		.setErrorDelay(ValiFiErrorDelay.NEVER)
		.build()
);
```

### Checking if form/field is valid
```java
form.isValid() or field.isValid()
```

### Show/hide errors after clicking submit
```java
form.refreshError() or field.refreshError()
```
