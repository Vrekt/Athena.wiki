### Joining a party
```java
// athena.build()....

// First, register whatever class you want as your Party listener.
athena.party().registerEventListener(this);
// Next, set your character CID.
athena.party().setCharacter("CID_158_Athena_Commando_F_StarsAndStripes");

// ....

// Now add your event listeners, don't forget your @PartyEvent
    @PartyEvent
    public void onPing(PartyPingEvent event) throws Exception {
        event.joinParty();
    }

    @PartyEvent
    public void onMemberJoined(PartyMemberJoinedEvent event) {
        if (event.displayName().equalsIgnoreCase(athena.displayName())) {
            // we joined!
            event.party().chat().sendMessage("Hey!");
        }
    }
```
