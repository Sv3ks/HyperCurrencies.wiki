On this page, you can find documentation about managing currencies.
To get a currency, use the `Currency` class. The currency class contains methods to get & set players' balance, as well as methods to change currency properties.

You can make a currency variable, or just use the constructor when managing currencies. I recommend making a currency variable when you want to use a currency method two or more times, and directly using the constructor if you just need to do a single thing with a currency.

> When using the constructor, if the given currency does not exist, it will be made.

To add, remove and set balance, use `<currency>.<changeType>Balance(UUID player, double amount)`.
Getting a player's balance is almost the same, with the method being `<currency>.getBalance(UUID player)`. Here's an example:

```java
Currency currency = new Currency("currencyName");

currency.setBalance(playerUUID, 10.76);
Bukkit.getServer().broadcastMessage(currenct.getBalance(playerUUID).toString());
```

> Note that from version 1.0 all the static methods, as well as the non-static Currency#hasBalance deprecated.