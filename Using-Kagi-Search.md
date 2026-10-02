# Using Kagi Search with SearchLink

Kagi is a paid search engine and AI service that offers high‑quality web search and FastGPT answers. This guide explains how to use Kagi’s Search and FastGPT APIs from SearchLink via the `!k` and `!gpt` shortcuts.

> **Note:** Kagi’s APIs are paid services. Each search or FastGPT query consumes credits from your Kagi account.

---

## Requirements

To use Kagi with SearchLink you need:

- **A Kagi account** – sign up at `https://kagi.com`.
- **API access enabled** – currently you must email `support@kagi.com` and request access to the Search and FastGPT APIs for your account.
- **Prepaid API credits** – Search API calls are billed (e.g. around \$0.025 per search, subject to Kagi’s current pricing), and you must maintain a balance:
  - Manage credits at `https://kagi.com/settings/billing_api`.
- **An API token (Bot key)** – generate tokens at:
  - `https://kagi.com/settings/api`.

Keep your Kagi API token secret. Anyone with the token can spend your API credits.

---

## Configuring SearchLink for Kagi

SearchLink stores its configuration in `~/.config/searchlink/config.yaml` (or the legacy `~/.searchlink` file). After adding the Kagi plugin, running SearchLink once will add a commented `kagi_api_key` entry to your config.

To enable Kagi:

1. Open `~/.config/searchlink/config.yaml` in your editor.
2. Locate or add the `kagi_api_key` key.
3. Set it to your Kagi Bot API token, for example:

```yaml
# Kagi Bot API key for paid search and FastGPT
kagi_api_key: "bot_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

- If `kagi_api_key` is missing, blank, or obviously a placeholder (`xxxxxx`), SearchLink will **not** call Kagi and will fall back to DuckDuckGo behavior where possible.

---

## `!k` – Kagi web search

The `!k` search performs a Kagi web search and uses the first result.

### Basic usage

Inline form:

```markdown
[Brett Terpstra](!k brett terpstra)
```

Single‑line form:

```text
!k brett terpstra
```

Behavior:

- When `kagi_api_key` is configured:
  - SearchLink calls `https://kagi.com/api/v0/search?q=<terms>&limit=1`.
  - It takes the first result’s `url` and `title`.
  - It returns a normal Markdown link using your original link text:

  ```markdown
[Brett Terpstra](https://brettterpstra.com/ "Brett Terpstra")
  ```

- On **any error** (network issue, invalid response, API limit, etc.):
  - SearchLink logs a Kagi error and **falls back to DuckDuckGo**:
    - Effectively equivalent to `!ddg` with the same search terms.

- When `kagi_api_key` is **not configured**:
  - `!k` behaves like a DuckDuckGo search (`SL.ddg` with Google disabled), so you still get useful results without a Kagi account.

---

## `!gpt` – Kagi FastGPT embeds

The `!gpt` search uses Kagi’s FastGPT API to generate an answer and embed it directly into your document, including references.

### Basic usage

Inline form:

```markdown
[Who is Brett Terpstra](!gpt Who is Brett Terpstra)
```

Single‑line form:

```text
!gpt Who is Brett Terpstra
```

Behavior:

- When `kagi_api_key` is configured:
  - SearchLink sends a POST request to `https://kagi.com/api/v0/fastgpt` with:
    - JSON body: `{ "query": "<your query>" }`.
  - It expects a response of the form:

    ```json
    {
      "meta": { ... },
      "data": {
        "output": "Answer text...",
        "references": [
          { "title": "Title", "snippet": "...", "url": "https://example.com/" }
        ]
      }
    }
    ```

  - The result is rendered as an **embed**, not a normal link. SearchLink outputs a Markdown block like:

    ```markdown
    ### Answer for: Who is Brett Terpstra

    Brett Terpstra is a writer and developer...

    **References:**
    - [BrettTerpstra.com](https://brettterpstra.com/)
    ```

  - This is useful for inserting FastGPT answers (plus citations) into notes, blog posts, or documentation.

- When Kagi is **not configured** or returns an error:
  - `!gpt` still returns an embed, but the body explains that Kagi FastGPT is unavailable, for example:

    ```markdown
    ### Answer for: Who is Brett Terpstra

    Kagi FastGPT is not configured.
    ```

  - Your document remains valid Markdown; you just don’t get an AI‑generated answer.

---

## Costs and safety

- Every `!k` or `!gpt` search with a valid `kagi_api_key` consumes Kagi API credits according to Kagi’s current pricing.
- If you are concerned about cost:
  - Remove or comment out `kagi_api_key` to temporarily disable Kagi usage.
  - Or keep Kagi enabled only in a separate config profile if you use multiple SearchLink configurations.

SearchLink does not manage your Kagi billing; it simply calls the Kagi API with your configured token.

---

## Relationship to Google Custom Search

SearchLink already supports the **Google Custom Search API** via `!gg`/`!g` when a `google_api_key` is configured.

Kagi provides an alternative with:

- A different relevance model and ranking.
- Simple per‑query billing instead of Google’s custom search quotas.
- Integrated FastGPT answers via `!gpt`.

If you previously configured Google Custom Search but would prefer Kagi:

- You can keep both configured and choose per‑link:
  - `!gg` / `!g` – Google Custom Search (where configured).
  - `!k` – Kagi Search (with DuckDuckGo fallback if needed).
  - `!gpt` – Kagi FastGPT embed.

In the `searchlink.wiki`, this page should be:

- Linked from `_Sidebar.md` under a section like **Search Engines** or **Kagi Search**.
- Mentioned anywhere the **Google Custom Search API** is referenced, as a modern alternative for users who have a Kagi account.

