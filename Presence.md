The `Presences` class is a wrapper for `PresencePublicService` and the `PresenceXMPPProvider` class provides presence XMPP support.

# Get last online times of friends
```java
            final var lastOnline = athena.presence().lastOnline();
            lastOnline.toAccounts().forEach((account, instant) -> {
                System.err.println("Account " + account.displayName() + " was last online " + instant.toString());
            });
```

# Subscriptions
To subscribe/unsubscribe:
```java
            athena.presence().subscribe("accountId");
            athena.presence().unsubscribe("accountId");
```

To get a list of subscriptions:
```java
            athena.presence().subscriptions().forEach(presenceSubscription -> {
                System.err.println("Account " + presenceSubscription.accountId() + " subscribed at " + presenceSubscription.subscribedAt().toString());
            });
```

# Broadcast
You can broadcast to mobile users that you are playing Fortnite too.
This can only be done every ~30 minutes.
```java
athena.presence().broadcast();
```

# Presence settings
You can change/get settings.
```java
            // get
            final var settings = athena.presence().settings();
            System.err.println(settings.enabled());
            
            // set
            athena.presence().setSettings(new SubscriptionSettings(false));
```

# XMPP

## Listen for presences
```java
            athena.presence().registerPresenceListener(presence -> {
                if (presence.isPlayingFortnite()) {
                    // do something!
                }
            });
```

## Listen for presences via annotation
First, register your annotation/listener class.
```java
athena.presence().registerEventListener(this);
```

Then,

```java
    @PresenceEvent
    public void onPresence(FortnitePresence presence) {
        if (presence.isPlayingFortnite()) {
            // do something!
        }
    }
```

## Filter presences
You can filter presences by account ID. Start by implementing `PresenceFilter` and then:
```java
athena.presence().useFilter(new MyFilter());
```

The filter will accept presences provided that its active, ready and relevant.

Example:
```java
public class Example implements PresenceFilter {

    @Override
    public boolean ready() {
        return isReady;
    }

    @Override
    public boolean active() {
        return true;
    }

    @Override
    public boolean isRelevant(String accountId) {
        return myList.contains(accountId);
    }

    @Override
    public void consume(FortnitePresence presence) {
        // do something.
    }
}
```
