If you want to use HyperCurrencies to *get* currencies, you'll only have to know a couple java methods.

The Currency class consists of static methods and non-static methods. They all do the same, though the non-static methods do not require you to type in the name of the currency, which you need to do with the static ones. On this page, we'll be using the non-static methods.

Let's start by creating a currency.

```java
Currency myCustomCurrency = new Currency("myCustomCurrency");
```

If you want to use the static functions, you can use `createCurrency(String name)`, but since we're going to manage them it'll be easier just to do this. HyperCurrencies will automatically create the currency for us, since the currency we're entering is not existing yet.

> In v1.0-pre you can't manage currency options yet. This will be added in v1.0.

When the currency is created, you can set, give, remove and get a player's balance.

```java
Currency myCustomCurrency = new Currency("myCustomCurrency");

myCustomCurrency.addBalance(playerUuid,1.25);
myCustomCurrency.removeBalance(playerUuid,7.19);
myCustomCurrency.setBalance(playerUuid,100);
Bukkit.getServer().broadcastMessage(myCustomCurrency.getBalance(playerUuid));
```

The methods will return true if the action succeed, and false if an error occurred (most likely if the balance wasn't found).

If you want to see the Currency class, you can see the code by [clicking here](https://github.com/Sv3ks/HyperCurrencies/blob/main/src/main/java/me/sv3ks/hypercurrencies/currencies/Currency.java).