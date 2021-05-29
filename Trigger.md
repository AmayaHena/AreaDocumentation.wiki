# Resume of Trigger

On this page you'll find documentation about the following actions:

- [Hour Trigger](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Trigger#hour-trigger)

## Hour Trigger

If the user is between 2 hours it will trigger the area:
```JSON
"Trigger": {
  "TriggerType": "HourTrigger",
  "begin": "$RVbegin",
  "end": "$RVend"
}
```

Details about RV values:

```
RVbegin:
Definition: an hour to begin the area
Value: int

RVend:
Definition: an hour to end the area
Value: int
```

Example:

```JSON
"Trigger": {
  "TriggerType": "HourTrigger",
  "begin": 9,
  "end": 13
}
```

**WARNING:** the hours are counting in 24h format
