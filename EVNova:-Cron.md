## Asteroid Type Definition

| Aspect | |
| --- | --- |
| Scenario/Game | EV Nova |
| KDL Type Name | Cron |
| Resource Type | `crön` |

### About
Cron resources are used to define time-dependent events that occur in a manner that is invisible to the player but can cause interesting things to happen in the universe, via the manipulation of control bits. With it, you can create such things as:

- an event that occurs periodically during the course of the game;
- an event that occurs at some fixed date during the game, as part of the story's set script;
- an event, triggered by the actions of the player, that occurs after some fixed or random interval;
- etc.

Notes:
- Setting any of the date fields to 0 or -1 effectively makes that field a wildcard field, which will match to anything.
- If you want an event with a wide possible date range to be guaranteed to never run more than once, make it set a control bit in its OnEnd script that will prevent it from subsequently being eligible for activation.
- The 'M' and 'N' control bit set string operators should probably not be used in conjunction with cron events, unless you really want to confuse the player by moving them around at seemingly random times.
- Local news always takes precedence over independent news, even if there is no corresponding news string to display (the STR# ID must still be greater than zero to not be ignored). You can use this to make everyone in the universe except a particular government or set of governments report on something, for example.

### Fields

| Field | Type | Default Value | Purpose |
| --- | --- | --- | --- |
| FirstDate | Range<-1, 31><br/>Range<-1, 31><br/>Integer | `-1`<br/>`-1`<br/>`-1` | The first date on which the cron event can be activated. If the day is set to 0 or -1, only the month and year will be considered. If the month is set to 0 or -1, the month will be ignored. If the year is set to 0 or -1, the year will be ignored. |
| LastDate | Range<-1, 31><br/>Range<-1, 31><br/>Integer | `-1`<br/>`-1`<br/>`-1` | The last date on which the cron event can be activated. If the day is set to 0 or -1, only the month and year will be considered. If the month is set to 0 or -1, the month will be ignored. If the year is set to 0 or -1, the year will be ignored. |
| Random | Range<0%, 100%> | | The percent chance that the cron event will be activated during the date range defined above. Set to 100 for the event to be activated as soon as it can be. |
| Duration | Integer | | The duration during which the event is active, in days. If this is set to zero, the event will start and end on the same day, i.e. its OnStart and OnEnd scripts will be run at the same time.|
| PreHoldoff | Integer | `0` | The number of days to "hold" the event in a waiting state after it is activated and before it starts. Set this to zero to have the event start immediately when it is activated. |
| PostHoldoff | Integer | `0` | The number of days to hold the event in a waiting state after it ends and before it is deactivated. This is used to keep a repeating event from being activated immediately after it has just happened. Set this to zero to have the event be deactivated immediately after it ends. |
| IndNewsStr | StringList Resource ID | `#-1` | The ID of a STR# resource from which to randomly select a string to be displayed in the news dialog while this cron event is in progress, if it doesn't have any applicable local news. Set to -1 for no independent news. |
| Flags | Bitmask | `0` | The Flags are detailed below. |
| EnableOn | String | `""` | A control bit test string that is used to determine whether the cron event is eligible to be activated or not. Leave this blank if you are creating an event whose activation doesn't depend on the state of any control bits. |
| OnStart | String | `""` | A control bit set string that is called when the cron event starts, after waiting through the PreHoldoff time, if any. |
| OnEnd | String | `""` | A control bit set string that is called when the cron event ends. |
| Contrib | Integer<br/>Integer | `0`<br/>`0` | When the cron event is active, these two Contribute fields together form a 64-bit flag that is subsequently combined with the Contribute fields from the player's ship and the other outfit items in the player's possession, to be used with the Require fields in the outf and misn |
| Require | Integer<br/>Integer | `0`<br/>`0` | These two Require fields together form a 64-bit flag that is logically and'ed with the Contribute fields from the player's current ship and outfit items. Unless for each 1 bit in the Require fields there is a matching 1 bit in one or more of the Contribute fields, the cron will not be activated. Leave these set to zero if unused. |
| News | Government Resource ID<br/>StringList Resource ID | `#-1`<br/>`#-1` | On planets or stations that are allied with the government whose ID is given by one of the NewsGovt fields, a string will be randomly selected from the STR# resource whose ID is given by the corresponding GovtNewsStr field, and will be displayed as news while the cron event is active. This allows you to let up to four different governments (and their allies) have their own "local news" for a given cron event. Set unused NewsGovt and GovtNewsStr fields to -1.<br/><br/>Field can be repeated 4 times. |

### Flags
- `ContinuousEntry`
Continuous, iterative cron entry - keep evaluating the cron's OnStart field until the EnableOn expression is no longer true or the constraints of the Require fields are no longer met. This create infinite loops, so be careful!

- `ContinuousExit`
Continuous, iterative cron exit - keep evaluating the cron's OnExit field until the EnableOn expression is no longer true or the constraints of the Require fields are no longer met. This create infinite loops, so be careful!

### Example
```ldl
declare Cron {
    new(#128, "Example Event") {
        FirstDate = 01 01 3100;
        LastDate = 31 12 3100;
        Random = 50%;
        Duration = 7;
        Flags = ContinuousExit | ContinuousEntry;
    };
};
```