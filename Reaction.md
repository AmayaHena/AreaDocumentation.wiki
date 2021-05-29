# Resume of Reaction

On this page you'll find documentation about the following reactions:
- [Send a pm discord by bot](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Reaction#send-a-pm-discord-by-bot)
- [Send a mail by GMail](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/Reaction#send-a-mail-by-gmail)

# Send a pm discord by bot

Send a pm discord by bot:

```JSON
"Reaction": {
  "reactionType": "discordPM",
  "IdTarget": "$RVIdTarget"
}
```

Details about RV values:

```JSON
RVIdTarget:
Definition: ID of the target to send the pm
Value: string
```

Example:

```JSON
"Reaction": {
  "actionType": "discordPM",
  "subreddit": "805126998283911189"
}
```
Inivite link to the bot: https://discordapp.com/oauth2/authorize?client_id=805126998283911189&scope=bot

# Send a mail by GMail

Send a mail by GMail:

```JSON
"Reaction": {
  "reactionType": "mail",
  "MailTarget": "$RVMailTarget"
}
```

Details about RV values:

```JSON
RVMailTarget:
Definition: An email address
Value: string
```

Example:

```JSON
"Action": {
  "reactionType": "mail",
  "MailTarget": "this_is_a_cute_mail@moe.com"
}
```