# groundsocial-python

A small Python client for the [Groundsocial](https://groundsocial.dev) API. One key and one credit balance give you
public posts, comments, profiles and search results from 80+ platforms (Reddit, X, TikTok, Instagram, YouTube,
LinkedIn, Hacker News, GitHub, Google, Amazon and more) as JSON, in each platform's own shape.

```bash
pip install groundsocial
```

Get a key at [groundsocial.dev](https://groundsocial.dev/app/sign-in?new=1) (100 free credits, no card) and export it:

```bash
export GROUNDSOCIAL_API_KEY=gs_live_...
```

## Usage

Every endpoint has an id like `reddit.search.posts` (or the tool name `reddit_search_posts`). Call it with its
inputs as keyword arguments:

```python
from groundsocial import Groundsocial

gs = Groundsocial()  # reads GROUNDSOCIAL_API_KEY

posts = gs.call("reddit.search.posts", q="mcp server", sort="top", t="week", limit=10)
for child in posts["data"]["children"]:
    print(child["data"]["score"], child["data"]["title"])

video = gs.call("youtube.video.transcript", id="dQw4w9WgXcQ")
stories = gs.call("hackernews.stories.get", feed="top", limit=5)
```

Path inputs (`{name}` in the path) are filled in for you. Other inputs go in the query string for GET endpoints and
in the JSON body for POST endpoints.

### Finding the right endpoint

These helpers are free and need no key:

```python
gs.find("tiktok comments on a video")  # ranked endpoints for a task
gs.resolve("https://x.com/jack/status/20")  # which endpoint reads this URL, with its inputs
gs.plan("compare two subreddits")  # a chain of calls with a cost estimate
gs.endpoints()  # every endpoint: id, method, path, credits
gs.platforms()  # every platform and its status
```

### Credits and request ids

`call_raw` returns the metering headers too:

```python
r = gs.call_raw("x.user.get", {"username": "jack"})
r.data, r.credits_charged, r.credits_remaining, r.request_id
```

### Errors

Errors raise `GroundsocialError` with the API's `code`, `message`, `hint`, `retryable` and `request_id`. Failed
calls are refunded. Codes are listed at <https://groundsocial.dev/docs/errors>.

```python
from groundsocial import GroundsocialError

try:
    gs.call("reddit.user.get", name="this-user-does-not-exist-123")
except GroundsocialError as e:
    print(e.code, e.hint, e.retryable)
```

### Async

```python
from groundsocial import AsyncGroundsocial

async with AsyncGroundsocial() as gs:
    data = await gs.call("bluesky.search.posts", q="python")
```


## Platforms

One key and one prepaid credit balance cover 80+ platforms and about 690 endpoints. The most used:

| Platform | What you can read |
|---|---|
| Reddit | Subreddits, posts with full comment trees, users, search |
| X (Twitter) | Users, posts, timelines, replies, search (beta) |
| TikTok | Profiles, videos, comments, search, transcripts |
| Instagram | Profiles, posts, reels, comments |
| YouTube | Videos, channels, comments, search, transcripts |
| LinkedIn | Public profiles, companies, posts, jobs |
| Facebook | Pages, posts and the Meta Ad Library |
| Threads, Bluesky | Profiles, posts, search |
| Hacker News, GitHub | Stories, comments, repos, users |
| Google, Bing, Web | Search results and any page as clean Markdown |
| Amazon, App Store, Google Play | Products, apps, reviews |

The full list, with the price of every endpoint in credits, is free and needs no key:
`GET https://api.groundsocial.dev/v1/platforms` ([browse it](https://groundsocial.dev/platforms)).
100 free credits on signup, no card. Failed calls are refunded.

## MCP server

The same endpoints are also a hosted MCP server at `https://api.groundsocial.dev/mcp` for Claude, Cursor, ChatGPT,
VS Code and any other MCP client. Setup: [groundsocial.dev/docs/mcp](https://groundsocial.dev/docs/mcp).

## Links

- Python tutorials for social data: https://groundsocial.dev/tutorials/python
- Docs: https://groundsocial.dev/docs
- Endpoint reference: https://groundsocial.dev/docs/api
- Other integrations: [Python](https://github.com/groundsocial/groundsocial-python),
  [JavaScript](https://github.com/groundsocial/groundsocial-js),
  [LangChain](https://github.com/groundsocial/groundsocial-langchain),
  [LlamaIndex](https://github.com/groundsocial/groundsocial-llamaindex),
  [CrewAI](https://github.com/groundsocial/groundsocial-crewai),
  [Vercel AI SDK](https://github.com/groundsocial/groundsocial-ai-sdk),
  [n8n](https://github.com/groundsocial/n8n-nodes-groundsocial),
  [agent skills](https://github.com/groundsocial/groundsocial-skills),
  [MCP](https://github.com/groundsocial/groundsocial-mcp)

## Development

```bash
pip install -e '.[test]'
pytest                                   # unit tests, plus live tests when GROUNDSOCIAL_API_KEY is set
```

## License

MIT
