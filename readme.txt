=== EndPointy Menus ===
Contributors: gunjanjaswal
Tags: rest api, menus, navigation, headless, json
Requires at least: 5.0
Tested up to: 7.2
Stable tag: 1.4.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Donate link: https://ko-fi.com/gunjanjaswal

Expose WordPress menus via a custom REST API endpoint for headless and external applications.

== Description ==

EndPointy Menus adds custom REST API routes to expose your WordPress navigation menus as JSON.

**Base namespace:** `endpointy-menus/v1`

**Endpoints:**

- `GET /wp-json/endpointy-menus/v1/menus`
  Returns all registered menus with locations and items.

- `GET /wp-json/endpointy-menus/v1/menus/<id>`
  Returns a single menu and its items by menu ID.

- `GET /wp-json/endpointy-menus/v1/menus/slug/<slug>`
  Returns a single menu and its items by menu slug.

- `GET /wp-json/endpointy-menus/v1/locations`
  Returns all registered menu locations with assigned menus.

- `GET /wp-json/endpointy-menus/v1/locations/<location>`
  Returns a menu assigned to a specific location (e.g., 'primary', 'footer').

**Query Parameters:**

- `nested=true` - Returns menu items in a hierarchical tree structure with parent-child relationships.
  Example: `/wp-json/endpointy-menus/v1/menus/2?nested=true`

- `meta=true` - Adds extra item data: description, attr_title, current flag, featured image URL and post excerpt.
  Example: `/wp-json/endpointy-menus/v1/menus/2?meta=true`

- `fields=id,title,url` - Returns only the listed fields per item (children are always kept in nested mode).
  Example: `/wp-json/endpointy-menus/v1/menus/2?fields=id,title,url`
- `depth=2` - In nested mode, limits how many levels deep the tree goes (0 or omitted = unlimited). Handy when your front end only renders the top couple of levels.
  Example: `/wp-json/endpointy-menus/v1/menus/2?nested=true&depth=2`

Parameters can be combined, e.g. `?nested=true&meta=true&fields=id,title,url,children&depth=2`.

Every menu in the response also lists the theme `locations` it is assigned to.

Each menu item includes `path` and `is_external`. For links on your own site (same host as your home URL), `path` is the root-relative link, e.g. `/about/`, ready to hand to a front-end router. Links that are already relative, like `/about` or `#top`, are passed through unchanged. If WordPress lives in a subfolder, the path keeps it, e.g. `/blog/about/`. For links to other sites, `path` is `null` and `is_external` is `true`. Links such as `mailto:` and `tel:` also count as external.

**Settings (Settings → EndPointy Menus):**

- Response caching with a configurable lifetime (transients, auto-flushed when a menu is edited).
- Optional API-key protection via `X-API-Key` header or `api_key` query parameter.
- CORS allow-list for browser-based consumers.
- Per-IP rate limiting (requests/minute) with X-RateLimit headers and 429 responses.
- ETag / Last-Modified conditional requests returning 304 Not Modified.

**Developer hooks:**

- `endpointy_menus_item` filter - modify each formatted menu item before output.

This is useful for headless WordPress setups or any external app that needs to read your menu structure.

== Installation ==

1. Upload the `endpointy-menus` folder to your `wp-content/plugins` directory.
2. Activate **EndPointy Menus** from the Plugins screen in WordPress.
3. Ensure you have at least one menu configured under **Appearance → Menus**.

== Usage ==

Example requests:

**Get all menus:**
`https://your-site.com/wp-json/endpointy-menus/v1/menus`

**Get single menu by ID:**
`https://your-site.com/wp-json/endpointy-menus/v1/menus/2`

**Get all menu locations:**
`https://your-site.com/wp-json/endpointy-menus/v1/locations`

**Get menu by location (e.g., 'primary'):**
`https://your-site.com/wp-json/endpointy-menus/v1/locations/primary`

**Get nested menu structure:**
`https://your-site.com/wp-json/endpointy-menus/v1/menus/2?nested=true`
`https://your-site.com/wp-json/endpointy-menus/v1/locations/primary?nested=true`

Use these URLs directly from your front-end application or API client.

== Support the Developer ==

If you find this plugin useful, you can support the developer:

- Website: https://gunjanjaswal.me
- GitHub: https://github.com/gunjanjaswal/Endpointy-Menus
- Ko-fi: https://ko-fi.com/gunjanjaswal

== Contributing ==

Contributions, issues, and feature requests are welcome!
GitHub: https://github.com/gunjanjaswal/Endpointy-Menus
Issues: https://github.com/gunjanjaswal/Endpointy-Menus/issues

== Changelog ==

= 1.4.3 =
* Fix: apps that send both If-None-Match and If-Modified-Since could be told nothing had changed when the menu had. The ETag now decides.

= 1.4.2 =
* Moved the "Tested up to" value out of the main plugin file. It now lives only in readme.txt, as WordPress.org requires. No feature changes.

= 1.4.1 =
* Security: menu items that link to drafts, private posts or scheduled posts are no longer included in API responses, and excerpts of password-protected posts are left out.
* Security: the `fields` and `depth` parameters no longer create a new cache entry for every value a visitor sends.
* Fix: the API key "Generate" button now uses the browser's secure random generator.

= 1.4.0 =
* New: every menu item now has a `path` (the root-relative link for items on your own site, `null` otherwise) and an `is_external` flag. Headless front ends can route internal links without stripping the domain themselves. Both work with `fields=` and the `endpointy_menus_item` filter.
* Cached responses are cleared once after updating, so the new keys show up straight away.

= 1.3.1 =
* Tested and confirmed compatible with WordPress 7.1.4.

= 1.3.0 =
* New: a `depth` query parameter for nested menus, so you can fetch just the top levels of a tree when your front end does not need the rest.
* Every menu response now includes the theme `locations` it is assigned to, on the single-menu endpoints as well as the list.

= 1.2.0 =
* Added admin settings page under Settings → EndPointy Menus.
* Added response caching (transients) with configurable lifetime and automatic flush on menu edits.
* Added optional API-key authentication (X-API-Key header or api_key query param).
* Added configurable CORS allow-list.
* Added per-IP rate limiting with X-RateLimit headers and 429 responses.
* Added ETag / Last-Modified conditional requests (304 Not Modified).
* Added `/menus/slug/<slug>` endpoint to fetch a menu by slug.
* Added `meta=true` query parameter for description, featured image, excerpt and current flag.
* Added `fields=` query parameter to limit returned item fields.
* Added `endpointy_menus_item` filter for developers.
* Added menu item `count` to menu payloads and `menu_slug` to locations.

= 1.1.1 =
* Updated "Tested up to" to WordPress 7.0.
* Updated donation link to Ko-fi (https://ko-fi.com/gunjanjaswal).

= 1.1.0 =
* Added support for filtering menus by location.
* Added nested menu hierarchy with `nested=true` query parameter.
* Added `/locations` endpoint to list all menu locations.
* Added `/locations/<location>` endpoint to get menu by location.

= 1.0.0 =
* Initial release.
