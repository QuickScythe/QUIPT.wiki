## Ephemeral Advancements
Ephemeral Advancements are QUIPT's answer to sending custom toasts to players, without having it tied to an advancement in the player's advancement tree. The recommended way of creating a new `EphemeralAdvancement` is to use the `EphemeralAdvancement.Builder` class.
> [!TIP]
> Ephemeral Advancements are not saved to the player's advancement tree, and are only shown once to the player. If you want to show the advancement again, you will need to send it again.

```java
import javax.swing.text.PlainDocument;

//...
EphemeralAdvancement.Builder builder = new EphemeralAdvancement.Builder()
        .title(text("Custom Toast!"))
        .icon(Material.DIAMOND)
        .frame(AdvancementDisplay.Frame.TASK);
for(Player player : Bukkit.getOnlinePlayers()){
    EphemeralAdvancement advancement = builder.build();
    advancement.send(player);
}
//...
```

