Accounts allow players to have multiple accounts that level up separately. This means you could have a warrior on one account and a mage on another account and the class level, skills, experience, etc all level up separately for each account. You are able to switch back and forth between accounts controlled with permissions.

## Setting up Accounts
Accounts are controlled in `/plugins/proskillapi/config.yml`

```
Accounts: 

  # The main class group used for GUI displays
  main-class-group: 'class'

  # Allows one "account" per class, providing the "/class switch"
  # command to change between them. This is an alternative to
  # using "/class acc <id>" which professes as a class at the same
  # time and makes it easier to correlate an account to a class.
  # This will not work well if you have one common class
  # that turns into the rest.
  one-per-class: 'true'

  # The max number of accounts a normal user can use
  max-accounts: '1'

  # The max number of accounts users can have with certain permissions
  # must be in the format '<permission>:<accounts>'
  # Note that you can use 'skillapi.max_accounts.<accounts> instead'
  perm-accounts: 
  - 'skillapi.account.admin:1'
  - 'skillapi.account.admin:2'
  - 'skillapi.account.admin:3'
  - 'skillapi.account.admin:4'
  - 'skillapi.account.admin:5'
  - 'skillapi.account.admin:6'
```