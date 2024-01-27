Accounts allow players to have multiple accounts that [level](levels) up separately. This means you could have a warrior on one account and a mage on another account and the class level, [skills](skills), [experience](experience), etc all level up separately for each account. You are able to switch back and forth between accounts controlled with permissions.

## Setting up Accounts
Accounts are controlled in `/plugins/proskillapi/config.yml`. The following is the best way to adjust your [Account Settings](accounts#Account Settings). It forces one class per account. You can still allow your classes to have sub-classes when using accounts. This setup is not enabled by default, so you need to adjust these settings in your `config.yml` to match the settings below.

## Account Settings
This is where you control how accounts are handled on your server.
```
Accounts: 
  main-class-group: 'class'
  one-per-class: 'true'
  max-accounts: '1'
  perm-accounts: 
  - 'skillapi.account.admin:1'
  - 'skillapi.account.admin:2'
  - 'skillapi.account.admin:3'
  - 'skillapi.account.admin:4'
  - 'skillapi.account.admin:5'
  - 'skillapi.account.admin:6'
```

### main-class-group
This is the main group on your server. Most people use class, but if you have races, or some other group that you created in groups.yml the name that is your main group would go here.

### one-per-class
If true there would only be 1 account per class for the player. **Setting this to true is highly recommended!** Within one account you can have a group upgrade to another group. Example: A Mage upgrades to a Fire Mage or Cold Mage. If this is set to false, then players can have multiple classes level up separately on 1 account. **Setting this to false is not recommended and the option may be removed in a future update!**

### Max Accounts
This is the max account for default players without any account permissions. Any player that joins your server will have the amount of accounts set here by default.

### perm-accounts
These are the permission nodes used to give your permission groups the ability to have multiple accounts. You can edit the amount of accounts the player is allowed to have by changing the quantity on the end. Example: If you want your permissions group to have 100 accounts you would create a new permission node `skillapi.account.admin.100` and add it to the list above under `perm-accounts:`

## Commands
Players need access to the account command. This is controlled with the command `/class acc <accountID` and is used for switching between accounts. When you switch accounts you will need to profess into a class using the command `/class profess`. Players can see a list of all their accounts using the command `/class list`. When you view your accounts list it will give you the account ID in the list. Use that ID with the `/class acc <accountID` command. 