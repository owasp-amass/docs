# :amass-oam: HTTPResponseProperty

The `HTTPResponseProperty` is a property type in the
[OWASP](https://owasp.org)
[Open Asset Model](https://github.com/owasp-amass/open-asset-model) (OAM) that
records what a web server answered a request for a URL: the status code and
the response headers. It's attached to the [`URL`](../assets/url.md) that was
requested, so redirects and errors are recorded as well as pages.

Headers whose values change with every answer, such as dates, request IDs
and cookie values, are best left out or reduced before the property is
stored. It then records how the server behaves, not one exchange. Its value
is the status code and a short digest of the headers (`200 3f2a9c1b0d4e5f60`),
so the same answer seen again is the same property, and a change in what the
server sends is a new property beside the earlier ones.

Amass's web crawler stores one for every answer it gets: a `Set-Cookie`
header keeps its cookie's name and attributes (`Secure`, `HttpOnly`,
`SameSite`, `Path`, `Domain`, `Max-Age`) without its value or `Expires`.

## :fontawesome-solid-tags: HTTPResponseProperty Attributes

| Attributes | Type | Required | Description |
| :--------: | :--: | :------: | :---------- |
| `status_code` | integer | :material-check-decagram: | The HTTP status code (e.g., `200`, `301`) |
| `headers` | object | :material-checkbox-blank-circle-outline: | The response headers kept, each name with its list of values |
| `data_source` | string | :material-checkbox-blank-circle-outline: | The name of the collector that stored the property (e.g., `Web-Crawl`); the same property from two collectors is stored twice |

Example:

```json
{
  "status_code": 301,
  "headers": {
    "Location": ["https://www.example.com/"],
    "Strict-Transport-Security": ["max-age=31536000"]
  }
}
```

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
