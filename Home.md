## 아키텍처 다이어그램

![feednyang](https://github.com/user-attachments/assets/91711f82-09f0-4a24-b10d-15ccaec2940b)

## MongoDB 스키마

```js
{
  "_id": ObjectId("discordChannelId"),
  "feeds": [
    {
      "blogName": "Naver D2",
      "rssUrl": "https://d2.naver.com/d2.atom",
      "addedAt": ISODate("2024-12-30T10:00:00Z"),
      "lastSentTime": ISODate("2024-12-30T10:00:00Z"),
      "lastPostLink": "FE News 25년 9월 소식을 전해드립니다!",
      "totalPostsSent": 100
    }
  ],
  "createdAt": ISODate("2024-12-30T10:00:00Z"),
  "updatedAt":ISODate("2024-12-30T10:00:00Z")
}
```
