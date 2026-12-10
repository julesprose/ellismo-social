# Christmas 2026

Songs: **A Christmassy History** and **My Gingerbread Guy**, plus the 30-minute **Christmas Dance Party** mix.

- Full lyric video: https://youtu.be/z12HsSOw9T4
- Free coloring pages + activity book: ellismo.com/christmas

## Posting plan

- One A Christmassy History clip a day, Dec 9–22, at 4 pm Central, next to the daily My Gingerbread Guy posts.
- Platforms: Instagram Reels, Facebook Reels and YouTube Shorts (automatic), TikTok (by hand).
- Formats: sing-along snippets, Christmas Questie Quiz, dance breaks and freeze dance.

## Website fun facts feed

`fun-facts.json` feeds the Holiday Fun Facts section on ellismo.com/christmas. A daily scheduled task adds each newly published fact or quiz Short (Christmas and Hanukkah) through Dec 26, 2026. Each item:

```json
{
  "id": "hanukkah-date",
  "holiday": "hanukkah",
  "label": "Hanukkah Questie Quiz!",
  "title": "Why Does Hanukkah Start on a Different Date Each Year?",
  "youtubeId": "VIDEO_ID",
  "publishedAt": "2026-12-10T12:00:00-06:00"
}
```

`holiday` is `christmas` or `hanukkah`. `label` is one of: Fun Christmas Fact!, Christmas Questie Quiz!, Fun Hanukkah Fact!, Hanukkah Questie Quiz!. Titles drop emojis and "#Shorts".

## Clip status

See `schedule.csv`.
