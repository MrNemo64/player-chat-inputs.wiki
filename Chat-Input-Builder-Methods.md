## Constructor
`public PlayerChatInputBuilder(@Nonnull Plugin plugin, @Nonnull Player player)`
### Description
Creates the builder object and instances every variable
### Parameters
* plugin: Your plugin main class (the one that extends JavaPlugin)
* player: The player that will enter the input-process
### Aditional information
The PlayerChatInputBuilder is a generic glass. The type specifies must be the same as the PlayerChatInput class being built.

***
## onInvalidInput
`onInvalidInput(@Nonnull BiFunction<Player, String, Boolean> onInvalidInput)`
### Description
Sets the code to be ejecuted if the player sends an invalid input
### Parameters
* onInvalidInput: A bifunction that takes as parameters the player in the input process and the string that the player sent in the chat. If the bifunction returns true and the player has sent an invalid input, the message setted with [invalidInputMessage](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#invalidInputMessage) will be sent unless it's null
### Returns
The builder
### Aditional information
This method is runned if the bifunction of [isValidInput](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#isvalidinput) returns false.
Not using this method is the same as using it like this:
`builder.onInvalidInput((p, mes) -> true);`

***
## isValidInput
`isValidInput(@Nonnull BiFunction<Player, String, Boolean> isValidInput)`
### Description
Sets the code to be ejecuted to check if the input is valid
### Parameters
* isValidInput: A bifunction that takes as parameters the player in the input process and the string that the player sent in the chat and returns if the specified input is a valid input
### Description
Sets the code to be ejecuted to check if an input is a valid one
### Returs
The builder
### Aditional information
This method is runned if the player hasn't cancelled the input process
Not using this method is the same as using it like this:
`builder.isValidInput((p, mes) -> true);`

***
## setValue
`setValue(@Nonnull BiFunction<Player, String, U> setValue)`
### Description
Sets the code to be ejecuted to convert the string inputed to the type of the PlayerChatInput class
### Parameters
* setValue: A bifunction that takes as parameters the player in the input process and the string that the player sent in the chat and returns the string sent by the player converted into the type of the constructor
### Returns
The builder
### Aditional information
This method is runned if the bifunction of [isValidInput](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#isvalidinput) returns true
Not using this method is the same as using it like this:
`builder.setValue((p, mes) -> defValue);`
defValue is the value setted with ***, null if this method was not used

***
## onFinish
`onFinish(@Nonnull BiConsumer<Player, U> onFinish)`
### Description
Sets the code to be runned when the player inputs a valid input
### Parameters
* onFinish: A biconsumer that takes as parameters the player in the input process and the value converted by [setValue](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#setValue)
### Returns
The builder
### Aditional information
This method is runned after [setValue](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#setValue)
Not using this method is the same as using it like this:
`builder.onFinish((p, val) -> {});`

***
## onCancel
`onCancel(@Nonnull Consumer<Player> onCancel)`
### Description
Sets the code to be ejecuted if the player cancels the input process
### Parameters
* onCancel: A consumer with the code to be runned if the player cancells the input process
### Returns
The builder
### Aditional information
This method is runned is the player cancells the input process
Not using this method is the same as using it like this:
`builder.onCancel((p) -> {});`

***
## invalidInputMessage
`invalidInputMessage(@Nullable String invalidInputMessage)`
### Description
Sets the message to be sent to the player if the input was invalid
### Parameters
* invalidInputMessage: The message to be sent to the player if they input an invalid string. If null, the message will never be sent
### Returns
The builder
### Aditional information
Not using this method is the same as using it like this:
`builder.invalidInputMessage("That is not a valid input");`

***
## sendValueMessage
`sendValueMessage(@Nullable String sendValueMessage)`
### Description
Sets the message to be sent to the player to ask for an input
### Parameters
* sendValueMessage: The message to be sent to the player when asking for an input. If null, the message will never be sent
### Returns
The builder
### Aditional information
Not using this method is the same as using it like this:
`builder.sendValueMessage("Send in the chat the value");`

***
## toCancel
`toCancel(@Nonnull String cancel)`
### Description
Sets the message that the player has to send to cancel the input-process
### Parameters
* cancel: The message that the player has to send to cancel the input process
### Returns
The builder
### Aditional information
When checking if the player has sent the message to cancel, `String#equalsIgnoreCase(String)` is used
Not using this method is the same as using it like this:
`builder.toCancel("cancel");`

***
## defaultValue
`defaultValue(@Nullable U def)`
### Description
Sets the default value that the PlayerChatInput class will have. This value will be overwritten when the bifunction of [setValue](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#setValue) is runned
### Parameters
* def: The default value.
### Returns
The builder
### Aditional information
Not using this method is the same as using it like this:
`builder.defaultValue(null);`

***
## repeat
`repeat(boolean repeat)`
### Description
Specifies if, in case of invalid input, more inputs will be expected
### Parameters
* repeat: If true and the player sends an invalid message, another input will be expected
### Returns
The builder
### Aditional information
Before asking for another input, [onInvalidInput](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#onInvalidInput) will be runned and, if [invalidInputMessage](https://github.com/MrNemo64/player-inputs/wiki/Builder-Methods#invalidInputMessage) was not set to null, the invalid input message will be sent
Not using this method is the same as using it like this:
`builder.repeat(true);`

***
## chainAfter
`chainAfter(@Nonnull PlayerChatInput<?> toChain, @Nonnull EndReason... after)`
### Description
Sets the other input process to be chained when this one ends
### Parameters
* toChain: The PlayerChatInput to be started when this one ends
* after: All the [EndReason](https://github.com/MrNemo64/player-inputs/wiki/Chat-Input-End-Reason) after wich the input process specified is runned
### Returns
The builder
### Aditional information
[EndReason.PLAYER_DISCONECTS](https://github.com/MrNemo64/player-inputs/wiki/Chat-Input-End-Reason#player_disconects) Is not a valid option to chain after. If given as parameter it will be skiped

***
## onExpire
`onExpire(@Nonnull Consumer<Player> onExpire)`
### Description
Sets the code to be runned if the player runs out of time
### Parameters
* onExpire: A consumer that takes a parameter the player in the input process
### Returns
The builder
### Aditional information
This method is runned when the player runs out of time to answer
Not using this method is the same as using it like this:
`builder.onExpire((p) -> {});`

***
## onExpireMessage
`onExpireMessage(@Nullable String message)`
### Description
Sets the message to be sent to the player if he runs out of time
### Parameters
* message: The message to be sent. If null the message won't be sent
### Returns
The builder
### Aditional information
Not using this method is the same as using it like this:
`builder.onExpireMessage("You ran out of time to answer");`

***
## expiresAfter
`expiresAfter(@Nonnegative int ticks)`
### Description
Sets the ticks that have to pass to run out of time to answer
### Parameters
* ticks: The ticks that have to pass to run out of time to answer. If 0, the player will have unlimited time to answer
### Returns
The builder
### Aditional information
Not using this method is the same as using it like this:
`builder.expiresAfter(0);`

***
## onPlayerDiconnect
`onPlayerDiconnect(@Nonnull Runnable onDisconnect)`
### Description
Sets the code to be runned if the player disconects
### Parameters
* onDisconnect: A runnable with the code to be ejecuted if the player disconects
### Returns
The builder
### Aditional information
This method is runned if the player disconects
Not using this method is the same as using it like this:
`builder.onPlayerDiconnect(() -> {});`

***
## build
`build()`
### Description
Creates the PlayerChatInput object with all the information provided using the other methods
### Returns
PlayerChatInput object with all the information provided using the other methods. The PlayerChatInput class will be the same type as the builder
### Aditional information
The PlayerChatInput class will be the same type as the builder