---
title: Items
description: Working with Item and AuctionItem interfaces in zAuctionHouse
---

# Items

zAuctionHouse uses a clean abstraction layer for items. Understanding the `Item` and `AuctionItem` interfaces is essential for API integration.

## Sale Architecture

All sales within zAuctionHouse are managed through the `Item` interface. This interface serves as the foundation for every type of transaction in the plugin.

Each sale type extends the `Item` interface to add its specific behavior and data. Currently, the plugin implements `AuctionItem` for standard fixed-price listings. Future updates will introduce additional sale types that follow the same pattern:

- **AuctionItem** - Fixed-price instant purchase listings (currently available)
- **BidItem** - Auction-style listings with bidding system (planned)
- **RentItem** - Rental listings with time-based access (planned)

This inheritance model ensures consistent behavior across all sale types while allowing each implementation to define its own specific logic and properties.
## Deleting a Player's Items

`AuctionManager#removePlayerItems` permanently deletes everything a player owns in the auction house: the items they are selling, their expired items and the items they bought but have not claimed yet. The player does not need to be online.

```java
AuctionManager manager = auctionPlugin.getAuctionManager();
UUID target = ...;

// Every storage: LISTED, EXPIRED and PURCHASED
manager.removePlayerItems(target).thenAccept(deleted ->
    getLogger().info(deleted + " items deleted"));

// Only some storages
manager.removePlayerItems(target, StorageType.LISTED, StorageType.EXPIRED);
```

- Items are moved to `StorageType.DELETED`: nothing is given back and no money is refunded.
- `LISTED` and `EXPIRED` target the items the player sold, `PURCHASED` the items the player bought.
- Each item uses the same cluster lock and database checks as an admin removal. An item that is being bought, claimed or removed at the same moment is skipped and not counted in the returned number.

To also clear the player's pending transactions (money waiting to be claimed), use `removePlayerContent`. The pending transactions are closed without paying the player:

```java
manager.removePlayerContent(target).thenAccept(deleted ->
    getLogger().info(deleted + " items deleted, pending money cleared"));
```
