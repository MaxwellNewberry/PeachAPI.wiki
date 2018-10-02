### Stream

#### Functions
```php
 public function user($username) {}
 public function get_user_id($username) {}
 public function follow($username) {}
 public function unfollow($username) {}
 public function followers($username) {}
 public function public_settings($arg) {}
 public function change_display($name) {}
 public function change_bio($arg) {}
 ```
 #### Usage
| Function  | Usage |
| ------------- | ------------- |
| user($username)  | $api->stream->user(string)  |
| get_user_id($username)  | $api->stream->get_user_id(string)  |
| follow($username)  | $api->stream->follow(string)  |
| unfollow($username)  | $api->stream->unfollow(string)  |
| followers($username) | $api->stream->followers(string) |
| public_settings($arg) | $api->stream->public_settings(boolean) |
| change_display($name) | $api->stream->change_display(string) |
| change_bio($arg) | $api->stream->change_bio(string) |
