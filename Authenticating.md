To create instances of `Athena` you must build them.

```
            athena = new Athena.Builder()
                    .email(username)
                    .password(password)
                    .build();
```

Or, if you want to use 2FA.

```java
            athena = new Athena.Builder()
                    .email(username)
                    .password(password)
                    .code("abcabc")
                    .build();
```

Here is a list of options supported:
```
/**
 * Email address, password, and if 2FA is enabled the 2FA code.
*/
email, password, code

/**
 * {@code rememberDevice} is only applicable if 2FA is being used.
 * {@code killOtherSessions} allows you to kill other tokens that are in use.
 * {@code acceptEula} will accept the eula if needed.
 * {@code handleShutdown} will create a hook that will automatically close athena on shutdown.
 * {@code refreshAutomatically} handles refreshing the access token automatically.
*/
rememberDevice, killOtherSessions, acceptEula, handleShutdown, refreshAutomatically;

/**
 * {@code enableXmpp} if true XMPP will be enabled and used.
 * {@code loadRoster} if true the XMPP roster will be loaded, not recommended for large friend accounts.
 * {@code reconnectOnError} if true the XMPP connection will be re-established in the event its closed.
 * {@code debugXmpp} if true xmpp traffic will be logged.
*/
enableXmpp, loadRoster, reconnectOnError, debugXmpp;

/**
 * Platform and app types.
 * Platform.WIN
 * "Fortnite"
*/
platform;
appType;
```

# XMPP
Options "platform" and "appType" must be set to support XMPP as-well. Here is an example setup:
```java
            athena = new Athena.Builder()
                    .email(username)
                    .password(password)
                    .killOtherSessions()
                    .handleShutdown()
                    .enableXmpp()
                    .loadRoster()
                    .platform(Platform.WIN)
                    .app("launcher")
                    .enableDebugXmpp()
                    .build();
```
