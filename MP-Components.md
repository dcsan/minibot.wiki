kind of hard to use...
cannot define dynamically. this hack works:

```
      <chat-btn wx:if="{{item.tpl=='chat-btn'}}"></chat-btn>
```

also

```
{
    "usingComponents": {
      "chat-btn": "components/chat-btn/chat-btn",
      "chat-card": "components/chat-card/chat-card"
    }
}
```