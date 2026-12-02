# little Text Format - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../integrations/migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

`little` is a representation of user-generated text with a focus on capturing non-textual information in a concise manner.

In the [Posts API](posts-api), commentary text is stored as a text string along with an array of [attributes](posts-api#mentions-and-hashtags-using-posts-commentary). `little` is a simplified replacement for this model used in the [Posts API](posts-api).

Note

Characters reserved for little elements must be escaped to be treated as plaintext. See [Text](little-text-format#text) for a list of reserved characters.

## Supported Elements

| Element Type | Purpose | Params | Example |
| --- | --- | --- | --- |
| TextElement | Represents plain text | String text | `Hello World` |
| MentionElement | Mention an entity | URN representing the entity to be mentioned. Can be a Person or Organization URN. | `@[Eddy](urn:li:person:1234)``@[Devtestco] (urn:li:organization:2414183)` |
| HashtagElement | Show a hashtag | String text | `#hashtag` |

## Supported Templates

| Template Name | Purpose | Parameters | Example |
| --- | --- | --- | --- |
| HashtagTemplate | Represents a hashtag, including the hashtag sign, which should be either '#' (U+0023) or '＃' (U+FF03). | (String hashtagSign, String hashtagValue) | `{hashtag\|#\|mytag}``{hashtag\|＃\|mytag}` |

## Example 1

# [curl](#tab/curl)
```curl
curl --location 'https://api.linkedin.com/rest/posts' \
--header 'Linkedin-Version: 202502' \
--header 'X-Restli-Protocol-Version: 2.0.0' \
--header 'Content-Type: application/json' \
--header 'Authorization: ••••••' \
--data-raw '{
 "author": "urn:li:organization:2414183",
 "commentary": "This example mentions a company @[DevtestCo](urn:li:organization:2414183) and {hashtag|\\#|MyTestTag}",
 "visibility": "PUBLIC",
 "distribution": {
   "feedDistribution": "MAIN_FEED"
 },
 "lifecycleState": "PUBLISHED"
}'
```

The above example mentions a company called DevtestCo

```json
{
   "commentary": "This example mentions a company @[DevtestCo](urn:li:organization:2414183)"
}
```

The above example also includes a hashtag for #MyTestTag using the HashtagTemplate.

```json
{
   "commentary": "This example mentions a {hashtag|\\#|MyTestTag}"
}
```

Note

- All reserved characters need to be escaped with a backslash, even if those characters are not used in one of the supported elements or templates.
- Reserved characters that need escaping are listed in the text section.

#### Sample

```text
{
   "commentary": "Hello, these are some bullet points:\n\n\\* Point 1\n\\* Point 2\n\\* Point 3"
}
```

## Language Grammar

### content

```text
content ::= LittleText+ | 'EOF' 
```

### LittleText

```text
LittleText ::= LittleElement+ 
```

### LittleElement

```text
LittleElement ::= TextElement | MentionElement | HashtagElement | HashtagTemplate 
```

### HashtagTemplate

```text
HashtagTemplate ::=  '{hashtag|' ( # | ＃) '|' Text}' 
```

### MentionElement

```text
MentionElement ::= '@' FallbackText? '(' 'Urn' ')' 
```

### Hashtag Element

```text
HashtagElement ::= '#' SINGLE_WORD 
```

### Fallback Text

Text to be rendered and displayed (e.g. in place of MentionElement URN)

```text
FallbackText ::= '[' Text ']'
```

### Text

```text
Text ::= ( NON_RESERVED_CHAR_SEQUENCES | '"\\|" | "\\{" | "\\}" | "\\@" | "\\[" | "\\]" | "\\(" | "\\)" | "\\<" | "\\>" | "\\#" | "\\\\" | "\\*" | "\\_" | "\\~"' )+ 
```

---