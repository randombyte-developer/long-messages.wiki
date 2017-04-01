# Common workflow

_Please read the list of available [Commands](https://github.com/randombyte-developer/long-messages/wiki/Commands-&-Permissions) before._

## Storing a message

Write what you want to the chat and add `&` or `+` at the end or the front of your message. Hit enter.

=> The message won't be send but stored to be amended by further messages.

Note: The 'trigger characters' (`&`/`+`) may be changed in the config which is located at `config/long-messages.conf`.

## Sending the message

After completion of your _long_ message execute `/longmessages` or `/lmsgs`. The whole message can now be read at once. If you are happy with it click on `[Send message]`. Otherwise hit `[Delete message]`. A comfortable text editor will be implemented at some point.

## Storing a command

To allow LongMessages to intercept the beginning of a command you must prepend `/lmsgs` or one of the trigger characters. Further additions can be made using the normal method.

Examples:

1. `/lmsgs /say This text begins here`
2. `goes on here+`
3. `and ends here+`

A mixed usage of the trigger characters:

1. `+/say This text begins here`
2. `&goes on here`
3. `and ends here+`

## Executing the command

That's exactly the same as with a message: Execute `/lmsgs` to show the stored command and click on `[Execute command]`. The executor of the command is still the player!