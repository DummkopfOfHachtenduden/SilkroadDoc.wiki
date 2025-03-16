## Request
`CLIENT_GATEWAY_NOTICE_REQUEST = 0x6104`
```csharp
1   byte    Content.ID
```

## Response
`SERVER_GATEWAY_NOTICE_RESPONSE = 0xA104`

```csharp
1   byte    noticeCount
foreach(notice)
{
    2   ushort  notice.Subject.Length
    *   string  notice.Subject
    2   ushort  notice.Article.Length
    *   string  notice.Article
    2   ushort  notice.Date.Year
    2   ushort  notice.Date.Month
    2   ushort  notice.Date.Day
    2   ushort  notice.Date.Hour
    2   ushort  notice.Date.Minute
    2   ushort  notice.Date.Second
    4   uint    notice.Date.Nanosecond
}
```

***

See also:
* [[ContentID]]