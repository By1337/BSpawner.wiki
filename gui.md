### Basic commands ###
* `[MESSAGE]` - Sends a message to the player.
* `[CLOSE]` - Closes the menu.
* `[DROP_SPAWNER]` - Drops a spawner.
* `[SKIP]` - Performs the last open task.
* `[CHANGE]` - Changes the last opened task.
* `[CONSOLE]` - Runs a command on behalf of the console.


### buttons for changing and skipping tasks ###

to work, you need an extension for PlaceholderAPI
`/papi ecloud download Player`
and PlayerPoints plugin

```yaml
  skip:
    material: LAVA_BUCKET
    slot: 48
    name: '&fSkip Quest'
    lore:
      - '&fWorth 150 points'
      - '&fBalance &a%playerpoints_points%'
    enchant: false
    click_requirement:
      check_task: #any test name
        type: internal
        input: AllTaskCompleted #AllTaskCompleted - true if all tasks are completed
        output: false
        deny_commands: #Execute if AllTaskCompleted = true
          - '[MESSAGE] &cAll tasks completed'
      check_balance: #any test name
        type: javascript #number comparison
        input: '%playerpoints_points% >= 150'
        output: true
        deny_commands: #Run if %playerpoints_points% < 150
          - "[MESSAGE] &cYou don't have enough money!"
    commands:
      - '[CONSOLE] points take %player_name% 150'
      - '[SKIP]'
      - '[MESSAGE] &aQuest has been skipped!'
  change:
    material: COMPOSTER
    slot: 50
    name: '&fChange task'
    lore:
      - '&fWorth 50 points'
      - '&fBalance &a%playerpoints_points%'
    enchant: false
    click_requirement:
      check_task: #any test name
        type: internal
        input: AllTaskCompleted #AllTaskCompleted - true if all jobs are completed
        output: false
        deny_commands: #Run if AllTaskCompleted = true
          - '[MESSAGE] &cAll tasks completed'
      check_balance: #any test name
        type: javascript #number comparison
        input: '%playerpoints_points% >= 50'
        output: true
        deny_commands: #Execute if %playerpoints_points% < 50
          - "[MESSAGE] &cYou don't have enough money!"
    commands:
      - '[CONSOLE] points take %player_name% 50'
      - '[CHANGE]'
      - '[MESSAGE] &aQuest has been changed!'
```