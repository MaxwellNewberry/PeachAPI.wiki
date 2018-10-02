### Post

#### Functions
```php
public function activity() {}
public function post($arg) {}
public function comment($arg) {}
public function like($arg) {}
public function unlike($arg) {}
```

### Usage
| Function | Usage |
| ------------- | ------------- |
| activity() | $api->post->activity() |
| post($arg) | $api->post->post(array) |
| comment($arg) | $api->post->comment(array) |

## activity()

This function returns the logged in user's notifications.

**Reponse**:
![activity() reponse](https://i.imgur.com/0tVkcam.png)

## post()

**`post($arg)`**: The argument for this function depends on what you want to post. For example, if you're wanting to post just a text post, you would pass an array with the following structure:
```php
array(
   'type' => 'text',
   'body' => 'text of post'
)
```
Where the body is **required**. Versus posting an image, you would need the link to the image and would pass an array like this:
```php
array(
    'type' => 'image',
    'image' => array(image_url, image_url),
    'body' => 'text of post'
)
```
Where the body is **optional**.

**Response**:
![post() response](https://i.imgur.com/XIE61GE.png)

## comment()

**`comment($arg)`**: Array structure should be the following:
```php
array(
    'post_id' => post id,
    'body' => comment
)
```

**Response**:

![comment() response](https://i.imgur.com/5iPceBC.png)

## like() & unlike()

This function likes and unlikes posts. The argument given is the post id.

![like() & unlike() response](https://i.imgur.com/Ps1kFBR.png)