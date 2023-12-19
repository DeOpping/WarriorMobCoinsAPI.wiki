There are currently two custom events:<br>
[MobCoinDropEvent](https://github.com/DeOpping/WarriorMobCoinsAPI/blob/master/src/main/java/dev/paracausal/warriormobcoins/api/events/MobCoinDropEvent.java) and [MobCoinShopOpenEvent](https://github.com/DeOpping/WarriorMobCoinsAPI/blob/master/src/main/java/dev/paracausal/warriormobcoins/api/events/MobCoinShopOpenEvent.java)

Listening to either event:
```java
public class MobCoinDropListener implements Listener {

    @EventHandler
    public void onMobCoinDrop(MobCoinDropEvent event) {

    }

}
```
The MobCoinDropListener is called whenever a player kills a mob that is in mobs.yml!<br>
You may modify the amount the mob dropped!<br>
event.setAmount(), event.addAmount(), event.removeAmount(), or event.multiplyAmount().<br>
You may also cancel the event!
```java
public class MobCoinShopOpenListener implements Listener {

    @EventHandler
    public void onMobCoinShopOpen(MobCoinShopOpenEvent event) {

    }

}
```
The MobCoinShopOpenEvent is called whenever the shop is opened for a player.<br>
You may cancel this event to change what happens when the player opens the shop or it is opened for them!<br>
In case you decide to use a different plugin for the shop.