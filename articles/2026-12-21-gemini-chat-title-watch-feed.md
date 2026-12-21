# Who Gets Told Your Chat Changed: A Signed-Out Feed of Everyone's Gemini Titles

> Google's notification layer checked whether you could open a chat. It never checked whether you should receive the event saying the chat had changed.

## What Happened

On December 19, Paul Koeck, a security researcher in Vienna, published a write-up of a bug in Gemini's task-update feed. Gemini runs long tasks asynchronously; when one finishes, the browser is told through a Google service called Punctual, which streams change events over a subscription the client calls a watch. A watch matches a prefix of an object path — a typed list of values describing what changed.

Koeck noticed his own user ID sitting inside the path his browser asked to watch, and tried removing the filter. The watch opened. Updates for other people's chats started arriving, while signed out, with no cookies and no OAuth token. The whole proof of concept was four HTTP requests: a Punctual session token, a WebChannel channel ID, a watch registration, then a read on the stream. The first two only proved the same anonymous client across requests.

The access check was real, and it worked: requesting private objects while signed out returned `UNAUTHENTICATED`. But Gemini's per-user notifications were stored with their owner set to `is_public`. Including a user ID in the path made the event routable, not private. Controls confirmed it — a topic with a typo was accepted and delivered nothing, a made-up user ID was accepted and delivered nothing, and the real Gemini feed returned chat titles and IDs across accounts.

The title was not a lookup. It was a field: `objectPath.parts[2]` held *the actual text Gemini generated from the prompt*, present while the task was still `in_progress`. `parts[0]` held a stable pseudonymous identifier, so titles from different accounts lined up under the same value. Events also carried `changeTimeMicros`, a version, replay flags, and timestamps for when Spanner committed the write and a tailer picked it up. Prompts and replies were not included. Google marked the issue fixed on November 19, 70 days after the September 7 report, and paid $31,337.

## Why It Matters

The bug is a boundary error that is easy to repeat: authorization was enforced where objects are read, and assumed where events are pushed. A watch is scoped to a prefix, and the prefix lived in the client's request. Once a per-user object is marked public, the path stops being a filter and becomes a query. Four requests, no credentials, no victim interaction — a firehose.

Second, the payload is semantic. Chat titles are LLM-generated compressions of the prompt, so the feed leaked *intent*: "Vienna to Zurich by Train", "Zurich Salary After Tax", "Notice Period in Austria". Koeck pointed out that the same pseudonymous ID sat under all three, which turns topic labels into a location and an employment timeline. This is the recurring shape of metadata leaks — subject lines, notification previews, auto-generated filenames — except the model now writes the metadata, and it writes a summary that is unusually faithful. Unlinkable-looking IDs do not stay unlinkable when they persist across topics.

Third, the fix is hard to verify from outside. After November 19 the watch was still accepted, but no conversation events arrived. From a signed-out browser, "the server filters by owner now" and "the event has not happened yet" look identical. Testing an access check requires a positive control — the owner's browser — which is a lesson in verification as much as in disclosure.

## Impact

Anyone whose Gemini task produced a title update between September 7 and November 19 should assume the title — not the conversation — was visible to any anonymous client polling that feed. Sensitive prompts used as chat starters (health, salary, legal, travel dates) degrade worst, because a title is a one-line summary of exactly that sentence.

For teams building async agent products, the pattern generalizes: every subscription, webhook, and push channel is an authorization surface, and derived metadata deserves the same classification as content. Enforce ownership where an event is read, not where it is routed; default new object owners to private rather than public; and stop treating opaque per-user identifiers in a path as a privacy boundary. Koeck's closing line is the audit question worth adding to your checklist: not who can open the record, but who gets told it changed.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Paul Koeck: How I Got a Live Feed of Everyone's Gemini Chat Titles](https://paul.koeck.dev/writeups/gemini-chat-titles) | HN Discussion: [459 points, 143 comments](https://news.ycombinator.com/item?id=50980867)*
