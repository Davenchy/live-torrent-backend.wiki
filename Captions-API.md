- Endpoint: `/captions`

- Method: `GET`

- Queries:

| query   | type          | required | default | alias | description                        | example  |
|---------|---------------|----------|---------|-------|------------------------------------|----------|
| query   | string        | true     |         | q     | keyword to be used in the search   | shazam   |
| lang    | string        | false    | all     | ln    | language id of captions            | ara      |
| limit   | number/string | false    | best    | l     | limit results for quaily or number | best     |
| imdbid  | number/string | false    |         | im    | find captions with movie's IMDBID  | tt528809 |
| season  | number        | false    |         | s     | find captions for series's season  | 2        |
| episode | number        | false    |         | e     | find captions for series's episode | 3        |

> Based on [OpenSubtitles.org](https://www.npmjs.com/package/opensubtitles-api)

__Lang__ query is a [3 letters langcode](http://www.loc.gov/standards/iso639-2/php/code_list.php) (ISO 639-2 based)

> You will need to assign an OpenSubtitles user agent to the env var __OSUA__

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