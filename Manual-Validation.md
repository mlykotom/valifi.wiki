If you want to manually validate your forms/fields, you can do it by setting up few simple things.

### 1) Setting up that validations never occur automatically:

```java
ValiFi.install(this, 
	new ValiFi.Builder()
		.setErrorDelay(ValiFiErrorDelay.NEVER)
		.build()
);
```

### 2a) Checking if form/field is valid
```java
form.isValid() or field.isValid()
```

### 2b) Show/hide errors after clicking submit
```java
form.refreshError() or field.refreshError()
```
Validation is checked automatically (so method ``` isValid() ``` will be always updated) but errors won't be shown unless called ``` refreshError() ```.

