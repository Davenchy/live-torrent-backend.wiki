| Method | path             | query                                       | desc                                     |
| ------ | ---------------- | ------------------------------------------- | ---------------------------------------- |
| GET    | /captions/search | query, lang, limit, imdbid, season, episode | for more info check opensubtitle.org api |

> Based on OpenSubtitles.org

```javascript
{
  en: {
    "url": "...",
    "langcode": "en",
    "downloads": 105677,
    "lang": "English",
    "encoding": "UTF-8",
    "id": "1954422981",
    "filename": "X-Men.Days.of.Future.Past.2014.720p.BluRay.X264-AMIABLE.srt",
    "date": "2014-10-04 16:22:07",
    "score": 0.5,
    "fps": 23.976,
    "format": "srt",
    "utf8": "...",
    "vtt": "..."
  },
  ...
}
```