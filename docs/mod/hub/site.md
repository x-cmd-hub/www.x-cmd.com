---
url: /mod/hub/site.md
---
# x hub site

AI Site — query Skill templates, create and manage AI-generated web pages


::: tip Hub Site Phase 2 uses a Page→Entry (incremental append) model: template (HTML/CSS) + data (entry array) + images.
Typical AI Agent workflow:
1. Run `x hub site skill ls` to get available Skill templates
2. Run `x hub site skill info <skillId>` to get the Skill's prompt (content), entrySchema, and example HTML URL
3. Generate a single-file HTML page (or a ZIP containing index.html) based on the Skill's prompt
4. (Optional) Construct a templateSchema JSON according to pageSchema and pass it via `--data`
5. Run `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` to create the Page
6. Read the Share URL from the output and present it to the user
7. Append content later with `x hub site entry add`; upload images with `x hub site media upload`; replace templates with `x hub site template update`



Notes:
- Max 5MB per template/image file; 256KB per entry JSON; 50MB per ZIP share package
- Rate limits: 10/min create page, 20/min entry/media ops, 5/min template replace
- Entry system fields (entryId/createdAt/updatedAt) are server-generated; sending them is ignored
- Template file names must be flat; `/`, `\`, `..` are forbidden
:::

::: tip ZIP file requirements: If uploading a ZIP, it must contain index.html as the entry page.
Single HTML files can be uploaded directly without zipping.
:::

::: tip The `--data` parameter in `site create` and `site template update` serves as templateSchema
(a JSON string) for page template metadata; it is optional. Entry fields are provided via

`site entry add --field key=value` and must conform to the Skill's entrySchema.
:::


## Examples

List all available Skill templates

```sh
x hub site skill ls
```

View details of Skill &lt;skillId&gt; (including prompt and schema)

```sh
x hub site skill info <skillId>
```

Create a site (Page) using a Skill template, uploading an HTML/ZIP file

```sh
x hub site create --skill <skillId> --title <title> <file>
```

List all sites

```sh
x hub site ls
```

View site details and entry count

```sh
x hub site info <siteId>
```

Append an Entry to site &lt;siteId&gt;

```sh
x hub site entry add <siteId> --field text=<hello>
```

List all entries of site &lt;siteId&gt;

```sh
x hub site entry ls <siteId>
```

Upload an image to the site, returning a relative path for use in entries

```sh
x hub site media upload <siteId> <image>
```

Replace the site template files (preserving all entry data)

```sh
x hub site template update <siteId> <file>
```

Delete site &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | Query available Skill templates. A Skill defines the AI prompt (content), page schema (pageSchema),

and entry schema (entrySchema) for a page type. Typical Skills include diaries, resumes, portfolios, etc.

You must choose a Skill before creating a Page. |
| [x hub site create](#x-hub-site-create) | Create a Page by uploading an AI-generated HTML/ZIP template file and generating a share link.

You must first choose a Skill template via `x hub site skill ls/info`.

Returns Page ID and share URL upon success. After creation, append data with `site entry add`. |
| [x hub site ls](#x-hub-site-ls) | List all Pages of the current user, returning ID, title, Skill, share URL, and last updated time |
| [x hub site info](#x-hub-site-info) | View site details, returning:
- Basic info (ID, title, Skill, share URL)
- templateSchema: page template config (only shown if set at create time)
- entryCount: total number of entries in the Page
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | Delete a site. Soft delete, the share link will be invalidated immediately. This action cannot be undone. |
| [x hub site template](#x-hub-site-template) | Manage a Page's template files (HTML/CSS, etc.). Replacing the template does not affect existing entries. |
| [x hub site entry](#x-hub-site-entry) | Manage a Page's Entries (incremental data records). Each Entry follows the Skill's entrySchema,

with skill core fields (e.g. text, mood, images) and custom fields; system fields entryId/createdAt/updatedAt are server-generated. |
| [x hub site media](#x-hub-site-media) | Manage image assets for a Page. Uploaded images return a relative path for referencing in entry images fields or templates.

Only jpeg/png/gif/webp are allowed (SVG is blocked due to XSS risk). |


### x hub site skill

Query available Skill templates. A Skill defines the AI prompt (content), page schema (pageSchema),

and entry schema (entrySchema) for a page type. Typical Skills include diaries, resumes, portfolios, etc.

You must choose a Skill before creating a Page.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | List all available Skill templates, returning Skill ID, name, description, and category |
| [x hub site skill info](#x-hub-site-skill-info) | View Skill details, returning:
- content: AI prompt that guides page generation
- schema: includes pageSchema (page config) and entrySchema (entry field constraints with required, systemFields, properties)
- exampleHtmlUrl: Example HTML URL for style reference |


### x hub site skill ls

List all available Skill templates, returning Skill ID, name, description, and category


- **Examples**:

List all available Skill templates

```sh
x hub site skill ls
```

List all Skill templates in JSON format

```sh
x hub site skill ls --json
```

- **Usage**:

```sh
x hub site skill ls
```

### x hub site skill info

View Skill details, returning:
- content: AI prompt that guides page generation
- schema: includes pageSchema (page config) and entrySchema (entry field constraints with required, systemFields, properties)
- exampleHtmlUrl: Example HTML URL for style reference


- **Examples**:

View details of &lt;skillId&gt; Skill (including AI prompt and schema)

```sh
x hub site skill info <skillId>
```

- **Usage**:

```sh
x hub site skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID (from skill ls) |


### x hub site create

Create a Page by uploading an AI-generated HTML/ZIP template file and generating a share link.

You must first choose a Skill template via `x hub site skill ls/info`.

Returns Page ID and share URL upon success. After creation, append data with `site entry add`.


- **Examples**:

Create a Page using a Skill template, uploading a template file

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Create a Page with a templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Usage**:

```sh
x hub site create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Local HTML or ZIP file path. Upload HTML directly, or pack multiple files as ZIP (must include index.html). Max 5MB. |


### x hub site ls

List all Pages of the current user, returning ID, title, Skill, share URL, and last updated time


- **Examples**:

List all sites

```sh
x hub site ls
```

List all sites in JSON format

```sh
x hub site ls --json
```

- **Usage**:

```sh
x hub site ls|list
```

### x hub site info

View site details, returning:
- Basic info (ID, title, Skill, share URL)
- templateSchema: page template config (only shown if set at create time)
- entryCount: total number of entries in the Page
- createdAt / updatedAt


- **Examples**:

View site details and entry count

```sh
x hub site info <siteId>
```

- **Usage**:

```sh
x hub site info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID (from `x hub site ls`) |


### x hub site rm

Delete a site. Soft delete, the share link will be invalidated immediately. This action cannot be undone.


- **Examples**:

Delete site &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **Usage**:

```sh
x hub site rm|delete <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |


### x hub site template

Manage a Page's template files (HTML/CSS, etc.). Replacing the template does not affect existing entries.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Replace a Page's template files (preserving all entry data). An updated templateSchema can be included.

The FormData field name is the template filename (index.html, style.css, etc.); path separators are forbidden. |


### x hub site template update

Replace a Page's template files (preserving all entry data). An updated templateSchema can be included.

The FormData field name is the template filename (index.html, style.css, etc.); path separators are forbidden.


- **Examples**:

Replace the site template, preserving entries

```sh
x hub site template update <siteId> <file>
```

Replace the template and update templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Usage**:

```sh
x hub site template update <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |
| `#2` | New template HTML/ZIP file path (index.html required). Max 5MB. |


### x hub site entry

Manage a Page's Entries (incremental data records). Each Entry follows the Skill's entrySchema,

with skill core fields (e.g. text, mood, images) and custom fields; system fields entryId/createdAt/updatedAt are server-generated.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Append an Entry to a Page. Pass fields via `--field key=value` (repeatable);

fields must conform to the Skill's entrySchema. |
| [x hub site entry ls](#x-hub-site-entry-ls) | List all entries of a Page (newest first by createdAt) |
| [x hub site entry update](#x-hub-site-entry-update) | Partially update an Entry (merged into the original). System fields (entryId/createdAt) cannot be overridden; updatedAt is refreshed. |
| [x hub site entry rm](#x-hub-site-entry-rm) | Delete an entry |


### x hub site entry add

Append an Entry to a Page. Pass fields via `--field key=value` (repeatable);

fields must conform to the Skill's entrySchema.


- **Examples**:

Append an entry with text=hello

```sh
x hub site entry add <siteId> --field text=hello
```

Append an entry with multiple fields

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Usage**:

```sh
x hub site entry add|create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |


### x hub site entry ls

List all entries of a Page (newest first by createdAt)


- **Examples**:

List all entries of the site

```sh
x hub site entry ls <siteId>
```

List entries in JSON format

```sh
x hub site entry ls --json <siteId>
```

- **Usage**:

```sh
x hub site entry ls|list <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |


### x hub site entry update

Partially update an Entry (merged into the original). System fields (entryId/createdAt) cannot be overridden; updatedAt is refreshed.


- **Examples**:

Update the mood field of the specified entry

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Usage**:

```sh
x hub site entry update <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |
| `#2` | Entry ID |


### x hub site entry rm

Delete an entry


- **Examples**:

Delete the specified entry

```sh
x hub site entry rm <siteId> <entryId>
```

- **Usage**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |
| `#2` | Entry ID |


### x hub site media

Manage image assets for a Page. Uploaded images return a relative path for referencing in entry images fields or templates.

Only jpeg/png/gif/webp are allowed (SVG is blocked due to XSS risk).


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | Upload an image to the Page, returning imageId and relative path |


### x hub site media upload

Upload an image to the Page, returning imageId and relative path


- **Examples**:

Upload an image and get the relative path

```sh
x hub site media upload <siteId> <image>
```

- **Usage**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Site ID |
| `#2` | Local image file path (jpeg/png/gif/webp), max 5MB |
