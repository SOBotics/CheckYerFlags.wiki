# Welcome to the FlaggersHall wiki!

## Handles
These handles can be used to interact with the bot:
- `cf`
- `cyf`
- `CheckYerFlags`
- `@cf`
- `@cyf`
- `@CheckYerFlags`

## Commands
These are the available commands (the ping handle `@CheckYerFlags` is only used as an example, you can use another if you like to):

`cf alive`: Returns which instance is running for this room. No response means the bot is not active.  
`cf say <message>`: Says the content of `<message>`This compatible with other bots and can be used in [ping cycles](https://chat.stackoverflow.com/rooms/111347/conversation/mass-ping-cycle)  
`cf status mine`: Return the status to your next flag rank (e.g. 20 helpful flags to get 1234). *This response is just hardcoded by now*  
`cf status <userid>`: Return the status the specified user needs to reach the next flag rank (e.g. 20 helpful flags to get 1234). *This response is just hardcoded by now*  
`cf status Batty`: Says that Batty isn't worth a rank because of a SOBotics meta joke about links. The conversation to understand the joke is linked in the response.  
`cf quota`: Remaining StackExchange API quota. Used to validate user IDs before checking their flags (only with the `cf status <userid>` command) to reduce unnecessary requests.  
`cf welcome`: Posts some introduction for new users
`cf why`: Returns the message "Because of you" and a link the Kelly Clarkson's same-named song.  
`cf good bot`: Thanks you for being nice  
`cf Thanks` or `cf Thank you`: Returns "You're welcome."  
`cf shrug`: Returns the shrug emoji.  
`cf kappa gif`: Returns a spinning kappa *Maybe I'll replace that with `kappa.gif`*  