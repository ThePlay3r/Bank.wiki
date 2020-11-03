# Overview

----
- [Player Commands](#player-commands)
  - [`/bank`](#bank)
  - [`/bank help`](#bank-help)
  - [`/bank addall`](#bank-addall)
  - [`/bank removeall`](#bank-removeall)
  - [`/bank add <amount>`](#bank-add-amount)
  - [`/bank remove <amount>`](#bank-remove-amount)
  - [`/bank show <player>`](#bank-show-player)
- [Admin Commands](#admin-commands)
  - [`/abank help`](#abank-help)
  - [`/abank set <player> <amount>`](#abank-set-player-amount)
  - [`/abank add <player> <amount>`](#abank-add-player-amount)
  - [`/abank remove <player> <amount>`](#abank-remove-player-amount)

----
# Player Commands
These commands are intedned to be used by players. <br>
Player needs to have permisson `bank.use` to use any of these.

----
#### `/bank`
**Permission**: <br>
bank.use

**Description**: <br>
Opens main bank menu to player.

**Example**: <br>
`/bank`

----
#### `/bank help`
**Permission**: <br>
bank.use

**Description**: <br>
Sends player help to player.

**Example**: <br>
`/bank help`

----
#### `/bank addall`
**Permission**: <br>
bank.add <br>
bank.addall

**Description**: <br>
Adds all funds from player's vault balance to player's bank.

**Example**: <br>
`/bank addall`

----
#### `/bank removeall`
**Permission**: <br>
bank.remove <br>
bank.removeall

**Description**: <br>
Adds all funds from player's bank to player's vault balance.

**Example**: <br>
`/bank removeall`

----
#### `/bank add <amount>`
**Permission**: <br>
bank.add

**Description**: <br>
Adds custom amount of money to player's bank.

**Arguments**: <br>
`<amount>` - Amount of money, that will be added to player's bank balance.

**Example**: <br>
`/bank add 60`

----
#### `/bank remove <amount>`
**Permission**: <br
bank.remove

**Description**: <br>
Removes custom amount of money from player's bank.

**Arguments**: <br>
`<amount>` - Amount of money, that will be removed from player's bank balance.

**Example**: <br>
`/bank remove 60`

----
#### `/bank show <player>`
**Permission**: <br>
bank.show

**Description**: <br>
Shows balance of other player's balance to player.

**Arguments**: <br>
`<player>` - Name of the player, whos balance will be shown.

**Example**: <br>
`/bank show 9hx`

----
# Admin Commands
These commands are intended to be used by administrators. <br>
Player needs to have permission `abank.use`, in orded to use any of these.

----
#### `/abank help`
**Permission**: <br>
abank.help

**Description**: <br>
Shows admin help to player.

**Example**: <br>
`/abank help`

----
#### `/abank set <player> <amount>`
**Permission**: <br>
abank.set

**Description**: <br>
Sets the bank balance of selected player.

**Arguments**: <br>
`<player>` - Player, whos bank balance will be altered.
`<amount>` - New amount of balance of player.

**Example**: <br>
`/abank set 9hx 60`

----
#### `/abank add <player> <amount>`
**Permission**: <br>
abank.add

**Description**: <br>
Adds amount of money to bank balance of selected player.

**Arguments**: <br>
`<player>` - Player, whos bank balance will be altered.
`<amount>` - Amount of money, that will be added to player's bank.

**Example**: <br>
`/abank add 9hx 60`

----
#### `/abank remove <player> <amount>`
**Permission**: <br>
abank.remove

**Description**: <br>
Removes amount of money from bank balance of selected player.

**Arguments**: <br>
`<player>` - Player, whos bank balance will be altered.
`<amount>` - Amount of money, that will be removed from player's bank.