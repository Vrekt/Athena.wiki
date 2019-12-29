The `Account` object represents an EpicGames/Fortnite account. It is returned in the `AccountPublicService` interface and `Accounts` class.

# Find an account by display name
```java
athena.account().findByDisplayName("vrekt_").ifPresent(account -> System.out.println(account.accountId()));
```

# Find an account by ID.
```java
athena.account().findManyByAccountId("accountId1", "accountId2").forEach(account -> ...);
```
```java
athena.account().findOneByAccountId("accountId").ifPresent(account -> System.err.println(account.displayName()));
```

# Accounts
The `Account` object contains many convenience methods for blocking/unblocking adding as friend and more.

For example;
```java
athena.account().findOneByAccountId("accountId").ifPresent(Account::addAsFriend);
```

