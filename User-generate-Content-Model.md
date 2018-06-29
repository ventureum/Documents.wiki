## Based on activity model from getstream.io

```js
{
  "actor" : "[string] User Public Address",
  "verb"  : "[string] [post | reply | upvote]"
  "object": "[string | number] The object of the activity"
  "content" : {
    "title" : "[string] Title of the content",
    "text"  : "[string] Text of the content",
    "image" : "[string] Url of an image (Example: https://i.imgur.com/OMheZQZ.jpg )"
    "airdrop" : {
       "address" : "[string] Address of a standard airdrop contract"
    }
  }
  "token"   : "[string] Address of a standard ERC20 token"
  "rewards" : "[float] rewards in [Token] unit"
}
```