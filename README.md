# Instagram API: profiles, posts and Reels, comments, hashtags and Reel transcripts

**Instagram data API · Instagram profile and follower count · Instagram posts and Reels · Instagram comments · Instagram hashtag posts · Reel transcripts.**

Examples for the [okdata](https://okdata.online/?src=gh-instagram-api) Instagram API: 29 live endpoints behind one API key, pay per call from $0.0025. No Instagram login, no cookies and no browser, so there is no account to get blocked.

[Sign up free ($0.20 of trial credit)](https://okdata.online/signup/?src=gh-instagram-api) · [All Instagram endpoints](https://okdata.online/apis/instagram/?src=gh-instagram-api) · [Use it from Claude, Cursor or any MCP client](https://okdata.online/mcp/?src=gh-instagram-api)

## Endpoints

| Endpoint | What it returns | Price | Path |
|---|---|---|---|
| [Instagram account profile](https://okdata.online/apis/instagram/users/get/?src=gh-instagram-api) | An Instagram account by handle: name, bio, followers, following, post count, verification, whether it is private, and the website and links the profile gives. | $0.005 a call | `GET /v1/instagram/get/user` |
| [Instagram account posts](https://okdata.online/apis/instagram/users/posts/list/?src=gh-instagram-api) | An account's posts, newest first, 12 a page, or its reels only: caption, likes, comments, plays, time posted, images and the other authors of a collab post. | $0.005 a call | `GET /v1/instagram/list/user_posts` |
| [Instagram post detail](https://okdata.online/apis/instagram/posts/get/?src=gh-instagram-api) | One post or reel by shortcode or link: caption, author, likes, comments and plays, images, and the other authors of a collab post. | $0.005 a call | `GET /v1/instagram/get/post` |
| [Instagram post comments](https://okdata.online/apis/instagram/posts/comments/list/?src=gh-instagram-api) | Comments on a post or reel, newest first, about 15 a page: text, commenter, likes and time posted. | $0.005 a call | `GET /v1/instagram/list/post_comments` |
| [Instagram comment replies](https://okdata.online/apis/instagram/comments/replies/list/?src=gh-instagram-api) | The replies to one comment, by the comment's ID and its post's shortcode: text, replier, likes and time posted. | $0.005 a call | `GET /v1/instagram/list/comment_replies` |
| [Instagram hashtag posts](https://okdata.online/apis/instagram/hashtags/posts/list/?src=gh-instagram-api) | Public posts under a hashtag, about 10 a page, as search engines find them: caption, author, likes, comments and time posted. Not every post under the tag, and not in time order. | $0.005 a call | `GET /v1/instagram/list/hashtag_posts` |
| [Instagram reel transcript](https://okdata.online/apis/instagram/posts/transcript/get/?src=gh-instagram-api) | What is said in a reel or video post, by shortcode or link, with timestamps. Videos up to two minutes long. | $0.005 a call | `GET /v1/instagram/get/post_transcript` |
| [Instagram account search](https://okdata.online/apis/instagram/users/search/?src=gh-instagram-api) | Find Instagram accounts by keyword, about 20 in one answer and no further pages: handle, name, avatar, verification and whether it is private. | $0.0025 a call | `GET /v1/instagram/search/users` |
| [Instagram post and reel files](https://okdata.online/apis/instagram/posts/media/get/?src=gh-instagram-api) | Where an Instagram post or reel can be downloaded, by shortcode or link: the video file (each version where several are given), every picture of a carousel at full size, the cover and length. The links expire, mostly within hours: download soon after asking. | $0.005 a call | `GET /v1/instagram/get/post_media` |
| [Instagram Reels search](https://okdata.online/apis/instagram/reels/search/?src=gh-instagram-api) | Instagram Reels matching a keyword, about 20: caption, plays, likes, comments, length, publish time and the account with its badge. | $0.022 a call | `GET /v1/instagram/search/reels` |
| [Instagram hashtag search](https://okdata.online/apis/instagram/hashtags/search/?src=gh-instagram-api) | Instagram hashtags matching a keyword, up to 55 in rank order: name, link and post count. Use the name with instagram.hashtags.posts.list for its posts. | $0.005 a call | `GET /v1/instagram/hashtags/search` |
| [Instagram posts at a place](https://okdata.online/apis/instagram/locations/posts/list/?src=gh-instagram-api) | Public Instagram posts tagged at one place, newest first, about 12 a page: caption, picture or video, likes, comments, publish time and the place name. The location ID is the number in an instagram.com/explore/locations/ link. | $0.0025 a call | `GET /v1/instagram/list/location_posts` |
| [Instagram place detail](https://okdata.online/apis/instagram/locations/get/?src=gh-instagram-api) | One Instagram place by its location ID: name, category, address, city, phone, coordinates and how many posts are tagged there. | $0.0025 a call | `GET /v1/instagram/get/location` |
| [Instagram related accounts](https://okdata.online/apis/instagram/users/related/?src=gh-instagram-api) | The accounts Instagram suggests as similar to one public account, up to about 80: username, name, picture and verification. Private accounts are left out. | $0.005 a call | `GET /v1/instagram/related/users` |
| [Instagram account stories](https://okdata.online/apis/instagram/users/stories/list/?src=gh-instagram-api) | A public account's live stories (the last 24 hours): picture or video file, length, link stickers, time posted and when it expires. People tagged in a story are left out. | $0.005 a call | `GET /v1/instagram/list/user_stories` |
| [Instagram posts tagging an account](https://okdata.online/apis/instagram/users/tagged_posts/list/?src=gh-instagram-api) | Public posts that tag one account (its Tagged tab), about 20 a page: caption, picture or video, likes, comments, time and who posted. Shows who features a brand. | $0.005 a call | `GET /v1/instagram/list/user_tagged_posts` |
| [Instagram Reels using a track](https://okdata.online/apis/instagram/music/reels/list/?src=gh-instagram-api) | The Reels that use one audio track, by its audio ID (music.audio_id of a Reel, as in instagram.com/reels/audio/<ID>/) or the audio page link, 12 a page: caption, plays, likes, comments, length and the account. | $0.0025 a call | `GET /v1/instagram/list/audio_reels` |
| [Instagram recommended Reels](https://okdata.online/apis/instagram/reels/recommended/list/?src=gh-instagram-api) | The Reels Instagram recommends to a visitor who is not signed in, 10 a page: caption, likes, comments, shares, length and the account. Plays are not in this feed. | $0.0025 a call | `GET /v1/instagram/list/recommended_reels` |
| [Instagram account reposts](https://okdata.online/apis/instagram/users/reposts/list/?src=gh-instagram-api) | The posts an account has reposted, 12 a page: each post's caption, pictures, likes, comments and its own account. Instagram shows the time only roughly, so published_at is an estimate (ext.published_approx). | $0.0025 a call | `GET /v1/instagram/list/user_reposts` |
| [Instagram story highlights](https://okdata.online/apis/instagram/users/highlights/list/?src=gh-instagram-api) | An account's story highlights (the circles under its bio): title, cover and link. id is what instagram.highlights.stories.list takes. | $0.0035 a call | `GET /v1/instagram/list/user_highlights` |
| [Instagram stories in a highlight](https://okdata.online/apis/instagram/highlights/stories/list/?src=gh-instagram-api) | The stories saved in one highlight, by highlight ID or link: picture or video file (ext.video_url), length, time posted and link stickers (ext.links). The file links expire after a while: download what you need soon. | $0.0025 a call | `GET /v1/instagram/list/highlight_stories` |
| [Instagram cities in a country](https://okdata.online/apis/instagram/cities/list/?src=gh-instagram-api) | The cities and city districts Instagram's place directory lists for a country, 96 a page: name, city ID and page link. instagram.list.city_locations takes the ID. | $0.0025 a call | `GET /v1/instagram/list/cities` |
| [Instagram places in a city](https://okdata.online/apis/instagram/cities/locations/list/?src=gh-instagram-api) | The places Instagram's place directory lists in a city, 96 a page, by city ID or city page link: name, location ID and page link. instagram.get.location and instagram.list.location_posts take the ID. | $0.0025 a call | `GET /v1/instagram/list/city_locations` |
| [Instagram places nearby](https://okdata.online/apis/instagram/locations/related/?src=gh-instagram-api) | Up to 20 places near an Instagram place, by location ID or link, in one page: name, category, coordinates, how many posts are tagged there, price range, whether it is open and a picture. | $0.0025 a call | `GET /v1/instagram/related/locations` |
| [Instagram place search](https://okdata.online/apis/instagram/locations/search/?src=gh-instagram-api) | Instagram places by name, or the places around a point, about 30 in one page: name, location ID, address and coordinates, and from a point how far each is (ext.distance). instagram.get.location and instagram.list.location_posts take the ID. | $0.005 a call | `GET /v1/instagram/search/locations` |
| [Instagram music search](https://okdata.online/apis/instagram/music/search/?src=gh-instagram-api) | Tracks in Instagram's music library by keyword, about 10 in one page: title, artist, length, cover and a link to the audio file (it expires), with explicit and lyrics flags under ext. instagram.list.audio_reels takes the ID. | $0.005 a call | `GET /v1/instagram/search/music` |
| [Instagram Explore posts](https://okdata.online/apis/instagram/explore/posts/list/?src=gh-instagram-api) | What Instagram's Explore page shows, 12 posts a page: caption, author, likes, comments, views, pictures or video and when it was posted. | $0.0025 a call | `GET /v1/instagram/list/explore_posts` |
| [Instagram account engagement](https://okdata.online/apis/instagram/users/metrics/?src=gh-instagram-api) | How a public Instagram account's latest posts perform, by handle: its name, followers and badge, and under ext the posts counted and the span they cover, posts a week, average and median likes, average comments and views, average interactions per post, the engagement rate (interactions as a percent of followers), the mix of reels, photos and carousels, when it posts (by UTC hour and weekday) and its top posts. | $0.0025 a call | `GET /v1/instagram/metrics/user` |
| [Instagram post search](https://okdata.online/apis/instagram/posts/search/?src=gh-instagram-api) | Instagram posts matching a keyword, photos, carousels and Reels alike, 10 on the first page and 20 on the next ones: caption and hashtags, publish time, plays, likes, comments and shares, every picture of a carousel, the place a post is tagged at (ext.location, by name) and the account with its follower count and badge. Reels alone: instagram.search.reels. | $0.022 a call | `GET /v1/instagram/search/posts` |

## Quick start

1. Sign up at the [okdata console](https://okdata.online/signup/?src=gh-instagram-api) with your email and copy the key that starts with `okd_`.
2. Make a call:

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/instagram/search/users" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=nike'
```

The Python version is [examples/quickstart.py](examples/quickstart.py) (standard library only, and it fetches a second page too): `python3 examples/quickstart.py`.

Every endpoint answers in the same shape: the list is in `data.items`, `page.next_cursor` goes back as `cursor` for the next page, what the call cost is in `meta.billing.amount`, and a field the platform does not provide is null with the reason in `meta.unavailable`.

## Use it from AI (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor, Windsurf, VS Code and other clients with remote MCP:

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

Then ask in plain words, for example "Instagram account search: nike". The agent uses the free `find` and `describe` tools to pick the endpoint and see its price, then `call` to fetch the data.

## FAQ

**Do I need a Instagram account?** No. The data is public content, fetched on the server; your own account is never involved.

**How is it billed?** Each endpoint has its own price, listed above for one call; endpoints billed per item count what comes back. New keys come with $0.20 of trial credit; after that you pay per call, and there is no subscription. Pricing: https://okdata.online/pricing/?src=gh-instagram-api · Billing details: https://okdata.online/docs/billing/?src=gh-instagram-api

**Why not the Instagram Graph API?** It mostly reads the business and creator accounts that connect to your app. This returns public profiles, posts, Reels and comments of any public account, with no app review.

**Can I page through results?** Each page of a list is one call: pass `page.next_cursor` back as `cursor` for the next one. A cursor stays valid for 24 hours.

**What happens when a call fails?** Every error has a fixed `code`, a `message`, and says whether you were charged (`charged`) and whether to retry (`retry`). All error codes: https://okdata.online/docs/errors/?src=gh-instagram-api

## 中文说明

**Instagram 数据 API · Instagram 账号信息 · Instagram 帖子和 Reels · Instagram 评论采集 · Instagram 话题 · Reels 字幕。**

okdata 的Instagram接口示例：29 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用登录平台账号、不用 Cookie。中文文档：https://okdata.online/zh/apis/instagram/?src=gh-instagram-api · 注册：https://okdata.online/zh/signup/?src=gh-instagram-api · 接入 AI（MCP）：https://okdata.online/zh/mcp/?src=gh-instagram-api

## License

MIT. The data comes from the okdata API; its terms apply to API use.
