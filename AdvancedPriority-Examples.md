### AdvancedPriority goes through each sub reward and finds the first one it can execute, works with all requirements, including chances

Permission example, gives first reward based on permission, useful for giving certain ranks different rewards

    Rewards:
      AdvancedPriority:
        # Sub reward, can have more than 1
        Reward1:
          RequirePermission: true
          Permission: 'permhere'
          Commands:
          - say Reward1
        Reward2:
          RequirePermission: true
          Permission: 'permhere2'
          Commands:
          - say Reward2
      
        RewardNormal:
          Money: 100

Chance example:

    Rewards:
      AdvancedPriority:
        # Sub reward, can have more than 1
        Reward1:
          Chance: 60
          Commands:
          - say Reward1
        Reward2:
          Chance: 30
          Commands:
          - say Reward2
        RewardNormal:
          Money: 100