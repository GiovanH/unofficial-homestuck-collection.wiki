Todo

The format of mspa pages is

```json
{
  "title": "Homestuck",
  "pageId": "001901",
  "timestamp": "1239607316",
  "flag": [],
  "media": [
    "/storyfiles/hs2/00001.gif"
  ],
  "content": "A young man stands in his bedroom. It just so happens that today, the 13th of April, 2009, is this young man's birthday. Though it was thirteen years ago he was given life, it is only today he will be given a name!<br /><br />What will the name of this young man be?",
  "next": [
    "001902"
  ]
}
```

`content` is MSPA-styled HTML.

Content fields starting with |\<WORD\>LOG| are wrapped in a spoiler block. Word can be any word.

If WORD is `author`, the log is styled as an authorlog, without the collapsible button.