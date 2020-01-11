The `Fortnite` class is a wrapper for `FortnitePublicService` but also provides the shop/stores.

# Retrieving daily/weekly
```java
            final var daily = athena.fortnite().dailyStorefront();
            daily.catalogEntries().forEach(catalogEntry -> {
                System.err.println(catalogEntry.devName());
                System.err.println(catalogEntry.getPrimaryPrice().basePrice());
            });

            final var weekly = athena.fortnite().weeklyStorefront();
```

# Retrieving other storefronts
```java
            final var name = athena.fortnite().getStorefront("NAME");
            final var catalog = athena.fortnite().storefrontCatalog();
```