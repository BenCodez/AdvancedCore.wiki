### Rewards are defined usually under the Rewards Section (Some cases it is different), like so:

    Rewards:

### Directly defined the rewards (Doesn't work everywhere in reward files currently, but is recommend, since its easier to set), like so:

    Rewards:
      Money: 100
      Commands:
        Console:
        - 'say %player%'
      # Anything that reward files can do can be done here
      # This auto converts into a reward file automatically and that is what the player gets
      # Items, etc
      # See ExampleBasic or ExamapleAdvanced

### Or you can either list rewards files, like so:

    Rewards:
    - 'RewardFile1'
    - 'RewardFile2'

### Or have a reward file, like so:
  
    Rewards: 'RewardFile1'

### For everything that reward files can do can be seen [here](https://github.com/Ben12345rocks/AdvancedCore/wiki/Reward-files).

### In newer versions you can have placeholders, couple of examples:
    
    %player% = Player name
    %date% = Date of execution

###  API can be found [here](https://ben12345rocks.github.io/AdvancedCore/com/Ben12345rocks/AdvancedCore/Objects/RewardHandler.html).

### Two different examples doing the same thing:

    Rewards:
      Commands:
        Console:
        - 'command here'

### Same as this:

    Rewards:
    - command

(Reward folder)/command.yml:

      Commands:
        Console:
        - 'command here'