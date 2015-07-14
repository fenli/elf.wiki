Preferences Storage uses SharedPreferences to store the data into xml file. So, This feature is only a wrapper class make SharedPreferences easier to use. If you want to store any kind of Object, not just simple object (String, int, long, float, double), you can use [Session Storage](https://github.com/fenli/elf/wiki/Session-Storage).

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