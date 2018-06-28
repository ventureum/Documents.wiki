## Based on activity model from getstream.io

```js
{
  "actor" : "[string] User Name",
  "verb"  : "[string] [post | reply | upvote]"
  "content" : {
    "title" : "[string] Title of the content",
    "text"  : "[string] Text of the content",
    "image" : "[string] Url of an image (Example: https://i.imgur.com/OMheZQZ.jpg )"
    "airdrop" : {
       "address" : "[string] Address of a standard airdrop contract"
       "token"   : "[string] Address of a standard ERC20 token"
    } 
  }
}
```