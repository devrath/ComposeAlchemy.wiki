## `Endpoints Example`
* _**API-ENDPOINT**_: `https://quotable.io/quotes`
* _**API-BASE-RESPONSE**_: _[Complete Response](https://quotable.io/quotes)_

```json
{
  "count": 20,
  "totalCount": 2127,
  "page": 1,
  "totalPages": 107,
  "lastItemIndex": 20,
  "results": [
    {
      "_id": "bfNpGC2NI",
      "author": "Thomas Edison",
      "content": "As a cure for worrying, work is better than whisky.",
      "tags": [
        "Humorous"
      ],
      "authorSlug": "thomas-edison",
      "length": 51,
      "dateAdded": "2023-04-14",
      "dateModified": "2023-04-14"
    },
    {
      "_id": "ghVnmSpeAo",
      "author": "Thomas Edison",
      "content": "Everything comes to him who hustles while he waits.",
      "tags": [
        "Success",
        "Motivational"
      ],
      "authorSlug": "thomas-edison",
      "length": 51,
      "dateAdded": "2023-04-14",
      "dateModified": "2023-04-14"
    },
  ]
}
```

* _**API-ENDPOINT**_: `https://quotable.io/quotes?page=2`
* _**API-PAGE-RESPONSE**_: _[Complete Response](https://quotable.io/quotes?page=2)_

```json
{
  "count": 20,
  "totalCount": 2127,
  "page": 2,
  "totalPages": 107,
  "lastItemIndex": 40,
  "results": [
    {
      "_id": "XtZMaD2s28",
      "author": "Thomas Edison",
      "content": "If we all did the things we are capable of doing, we would literally astound ourselves.",
      "tags": [
        "Inspirational",
        "Motivational"
      ],
      "authorSlug": "thomas-edison",
      "length": 87,
      "dateAdded": "2023-04-14",
      "dateModified": "2023-04-14"
    },
    {
      "_id": "niVz2fQWSH",
      "author": "Thomas Edison",
      "content": "Opportunity is missed by most people because it is dressed in overalls and looks like work.",
      "tags": [
        "Opportunity",
        "Work"
      ],
      "authorSlug": "thomas-edison",
      "length": 91,
      "dateAdded": "2023-04-14",
      "dateModified": "2023-04-14"
    }
  ]
}
```