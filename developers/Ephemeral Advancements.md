## Ephemeral Advancements
Ephemeral Advancements are QUIPT's answer to sending custom toasts to players, without having it tied to an advancement in the player's advancement tree. The recommended way of creating a new [`EphemeralAdvancement`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/advancements/EphemeralAdvancement.html) is to use the [`EphemeralAdvancement.Builder`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/advancements/EphemeralAdvancement.Builder.html) class.
> [!IMPORTANT]
> Once the player has seen the toast, it will be removed from the server, so if you want to display the toast to multiple players, you'll need to create a new instance of [`EphemeralAdvancement`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/advancements/EphemeralAdvancement.html) for each player.

> [!TIP]
> [`EphemeralAdvancement.Builder.icon`](https://ci.vanillaflux.com/view/QUIPT/job/quipt-paper/lastSuccessfulBuild/artifact/build/docs/javadoc/me/quickscythe/quipt/api/advancements/EphemeralAdvancement.Builder.html#icon(org.bukkit.inventory.ItemStack)) can also take an ItemStack object, if you want to use a custom item as the icon.

```java
public void doSomething() {
    EphemeralAdvancement.Builder builder = new EphemeralAdvancement.Builder()
            .title(text("Custom Toast!"))
            .icon(Material.DIAMOND)
            .frame(AdvancementDisplay.Frame.TASK);
    for (Player player : Bukkit.getOnlinePlayers()) {
        EphemeralAdvancement advancement = builder.build();
        advancement.send(player);
    }
}
```

