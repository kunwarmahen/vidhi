# A change at home, looked at again

*"When it goes below 60 outside, set the thermostat to heat."* As a
Prahari watch with a `--then`, that wakes an agent: the model reads a
paragraph saying which tool to call with which arguments, calls it, and
writes a message. The paragraph already held every argument. The model
added a minute, and a chance to get it wrong.

It did get it wrong, for weeks, in one house. The thermostat had left
Home Assistant. Home Assistant answers a service called on a name it
doesn't have with *fine, nothing changed*, and the message that followed
each time said the thermostat was now set to heat.

## Two ready-made routines, no model

| Routine | It does |
|---|---|
| `set-thermostat` | one thermostat to heat, cool or another mode; its temperature is left as it is |
| `turn-on-or-off` | one light, switch or fan, on or off |

Both have the same steps: read how it is now, stop there if it is
already so, make the one call, wait 20 seconds, **look again**, and say
what it says now.

**DONE IS WHAT THE SECOND LOOK SAYS.** If it still says the old thing, the
message is *Upstairs: I asked for heat, but it still says unavailable.*
A name Home Assistant doesn't have fails at the first step, and you are
told which.

**ALREADY SO IS QUIET.** A watch that fires on a fan that is already off
does nothing and says nothing.

**WHAT A WATCH SAW IS NOT A YES.** A call in a routine runs on the yes you
gave when you installed it, because you could read its arguments.
`{{inputs.found}}` is filled in by the watch when it fires, from a page or
a sensor, so nobody has read it. A call that uses it now runs only if its
tool only reads, as one that uses an earlier step does, and in an `ask` it
is marked as text from outside. These two use it only in the message.

## One routine, many watches

```bash
vidhi install set-thermostat --input home=home --input thing=climate.upstairs \
    --input name=Upstairs
vidhi starts set-thermostat --on outside-temp --when "below 60" --input mode=heat
vidhi starts set-thermostat --on outside-temp --when "above 80" --input mode=cool
```

`home` is the account's name in Setu. `list_entities` (ask your agent:
*"what are my thermostats called in Home Assistant?"*) gives `thing`.

## What else had to change

* **Setu** looks each name up before it sends anything, and refuses one
  that isn't there. That helps an agent as much as a routine.
* **Yantra** runs a call written for `mcp__homeassistant__…` with an
  `account` when only one account is connected, and the other way round
  ([its note 139](https://github.com/kunwarmahen/yantra/blob/main/notes/139-one-tool-no-model.md)).
  A ready-made routine can't know how many you have.

## Not here

* **Locks, garage doors, alarms.** Setu asks a person about those every
  time, so a routine can't do them unattended.
* **Changing the temperature itself.** A box on the canvas does it
  (`climate`, `set_temperature`); which number is different in every
  house.
