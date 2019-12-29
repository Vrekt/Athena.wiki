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

# AccountPublicService
The `Accounts` class is a wrapper to make it easier to access the `AccountPublicService`.

If you want to use the service interface directly you can grab an instance via `Athena`;
```java
final var service = athena.accountPublicService();
```

Or you can initialize it with a new retrofit instance but be sure the instance contains the `Account` adapter.
```java
final var gson = new GsonBuilder().addTypeAdapter(Account.class, Account.newAdapter()).create();
final var service = accountPublicService = new Retrofit.Builder()
                .baseUrl(AccountPublicService.BASE_URL)
                .addConverterFactory(GsonConverterFactory.create(gson))
                .client(client)
                .build()
                .create(AccountPublicService.class);
```

To execute a call you can use the `Requests` utility class which will handle creating/throwing `EpicGamesErrorException`(s).
```java
final var call = service.findByDisplayName(displayName);
return Requests.executeCallOptional("Failed to find account " + displayName + " by display name.", call);
```

