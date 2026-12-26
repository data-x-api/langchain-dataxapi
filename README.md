# langchain-dataxapi

DataXAPI 让 LangChain 和 LangGraph 查询商品和价格、搜索结果、应用评价、招聘信息，也能搜小红书笔记和抖音视频、读公众号文章。单价见[实时接口目录](https://dataxapi.com/zh/apis/?ref=langchain)。用 DataXAPI Key 即可，无需登录目标平台。[中文说明](#中文说明)

Use [DataXAPI](https://dataxapi.com/?ref=langchain) tools in LangChain and LangGraph to find products and prices, search the web, read app reviews and job listings, or read Xiaohongshu notes, Douyin videos and WeChat Official Account articles. Check the [live catalog and unit prices](https://dataxapi.com/apis/?ref=langchain) before making a paid call.

## Installation

```bash
pip install -U langchain-dataxapi
```

Set `DATAXAPI_API_KEY` in your environment using a key from the [console](https://dataxapi.com/console/keys/?ref=langchain). Discovery works without a key.

## Quick start

Look up a synchronous endpoint, then use its ID and parameters. This example searches eBay for a mouse and prints the number of listings and the amount for the first page (from $0.0003 per call).

```python
import json
from langchain_dataxapi import DataXAPICall, DataXAPIFind

print(DataXAPIFind().invoke({"query": "ebay product search"}))
page = json.loads(
    DataXAPICall(handle_tool_error=False).invoke(
        {
            "endpoint": "ebay.products.search",
            "params": {"query": "logitech m185 wireless mouse"},
        }
    )
)
print(len(page["data"]["items"]), page["billing"]["amount"])
```

## Use in an agent

Pass the tools returned by `DataXAPIToolkit().get_tools()` to your agent. Set `endpoint_tools=False` for just the two general tools. For example, have it search Douyin for camping coffee gear, pick a video and read its comments. Limit the number of calls and pages in the agent. See the [agent integration](https://github.com/data-x-api/langchain-dataxapi/blob/main/examples/agent.py).

For synchronous calls, `params` accepts an object or JSON string. Each page is a separate call. Pass `page.next_cursor` as `cursor` for another page. Tools support `ainvoke` for asynchronous Python execution. Endpoints marked `async` in the catalog require a separate job workflow, available through the [SDK](https://dataxapi.com/docs/sdk/?ref=langchain).

Errors include a code and retry guidance. By default the agent receives text. Use `handle_tool_error=False` to raise `ToolException` before parsing the result as JSON.

## Tools

<!-- tools:start -->
| Tool | Class | What it returns | Price |
|---|---|---|---|
| `dataxapi_find` | `DataXAPIFind` | Endpoints for a need described in plain words, with price and parameters | free |
| `dataxapi_call` | `DataXAPICall` | A synchronous endpoint by ID | that endpoint's price |
| `dataxapi_xiaohongshu_notes_search` | `DataXAPIXiaohongshuNoteSearch` | Search Xiaohongshu notes by terms: title, text, author, engagement counts, images, and a link that opens | from $0.02 per call |
| `dataxapi_douyin_videos_search` | `DataXAPIDouyinVideoSearch` | Search Douyin videos by terms, a page at a time, sorted by relevance, newest or most liked and filtered by time posted: caption, author with follower count, engagement counts | from $0.02 per call |
| `dataxapi_wechat_mp_accounts_articles_list` | `DataXAPIWeChatOfficialAccountArticles` | Get a page of the articles a WeChat Official Account published, newest first: title, digest, link, time published | from $0.02 per call |
| `dataxapi_douyin_videos_comments_list` | `DataXAPIDouyinVideoComments` | Get a page of comments on a Douyin video: text, commenter, likes, reply count, time posted | from $0.002 per call |
| `dataxapi_douyin_videos_metrics` | `DataXAPIDouyinVideoMetrics` | Get a Douyin video's counts as of now, by its ID: plays and likes | from $0.002 per call |
| `dataxapi_wechat_mp_articles_get` | `DataXAPIWeChatArticle` | Get one WeChat Official Account article by its link: title, text, time published, the account's name and IDs | from $0.02 per call |
| `dataxapi_douyin_index_keywords_history` | `DataXAPIDouyinKeywordTrend` | Get the day-by-day search index and composite index of a keyword, or of one to five keywords at once, on Douyin over a date range, from the Douyin index, with the daily averages of the period, of the one before and of a year earlier | from $0.006 per call |
| `dataxapi_wechat_posts_search` | `DataXAPIWeChatSearch` | Get a page of WeChat Search results for search terms: Official Account articles and Channels videos mixed, each saying in type whether it is an article or a video; by relevance, newest or hottest, filtered by time posted, or articles only or videos only: title or description, the source account's name, time published, an article's link (with a band of reads on some), a video's likes and saves | from $0.02 per call |
| `dataxapi_wechat_channels_videos_search` | `DataXAPIWeChatChannelsVideoSearch` | Get a page of WeChat Channels videos for search terms through WeChat Search, by relevance, newest or hottest, filtered by time posted: description, the account's name and avatar, time published, likes and saves, length, cover | from $0.02 per call |
| `dataxapi_xiaohongshu_notes_comments_list` | `DataXAPIXiaohongshuNoteComments` | Get a page of top-level comments on a Xiaohongshu note by ID or link, newest first or hottest first: text, commenter, likes, reply count, time posted | from $0.02 per call |
| `dataxapi_tiktok_videos_search` | `DataXAPITikTokVideoSearch` | Search TikTok videos by keyword, 30 a page; sort by relevance, likes or time posted, and limit how recently they were posted | from $0.002 per call |
| `dataxapi_youtube_videos_transcript_get` | `DataXAPIYouTubeTranscript` | Get the transcript of a YouTube video by ID or link: the whole text and timed segments | from $0.002 per call |
<!-- tools:end -->

Live prices are on each endpoint's page at [dataxapi.com/apis](https://dataxapi.com/apis/?ref=langchain).

## Development

The Makefile provides unit tests, integration checks, lint and build targets. The catalog generator updates the named tools and price tables from the public catalog. Edit the generator for table changes.

## 中文说明

在[控制台](https://dataxapi.com/zh/console/keys/?ref=langchain)创建 Key，放进环境变量 `DATAXAPI_API_KEY`。上面的 Python 示例先用 `dataxapi_find` 找接口，再用 `dataxapi_call` 搜 eBay 在售商品。把 `query` 改成型号，在 `data.items` 里读标题、价格、币种和链接，`billing.amount` 是这次的美元金额。翻页时把 `page.next_cursor` 作为下一次的 `cursor`。

查抖音视频评论、小红书笔记或公众号文章可以直接选下表的专用工具。通用工具支持同步调用。ChatGPT 回答和引用等异步任务需要先报价再下单，见 [SDK](https://dataxapi.com/zh/docs/sdk/?ref=langchain)。

<!-- tools-zh:start -->
| 工具 | 类名 | 拿到什么 | 价格 |
|---|---|---|---|
| `dataxapi_find` | `DataXAPIFind` | 用一句话描述要的数据，列出能用的接口、价格和参数 | 免费 |
| `dataxapi_call` | `DataXAPICall` | 用接口编号加参数调用同步接口 | 按该接口的价格 |
| `dataxapi_xiaohongshu_notes_search` | `DataXAPIXiaohongshuNoteSearch` | 小红书笔记搜索 | $0.02 起 / 次 |
| `dataxapi_douyin_videos_search` | `DataXAPIDouyinVideoSearch` | 抖音视频搜索 | $0.02 起 / 次 |
| `dataxapi_wechat_mp_accounts_articles_list` | `DataXAPIWeChatOfficialAccountArticles` | 微信公众号文章列表 | $0.02 起 / 次 |
| `dataxapi_douyin_videos_comments_list` | `DataXAPIDouyinVideoComments` | 抖音视频评论 | $0.002 起 / 次 |
| `dataxapi_douyin_videos_metrics` | `DataXAPIDouyinVideoMetrics` | 抖音视频播放量 | $0.002 起 / 次 |
| `dataxapi_wechat_mp_articles_get` | `DataXAPIWeChatArticle` | 微信公众号文章详情 | $0.02 起 / 次 |
| `dataxapi_douyin_index_keywords_history` | `DataXAPIDouyinKeywordTrend` | 抖音巨量算数关键词热度趋势 | $0.006 起 / 次 |
| `dataxapi_wechat_posts_search` | `DataXAPIWeChatSearch` | 微信搜一搜综合搜索 | $0.02 起 / 次 |
| `dataxapi_wechat_channels_videos_search` | `DataXAPIWeChatChannelsVideoSearch` | 微信搜一搜视频号视频搜索 | $0.02 起 / 次 |
| `dataxapi_xiaohongshu_notes_comments_list` | `DataXAPIXiaohongshuNoteComments` | 小红书笔记评论 | $0.02 起 / 次 |
| `dataxapi_tiktok_videos_search` | `DataXAPITikTokVideoSearch` | TikTok 视频搜索 | $0.002 起 / 次 |
| `dataxapi_youtube_videos_transcript_get` | `DataXAPIYouTubeTranscript` | YouTube 视频字幕 | $0.002 起 / 次 |
<!-- tools-zh:end -->

翻页：把上一次返回的 `page.next_cursor` 作为 `cursor` 再调一次，每页单独计费。出错时工具返回一段文字，写明错误码、有没有收费、要不要重试，智能体可以据此自己改正。

## Links

- Endpoints and prices: <https://dataxapi.com/apis/?ref=langchain>
- API docs: <https://dataxapi.com/docs/?ref=langchain>
- Catalog for AI tools: <https://dataxapi.com/llms-full.txt?ref=langchain>
- Support: support@dataxapi.com

## License

MIT
