It's obvious that you may want to use different error resources than defaults or even that you want to validate known fields differently.

Library provides simple configuration in your application class.

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
      ValiFi.install(this, 
        new ValiFi.Builder()
            .setErrorResource(ValiFi.Builder.ERROR_RES_EMAIL, R.string.my_custom_email_error)
            .setPattern(ValiFi.Builder.PATTERN_EMAIL, Patterns.EMAIL_ADDRESS)
            .setErrorDelay(1000)
            .build()
      );
    }
}
```