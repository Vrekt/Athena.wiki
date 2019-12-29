To create new instances of `Athena` you must build them, which requires authenticating with the epic games API.

Here is an example;
```java
final var athena = new Athena.Builder(myEmail, myPassword).setKillOtherSessions(true).setHandleShutdown(true).setAcceptEula(true).build();
```

In the example above, once logged in previous authenticated sessions are killed, a shutdown hook is registered to kill the token on application close and the EULA is auto accepted if needed.

Of course not all these parameters are required but `setKillOtherSessions(true)` and `setHandleShutdown(true)` are recommended.

# 2FA Support
2FA is supported with Athena, its as simple as providing the 2FA code.
```
final var athena = new Athena.Builder(myEmail, myPassword).setCode("111222").setKillOtherSessions(true).setHandleShutdown(true).setAcceptEula(true).build();
```

# Full Example
```java
    public static void main(String[] args) {
        try {
            final var athena = new Athena.Builder(args[0], args[1]).setKillOtherSessions(true).setHandleShutdown(true).build();
            System.out.println("Good to go!");
        } catch (final FortniteAuthenticationException exception) {
            exception.printStackTrace();
        }
    }
```
