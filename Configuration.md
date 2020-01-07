# Configuration
> <sup><b>For v0.5.0+</b></sup>

The `ena_config.json` file specifies properties in which to connect to a database and poll boards with various settings. Environment variables are also provided and override the json fields where applicable.

## ena_config.json Attributes


| Attribute            | Type      | Description                                                        | Environment Variable    | Default                                                              |
| -------------------- | --------- | ------------------------------------------------------------------ | ----------------------- | -------------------------------------------------------------------- |
| `engine`             | `string`  | The database engine to use (Attribute not used)                    | `ENA_DATABASE`          | `postgresql`                                                         |
| `database`           | `string`  | The name of the database                                           | `ENA_DATABASE_NAME`     | `archive_ena`                                                        |
| `schema`             | `string`  | The schema to use                                                  | `ENA_DATABASE_SCHEMA`   | `public`                                                             |
| `host`               | `string`  | The ip address for the database server                             | `ENA_DATABASE_HOST`     | `localhost`                                                          |
| `port`               | `integer` | The port number for the database server                            | `ENA_DATABASE_PORT`     | `5432`                                                               |
| `username`           | `string`  | The username for the database                                      | `ENA_DATABASE_USERNAME` | `postgres`                                                           |
| `password`           | `string`  | The password for the database                                      | `ENA_DATABASE_PASSWORD` | `pass`                                                               |
| `charset`            | `string`  | The charset of the database (Attribute not used)                   | `ENA_DATABASE_CHARSET`  | `UTF8`                                                               |
| `path`               | `string`  | The folder path to store downloaded media                          | `ENA_PATH`              | `./archive`                                                          |
| `userAgent`          | `string`  | The user agent to use for HTTP requests                            | `ENA_USERAGENT`         | `Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0` |
|                      |           |                                                                    |                         |                                                                      |
| `board`              | `string`  | Board name                                                         |                         | `empty`                                                              |
| `retryAttempts`      | `string`  | Retry the HTTP request for the specified amount if an error occurs |                         | `3`                                                                  |
| `refreshDelay`       | `string`  | Time between fetching board updates in seconds (board ratelimit)   |                         | `20`                                                                 |
| `apiUrl`             | `string`  | API endpoint (HTTP only)                                           |                         | `http://a.4cdn.org`                                                  |
| `throttleMillisec`   | `integer` | Time between fetching each thread in milliseconds (ratelimit)      |                         | `1000`                                                               |
| `mediaUrl`           | `string`  | Media API endpoint (HTTP only)                                     |                         | `http://i.4cdn.org`                                                  |
| `downloadMedia`      | `bool`    | Whether to download and hash (sha256) the media                    |                         | `false`                                                              |
| `downloadThumbnails` | `bool`    | Whether to download and hash (sha256) the media thumbnails         |                         | `false`                                                              |
| `keepMedia`          | `bool`    | Whether to keep the downloaded media on disk                       |                         | `false`                                                              |
| `keepThumbnails`     | `bool`    | Whether to keep the downloaded media thumbnails on disk            |                         | `false`                                                              |


> `boardSettings` is the default settings for all boards listed in the `boards` array. To override any attribute, just specify them in the specific board.

## Extra Environment Variables

| Environment Variable | Example      | Default | Description                                                                                                                               |
| -------------------- | ------------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `ENA_BOARDS`         | `a,g,fit,po` | `none`  | List of boards to poll. All boards specified here inherit the default <wbr>attributes from `boardSettings` specified in `ena_config.json` |


## Example file
```json
{
  "settings": {
    "engine": "postgresql",
    "database": "archive_fourchan",
    "schema": "asagi",
    "host": "localhost",
    "port": 5432,
    "username": "postgres",
    "password": "zxc",
    "charset": "utf8",
    "path": "./archive",
    "userAgent": "Mozilla/5.0 (Windows NT 10.0; rv:68.0) Gecko/20100101 Firefox/68.0"
  },
  "boardSettings": {
    "board": "",
    "retryAttempts": 3,
    "refreshDelay": 20,
    "apiUrl": "http://a.4cdn.org",
    "throttleMillisec": 1000,
    "mediaUrl": "http://i.4cdn.org",
    "downloadMedia": false,
    "downloadThumbnails": false,
    "keepMedia": false,
    "keepThumbnails": false
  },
  "boards": [
    {
      "board": "a",
      "downloadThumbnails": true,
      "keepThumbnails": true
    },
    {
      "board": "g",
      "refreshDelay": 30
    },
    { "board": "fit" }
  ]
}
```