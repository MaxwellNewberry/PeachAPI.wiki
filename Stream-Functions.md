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
 public function favorite($username) {}
 public function unfavorite($username) {}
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
| favorite($username) | $api->stream->favorite(string) |
| unfavorite($username) | $api->stream->unfavorite(string) |

## user()

This function returns the posts of the specified user with a limit of 500 posts returned.

**Response**:

![user() response](https://i.imgur.com/aat5ZcP.png)

## get_user_id()

This function takes a username and returns the uid of the user.

**Response**:

int

## follow()

This function follows the specified username passed through the parameter. 

**Response**:

![follow() response](https://i.imgur.com/i9sVF7o.png)

## unfollow()

This function unfollows the specified username passed through the parameter.

**Response**:

![unfollow() response](https://i.imgur.com/i9sVF7o.png)

## followers()

This function returns a list of followers via the specific username passed through the parameter.

**Response**:

![followers() response](https://i.imgur.com/vidb1U6.png)

## public_settings()

This function determines whether the user is set to public or private.

**Response**:

![public_settings() response](https://i.imgur.com/Kuoyb59.png)

## change_display()

This function changes the user's display name.

![change_display() response](https://i.imgur.com/Kuoyb59.png)

## change_bio()

This function changes the user's bio.

![change_bio() response](https://i.imgur.com/Kuoyb59.png)

## favorite() & unfavorite()

This function either favorites or unfavorites a user from the logged in user's favorites.

![favorite()/unfavorite() response](https://i.imgur.com/Kuoyb59.png)
