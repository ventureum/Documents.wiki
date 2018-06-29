## Based on activity model from getstream.io

```js
{
  "actor" : "[string] User Public Address",
  "verb"  : "[string] [submit | reply | upvote]"
  "object": "[string] | post"
  "content" : {
    "title" : "[string] Title of the content",
    "text"  : "[string] Text of the content",
    "image" : "[string] Url of an image (Example: https://i.imgur.com/OMheZQZ.jpg )",
    "airdrop" : {
       "address" : "[string] Address of a standard airdrop contract"
    }
  },
  "hash"    : "[string] bytes32 hash"
  "token"   : {
    "symbol"   : "[string] Symbol of a standard ERC20 token",
    "address"  : "[string] Address of a standard ERC20 token"
  },
  "rewards" : "[float] rewards in [Token] unit"
}
```