# **RAWG API: List platforms**

## **Overview**

The page describes one endpoint of the RAWG Video Games Database API: `GET /platforms`. Every fact here comes from real requests and from RAWG's public API schema. This is an unofficial sample with data provided by [RAWG](https://rawg.io/apidocs).

**Base URL:** `https://api.rawg.io/api`. 

**Authentication.** Every request needs your API key in the `key` query parameter. You can obtain the API key on the [https\://rawg.io/apidocs](https://rawg.io/apidocs) website.

## **List platforms — GET /platforms**

Returns a list of video game platforms. Use it to get platform IDs for filtering games.

```
GET /platforms
```

### Query parameters

See query parameters in the following table.

| Name | Type | Required | Description |
| :---- | :---- | :---- | :---- |
| `key` | String | Yes | Your API key. Can be obtained at [https\://rawg.io/apidocs](https://rawg.io/apidocs)  |
| `page` | Integer | No | Page number. The first page is returned by default. |
| `page_size` | Integer | No | Number of results per page. |

#### Example request

```sh
curl "https://api.rawg.io/api/platforms?key=YOUR_API_KEY&page_size=2"
```

### Response

Status `200 OK`. The response is a JSON object. See fields of the response in the following table.

| Field | Type | Nullable | Description |
| :---- | :---- | :---- | :---- |
| `count` | Integer | No | Total number of platforms across all pages. |
| `next` | String | Yes | URL of the next page. `Null` on the last page. |
| `previous` | String | Yes | URL of the previous page. `Null` on the first page. |
| `results` | Array | No | Platforms on the current page. |

#### Platform object 

The response lists the platforms. See each element of the response in the following table:

| Field | Type | Nullable | Description |
| :---- | :---- | :---- | :---- |
| `id` | Integer | No | Unique platform ID. |
| `name` | String | No | Platform name. |
| `slug` | String | No | Unique text identifier of the platform. |
| `games_count` | Integer | No | Number of games available on the platform.  |
| `image_background` | String | No | URL of a background image for the platform. |
| `image` | String | Yes | URL of the platform image. |
| `year_start` | Integer | Yes | Year the platform was released. |
| `year_end` | Integer | Yes | Year the platform was discontinued.  |
| `games` | Array | No | Short list of games for the platform. Not described in the RAWG schema; observed in responses. For more information about sub-elements of `games`, see [Games object]([API reference](Reference_guide.md).). |

##### Games object {#games-object}

Each `game` element includes the following sub-elements.

| Field | Type | Nullable | Description |
| :---- | :---- | :---- | :---- |
| `id` | Integer | No | Unique game ID. |
| `slug` | String | No | Unique text identifier of the game. |
| `name` | String | No | Game name. |
| `added` | Integer | No | Number of users who added the game to their list. |

### Example (shortened)

See the example of the response as the JSON object.

```json
{
  "count": 51,
  "next": "https://api.rawg.io/api/platforms?key=YOUR_API_KEY&page=2&page_size=2",
  "previous": null,
  "results": [
    {
      "id": 4,
      "name": "PC",
      "slug": "pc",
      "games_count": 563190,
      "image_background": "https://media.rawg.io/media/games/7fa/7fa0b586293c5861ee32490e953a4996.jpg",
      "image": null,
      "year_start": null,
      "year_end": null,
      "games": [
        { "id": 3498, "slug": "grand-theft-auto-v", "name": "Grand Theft Auto V", "added": 22784 },
        { "id": 3328, "slug": "the-witcher-3-wild-hunt", "name": "The Witcher 3: Wild Hunt", "added": 22409 }
      ]
    },
    {
      "id": 187,
      "name": "PlayStation 5",
      "slug": "playstation5",
      "games_count": 1583,
      "image_background": "https://media.rawg.io/media/games/152/152e788b7504aa2753c86dae912fb34c.jpg",
      "image": null,
      "year_start": 2020,
      "year_end": null,
      "games": [
        { "id": 3498, "slug": "grand-theft-auto-v", "name": "Grand Theft Auto V", "added": 22784 },
        { "id": 3328, "slug": "the-witcher-3-wild-hunt", "name": "The Witcher 3: Wild Hunt", "added": 22409 },
        { "id": 5679, "slug": "the-elder-scrolls-v-skyrim", "name": "The Elder Scrolls V: Skyrim", "added": 16991 },
        { "id": 32, "slug": "destiny-2", "name": "Destiny 2", "added": 14603 },
        { "id": 3070, "slug": "fallout-4", "name": "Fallout 4", "added": 14366 },
        { "id": 41494, "slug": "cyberpunk-2077", "name": "Cyberpunk 2077", "added": 14095 }
      ]
    }
  ]
}
```

### Errors

See possible error responses in the following table.

| Status | When | Response body |
| :---- | :---- | :---- |
| `401` | The key parameter is missing or has the wrong name. | `{"error": "The key parameter is not provided"}` |

