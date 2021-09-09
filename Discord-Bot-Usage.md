## Invite bot to your server
1. Click or copy the following link: [https://discord.com/api/oauth2/authorize?client_id=880614582782148669&permissions=11328&scope=bot](https://discord.com/api/oauth2/authorize?client_id=880614582782148669&permissions=11328&scope=bot)
2. Select your server from the dropdown and select "Continue"
3. Agree to the pre-selected permissions
4. Click "Authorize"

## Current commands

### Actions:
#### `![action] [number of dice]`

Scum and Villainy has 12 basic actions. Since the number of d6s you roll is often not the number in your stat block these rolls are not based on your current sheet. Rather you'll roll `![action] [num of dice]`

Actions include: attune, command, consort, doctor, hack, helm, rig, scramble, scrap, skulk, study, and sway

Ex. `!sway 2`

Rolling just `![action]` will assume 0 dice and therefore roll 2d6kl1

### Resistances
#### `![Resistance] [number of dice]`

The same format as action rolls. You'll roll a number of d6s which will deducted from 6. The resulting embedded message will tell you how much stress you add.

Ex. `!prowess 1`