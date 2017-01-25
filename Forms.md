Tired of needing to validate all fields separately?

##Just use form!

```java
// init of fields
public final ValiFiForm form = new ValiFiForm(email, username, password, password2, phone);
```

And then instead of checking fields, just check form
```xml
<Button
	android:enabled="@{viewModel.form.isValid}"
	android:text="Submit" />
```