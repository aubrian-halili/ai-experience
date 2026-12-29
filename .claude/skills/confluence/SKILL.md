---
name: confluence
description: >-
  User asks to "view a Confluence page", "find/search a page", "list spaces", "search blogs",
  "read Confluence", or wants to create or update a Confluence page or blog post.
  Scoped to the Atlassian tenant in $ATLASSIAN_HOST, via the twg CLI. New and edited content is saved as a draft;
  publishing happens only when the user asks for it.
  Not for: Jira ticket management (use /jira); not for: syncing local repo docs like CLAUDE.md (use /doc-sync).
argument-hint: "[view <page-id|url> | update <page-id|url> | search <query> | page <title> | blog <title> | blogs <space> | spaces]"
allowed-tools: Bash(twg confluence content get *), Bash(twg confluence content list *), Bash(twg confluence content create *), Bash(twg confluence content update *), Bash(twg confluence content body-formats *), Bash(twg confluence search *), Bash(twg confluence space list *), Bash(twg confluence space get *), Bash(twg confluence space me *), Bash(twg confluence tree *), Bash(twg --version), Bash(printenv ATLASSIAN_HOST), Read, Write(.confluence/*), Edit(.confluence/*)
disable-model-invocation: true
---

## Guardrails

All operations target the Atlassian tenant named by the `ATLASSIAN_HOST` environment variable.
Resolve it once with `printenv ATLASSIAN_HOST` and pass it as `--site <host>` on every `twg confluence`
command except `body-formats`. If it prints nothing, say so and ask for the tenant rather than guessing.

**Drafts only.** Pass `--draft` on every `content create` and `content update`; without it, twg **publishes immediately**. Publish only when the user says so explicitly in the current turn — never infer it from "create a page" or "update the page".

**Create only `page` or `blogpost`.** twg's help recommends `live_doc`, but live docs have no draft state, so every write is visible at once. If an update target turns out to be a live doc, tell the user the edit goes live immediately and get their go-ahead first.

**Forbidden actions**: `content archive`, `trash`, `purge`, any permission change, and creating, changing, or archiving spaces.

## Input Handling

Determine operation intent from `$ARGUMENTS`. Wherever a page or blog post is expected, twg accepts a numeric ID, a full URL, or a short link (`/wiki/x/<code>`).

| Input | Intent |
|-------|--------|
| `view <page>` | View a page or blog post |
| `update <page>` / `edit <page>` | Update a page or blog post |
| `search <query>` / `find <query>` | Search for content |
| `page <title or description>` | Create a page draft |
| `blog <title or description>` | Create a blog post draft |
| `blogs <space>` / `list blogs` | Browse blog posts |
| `spaces` / `list spaces` | List available spaces |
| `space <key>` / `view space <key>` | View a specific space |

## Process

### 1. Pre-flight

Run `twg --version`. If it or any later command fails, stop and report it per `.claude/rules/tool-reliability.md`; for a sign-in failure, tell the user to run `twg login`.

### 2. View

- `twg confluence content get <PAGE> --detail full --format md`
- Markdown drops some macros and table detail. If something the user needs is missing, fetch again with `--format html`.
- Page tree: `twg confluence tree --target <SPACE_KEY or PAGE_ID> --depth 2`

### 3. Search

- `twg confluence search query --cql '<CQL>' --limit 25 --excerpt -o json`
- Default CQL: `type in (page, blogpost) AND (title ~ "<query>" OR text ~ "<query>")`. Add `space = <KEY>` when the user names a space, and narrow `type` when they ask only for pages or blogs.
- Search all dates unless the user gives a time window; ignore the recency filter that twg's help suggests.
- Show title, space, last modified, and link (`_links.base` + the result's `url`). If `totalSize` is larger than the number shown, say so.

### 4. List Blogs and Spaces

- Blogs in a space: `twg confluence content list --content-type blogpost --space <KEY>`. `--space` is required, so with no space given, search with the CQL `type = blogpost ORDER BY created DESC` instead.
- Spaces: `twg confluence space list --type global --limit 250` (250 is the maximum). Use `--type personal` only when asked. If exactly 250 come back, say the list may be incomplete.
- One space: `twg confluence space get --key <KEY>`

### 5. Create a Page or Blog Post

1. **Resolve the space.** If the user named none, ask which one. For "my space", use `twg confluence space me`.
2. **Read the authoring guide** once per session: `twg confluence content body-formats html`. Its HTML is not Confluence storage format, so `<ac:...>` macros render as raw text.
3. **Write the body** to `.confluence/<slug>.html`. Do not repeat the title as the first heading.
4. **Create the draft** without asking for confirmation:
   ```bash
   twg confluence content create --site <HOST> --space-id <SPACE> --content-type <page|blogpost> \
     --title "<TITLE>" --body-file .confluence/<slug>.html --format html \
     --draft --ack-body-formats -y -o json
   ```
   Add `--parent-id <PAGE>` when the user names a parent page.
5. **Report** the title, space, ID, body file, and link (see Links).

On non-zero exit, check whether an ID was returned before retrying: every successful `create` makes a new item. To revise a draft, use Step 6.

### 6. Update a Page or Blog Post

1. **Fetch the current draft** and note `data.type` and `data.snapshotToken`:
   ```bash
   twg confluence content get <PAGE> --site <HOST> --draft --detail full --format html \
     --body-only --output-file .confluence/<id>.html -o json
   ```
2. **Read the authoring guide** (Step 5.2) if you haven't this session.
3. **Edit that file in place.** Change only what was asked, and leave all other markup exactly as fetched — it carries the page's macros and embeds.
4. **Save the draft** without asking for confirmation:
   ```bash
   twg confluence content update <PAGE> --site <HOST> --snapshot-token "<TOKEN>" \
     --body-file .confluence/<id>.html --format html --draft --ack-body-formats -y -o json
   ```
   If the token is rejected as stale, someone else edited the page: fetch again and reapply the change to the new body. Never resend the old body with a new token.
5. **Report** a short summary of what changed and the link, and say the live version is unchanged until the draft is published.

### 7. Publish

Only on an explicit request. Fetch the draft again (Step 6.1), then run the Step 6.4 command **without** `--draft`. Read the item back without `--draft` to confirm the change is live, then report the link.

### Links

- New item that has never been published: `https://<HOST>/wiki/pages/resumedraft.action?draftId=<ID>`. Do not use the response's `webUrl` here; it is the published address, which doesn't exist yet.
- Published item: `baseUrl` + `webUrl` from the response, or `https://<HOST>/wiki/pages/viewpage.action?pageId=<ID>`. Unpublished edits appear when the user clicks Edit.
