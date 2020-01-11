The `Accounts` class provides a wrapper for `AccountPublicService`. Here is how to use it:

If an account was not found each method will throw `EpicGamesErrorException`.

# Finding an account by display name
```java
final var account = athena.account().findByDisplayName("vrekt_");
```

# Finding an account by ID.
```java
final var account = athena.account().findByAccountId("abc123");
```

# Finding accounts by IDs.
```java
final var accounts = athena.account().findManyByAccountId("abc", "123", "xxx");
final var accounts1 = athena.account().findManyByAccountId(myList);
```

There are also async methods included within `Accounts` for each method.

```java
            athena.account().findByDisplayName("vrekt_", (result, failed, error) -> {
                if (failed) {
                    error.printStackTrace();
                    return;
                }
                
                System.err.println(result.accountId());
            });
```