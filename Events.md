There are currently four custom events:<br>
[MobCoinDropEvent](https://github.com/DeOpping/WarriorMobCoinsAPI/blob/master/src/main/java/dev/paracausal/warriormobcoins/api/events/MobCoinDropEvent.java), [MobCoinShopOpenEvent](https://github.com/DeOpping/WarriorMobCoinsAPI/blob/master/src/main/java/dev/paracausal/warriormobcoins/api/events/MobCoinShopOpenEvent.java),
[MobCoinWithdrawEvent](https://github.com/DeOpping/WarriorMobCoinsAPI/blob/master/src/main/java/dev/paracausal/warriormobcoins/api/events/MobCoinWithdrawEvent.java), and
[MobCoinRedeemEvent](https://github.com/DeOpping/WarriorMobCoinsAPI/blob/master/src/main/java/dev/paracausal/warriormobcoins/api/events/MobCoinRedeemEvent.java).

# MobCoinDropEvent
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
# MobCoinShopOpenEvent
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
# MobCoinWithdrawEvent
This event is called when a player withdraws mob coins!
```java
public class MobCoinWithdrawListener implements Listener {

    @EventHandler
    public void onMobCoinWithdraw(MobCoinWithdrawEvent event) {

    }

}
```
In this event, you can get the player and the amount withdrawn. You may also cancel the event.
# MobCoinRedeemEvent
This event is called when a player redeems an admin voucher or withdrawn item!
```java
public class MobCoinRedeemListener implements Listener {

    @EventHandler
    public void onMobCoinRedeem(MobCoinRedeemEvent event) {

    }

}
```
In this event, you can get the player and the amount deposited. You may also cancel the event.