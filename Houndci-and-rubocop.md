To speed turnaround times in usual submission cycle - you can use local instance of rubocop which is a mech behind HoundCI.

Install rubocop locally while in project root(to catch exact version of ruby from rvm/rbenv)

```
gem install rubocop
```

Download same rubocop config HoundCI is using - same from the root of project

```
wget https://raw.githubusercontent.com/thoughtbot/hound/master/config/rubocop.yml
```

Run rubocop against specific file

```
rubocop -Dc rubocop.yml app/models/user.rb
```

Or against specific folder

```
rubocop -Dc rubocop.yml app/models
```

Sometimes you can auto-correct issues. Option `-a` of rubocop executable. But use this option with caution. Better commit your changes locally and then run rubocop with autocorrect option on clean HEAD.

NOTE: keep in mind, that HoundCI only checks lines you've changed in PR. Rubocop running locally will check whole file. Even lines you did not touch at all. So this approach gives some troublesome decision of what to fix :)

NOTE2: update your rules files from the link above periodically, to catch up with new checks from houndci.



