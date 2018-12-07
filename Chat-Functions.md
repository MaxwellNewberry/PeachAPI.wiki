### Chat

#### You will find interactive and in-depth function responses here: https://peach-chat.api-docs.io/1.0

#### Functions
```php
public function chats {}
public function token {}
public function chat {}
public function read {}
public function get_chat {}
public function null_chat {}
public function new_chat {}
public function new_msg {}
public function chat_exists {}
```

### Usage
| Function | Usage |
| ------------- | ------------- |
| chats() | $api->chat->chats() |
| token() | $api->chat->token() |
| chat($arg) | $api->chat->chat(arg) |
| read($arg | $api->chat->read(arg) |
| get_chat($arg) | $api->chat->get_chat(arg) |
| null_chat() | $api->chat->null_chat() |
| new_chat($arg) | $api->chat->new_chat(array) |
| new_msg($arg) | $api->chat->new_msg(array) |
| chat_exists($arg) | $api->chat->chat_exists(arg) |

## Chats()

This function returns a large list of all open and active chats the user token has currently engaged in. The information provided also included in-depth information on the user's stream as well as the chat itself. The id is the main identifier of each chat. 

## Token()

This function returns a chat token, you **must** chat this function every time you start a chat function. At least once must this be called before you begin any chat functionality. In order for PAPI to continue, we ask that you at least call a token once.

## Chat(arg)

This function returns specific chat information of a specific chat. It takes in one argument which should be an id tag of a chat. If you input anything else you will receive an error.

## Read(arg)

Marks chat that is specified through argument as read.

## get_chat(arg) & null_chat (arg)

Please ignore.

## New_chat(array)

Begins a new chat with a specified user. The array setup is outlined in the comment section of the function but essentially there are two ways of approaching this method. Depending on how you would like to send the message: 1) Textbase, or 2) picture based. You need to set up an array with the following parameters:

1. `id`: This is **YOUR** id, you can easily accomplish this using the $api->stream->get_user_id() function.
2. `target_id`: This is who you are starting a chat with, the same idea, use the previous function to get their id. 
3. `type`: This will either be **text** or **image** - it must be one or the other.
4. `body`: If you chose **text** this is required, this is where you choose what to say. If you said **image**, this is optional.
5. `image`: This is the url link to your image, **only** if you chose image. If you didn't you don't need to include this, it will be ignored.

## New_msg(array)

Like new_chat(), this is a similar concept where it will send a new message to a user **only**, however, if the chat is pre-existing and active. You will need to include the active chat id in the array. The array setup is different but similar. It is as follows:

1. `id`: The chat id of the chat that is currently active. 
2. `type`: This will either be **text** or **image** - it must be one or the other.
3. `body`: If you chose **text** this is required, this is where you choose what to say. If you said **image**, this is optional.
4. `image`: This is the url link to your image, **only** if you chose image. If you didn't you don't need to include this, it will be ignored.

## Chat_exists(arg)

This will return true or false whether the chat exists or not.