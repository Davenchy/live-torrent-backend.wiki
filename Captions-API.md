| Method | path | query |
| ------ | ---- | ----- |
| GET | /captions/search | query, [lang="all"], [limit="best"], [imdbid], [season], [episode] |

> Based on [OpenSubtitles.org](https://www.npmjs.com/package/opensubtitles-api)

__Lang__ query is a [3 letters langcode](http://www.loc.gov/standards/iso639-2/php/code_list.php) (ISO 639-2 based)

> You will need to assign a opensubtitles user agent to the env var __OSUA__

for more (docs)[https://trac.opensubtitles.org/projects/opensubtitles]

- Caption Object Example:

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