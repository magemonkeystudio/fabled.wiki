Accounts allow players to have multiple accounts that level up separately. This means you could have a warrior on one account and a mage on another account and the class level, skills, experience, etc all level up separately for each account. You are able to switch back and forth between accounts controlled with permissions.

## Setting up Accounts
Accounts are controlled in `/plugins/proskillapi/config.yml`. The following is the best way to adjust your account settings. It forces one class per account. You can still allow your classes to have sub-classes when using accounts. This setup is not enabled by default, so you need to adjust these settings in your `config.yml` to match the settings below.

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
This is the main group on your server. Most people use class, but if you have races, or some other group name that is your main group you would put that here.

### one-per-class
If true there would only be 1 account per class for the player. **Setting this to true is highly recommended!** Within one account you can have a group upgrade to another group. Example: A mage upgrades to a Fire Mage or Cold Mage. If this is set to false, then players can have multiple classes level up separately on 1 account. **Setting this to false is not recommended and the option may be removed in a future update!**

### Max Accounts
This is the max account for default players without any account permissions.

### perm-accounts
These are the permission nodes used to give your permission groups the ability to have multiple accounts. 