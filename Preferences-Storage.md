##### Get Preferences Storage
Access this method from your activity / fragment
```java
PreferencesStorage pref = getDefaultPreferencesStorage();
```

##### Set Value
```java
pref.put("key_name", "any string value...");
pref.put("key_name", 1);
```

##### Get Value
```java
String stringValue = pref.get("key_name", String.class);
int integerValue = pref.get("key_name", Integer.class);
```

##### Remove Value
```java
pref.remove("key_name");
```