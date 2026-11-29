# robotstxt-parser

RFC 9309 compliant robots.txt parser and fetcher for Node.js 26+.  
Zero runtime dependencies. ESM only. Full TypeScript types included.
Made with Claude.ai

Supports the core RFC 9309 standard plus common extensions: `Sitemap`, `LLMS`, and wildcard `*` / `$` anchors in `Allow`/`Disallow` paths (Google spec).

## Installation

This package is not on npm. Install it from GitHub, pinned to a release tag:

```sh
npm install "github:SteveVaneeckhout/robotstxt-parser#semver:^3.0.0"
```

npm 12 and newer refuse git dependencies by default. Allow the ones listed in your project's own `package.json` with this line in the project's `.npmrc`:

```ini
allow-git=root
```

## Quick start

```ts
import { parse, fetchRobots } from "robotstxt-parser";

// Parse a string directly
const robots = parse(`
  User-agent: *
  Disallow: /private/
  Allow: /private/public/
  Sitemap: https://example.com/sitemap.xml
`);

robots.isAllowed("googlebot", "https://example.com/page"); // true
robots.isAllowed("googlebot", "https://example.com/private/page"); // false
robots.isAllowed("googlebot", "https://example.com/private/public/page"); // true
robots.getSitemaps(); // ['https://example.com/sitemap.xml']

// Fetch and parse — pass the site origin; /robots.txt is appended
const live = await fetchRobots("https://example.com");
live.isAllowed("mybot", "https://example.com/some/page");
live.meta?.httpStatus; // 200, 404, etc. — or null if unreachable
```

## API

### `parse(content: string): RobotsFile`

Parses a robots.txt string and returns a [`RobotsFile`](#robotsfile) instance. The entire string is parsed in memory; use [`fetchRobots()`](#fetchrobotssiteurl-options-promiserobotsfile) when downloading from the network so the 500 KiB size limit is enforced.

When you obtain a `RobotsFile` via `parse()`, its `meta` property is `null`.

---

### `fetchRobots(siteUrl, options?): Promise<RobotsFile>`

Downloads the robots.txt at the root of the given URL's origin — e.g. passing `https://example.com/any/path` fetches `https://example.com/robots.txt` — then parses and returns it. **Never throws** for HTTP or network problems; the spec-mandated fallback is encoded in the returned `RobotsFile`, and the actual outcome is exposed via `meta`.

HTTP behaviour follows RFC 9309:

| Response                               | Result                                           |
| -------------------------------------- | ------------------------------------------------ |
| 2xx                                    | Parsed normally                                  |
| 4xx                                    | Permissive — `isAllowed` always returns `true`   |
| 5xx or network error                   | Restrictive — `isAllowed` always returns `false` |
| > `maxRedirects`, or broken `Location` | Permissive — treated as "unavailable" (§2.3.1.2) |

A redirect chain the fetcher cannot finish still means the server answered, so
§2.3.1.2 says to treat the file as _unavailable_, which §2.3.1.3 makes
permissive. Only an unreachable server — no HTTP status at all — disallows
everything. `meta.httpStatus` tells the two apart.

**`FetchOptions`**

| Option         | Type          | Default                  | Description                                                                         |
| -------------- | ------------- | ------------------------ | ----------------------------------------------------------------------------------- |
| `userAgent`    | `string`      | `'robotstxt-parser/3.0'` | `User-Agent` header sent with the request                                           |
| `maxRedirects` | `number`      | `5`                      | Maximum redirects to follow (0 disables)                                            |
| `timeoutMs`    | `number`      | `10000`                  | Request timeout in milliseconds                                                     |
| `maxSizeBytes` | `number`      | `500 * 1024`             | Response body cap in bytes                                                          |
| `signal`       | `AbortSignal` | —                        | Cancels the request (combined with `timeoutMs`); rejects with the signal's `reason` |

---

### `RobotsFile`

The object returned by both `parse()` and `fetchRobots()`.

#### `isAllowed(userAgent: string, url: string | URL): boolean`

Returns `true` if the given crawler is permitted to access the URL.

Matching follows RFC 9309:

1. `/robots.txt` is always allowed regardless of any rules.
2. A group whose `User-agent` exactly matches (case-insensitive) is used first.
3. If no specific match, the `*` wildcard group is used.
4. If no group matches at all, every path is allowed.
5. The **longest** matching pattern wins. `Allow` beats `Disallow` on a tie.

URL path matching is case-sensitive. The query string is included in matching.

#### `getSitemaps(): string[]`

Returns all `Sitemap` values found in the file.

#### `getExtensionValues(key: string): string[]`

Returns values for any non-standard field. Key lookup is case-insensitive. Multiple occurrences of the same key are accumulated in order.

```ts
const robots = parse("LLMS: https://example.com/llms.txt\n...");
robots.getExtensionValues("llms"); // ['https://example.com/llms.txt']
```

#### `getExtensionKeys(): string[]`

Returns the keys of all non-standard fields found in the file (lowercased). Use this to discover which extensions are present before reading their values.

```ts
const robots = parse("LLMS: https://example.com/llms.txt\nX-Custom: a\n...");
robots.getExtensionKeys(); // ['llms', 'x-custom']

for (const key of robots.getExtensionKeys()) {
  console.log(key, robots.getExtensionValues(key));
}
```

#### `groups: readonly Group[]`

The raw parsed groups, each containing `userAgents: string[]` and `rules: Rule[]`. Useful for introspecting the full structure of the file.

#### `isPermissive: boolean`

`true` when the server returned a 4xx response, or a redirect chain that could not be followed to the end (all paths are allowed).

#### `isRestrictive: boolean`

`true` when the server returned a 5xx response or was unreachable (all paths are blocked).

#### `meta: FetchMeta | null`

Populated when the `RobotsFile` was produced by `fetchRobots()`; `null` when produced by `parse()`.

```ts
interface FetchMeta {
  url: string; // the /robots.txt URL we requested
  finalUrl: string; // URL after redirects (or last URL attempted on failure)
  httpStatus: number | null; // HTTP status, or null if no response (timeout/DNS/etc.)
  contentType: string | null;
  redirects: number; // number of redirects followed
}
```

You can use this to distinguish a real 200 OK with empty rules from a 404-derived permissive file, or to log/inspect what actually happened.

---

## Path pattern syntax

| Pattern        | Behaviour                                                      |
| -------------- | -------------------------------------------------------------- |
| `/path/`       | Prefix — matches any URL whose path starts with `/path/`       |
| `/path/*`      | Wildcard — `*` matches zero or more characters (including `/`) |
| `/path/$`      | End anchor — path must end exactly here                        |
| `/path/*.pdf$` | Combined — only URLs ending with `.pdf` under `/path/`         |

Before matching, both the URL path and each rule pattern are brought into the same percent-encoded form (RFC 9309 §2.2.2): non-ASCII and other characters not allowed in a URI are percent-encoded as UTF-8, escapes of unreserved characters are decoded, and hex digits are uppercased. So `Disallow: /café`, `Disallow: /caf%C3%A9` and `Disallow: /caf%c3%a9` all block `https://example.com/café`, and `Disallow: /%7Euser` blocks `/~user`. `groups` still returns the patterns as written in the file.

The **longer** (in bytes, after that normalization) of two matching patterns always wins. When two patterns are equal length, `Allow` beats `Disallow`.

```
User-agent: *
Allow:    /example/page/
Disallow: /example/page/blocked.gif
```

`/example/page/blocked.gif` → **disallowed** because `Disallow: /example/page/blocked.gif` (25 bytes) beats `Allow: /example/page/` (14 bytes).

---

## Percent-encoding

Paths are normalised before matching per RFC 3986:

- **Unreserved** characters (`A–Z`, `a–z`, `0–9`, `-`, `.`, `_`, `~`) are decoded from their `%XX` form.
- **Reserved** characters (`%2F`, `%3F`, `%23`, etc.) remain encoded.
- Non-ASCII sequences remain encoded.

`/foo%2Fbar` (encoded slash) and `/foo/bar` are therefore distinct paths.

---

## Extensions

Non-standard fields are collected and accessible via `getExtensionValues()`. Use `getExtensionKeys()` to discover which extension fields a parsed file contains:

```
Sitemap: https://example.com/sitemap.xml   → getSitemaps()
LLMS: https://example.com/llms.txt         → getExtensionValues('llms')
X-Custom: value1                            → getExtensionValues('x-custom')
X-Custom: value2                               returns ['value1', 'value2']
```

`Sitemap` lines do not terminate the current rule group, in accordance with RFC 9309 §2.2.4.

---

## Requirements

- Node.js >= 26.13.0
- No runtime dependencies
