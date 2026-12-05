# Runyard

**A control plane for scrapers on your own servers.**

Runyard gives your Crawlee and Apify SDK Actors an Apify-compatible API, dashboard, scheduling, storage and alerts, while they keep running on the machines you already have.

- **Your servers.** One `docker run` per machine; the runner connects outbound over a signed WebSocket. Keep storage with Runyard or in your own S3-compatible bucket.
- **No Actor rewrites.** Point the Apify SDK at Runyard with `APIFY_API_BASE_URL`; nothing else in your Actor changes.
- **Built on open source.** Runyard is the hosted layer on top of [Crawlee Cloud](https://github.com/crawlee-cloud/crawlee-cloud), which you can also [self-host](https://crawlee.cloud/docs/deployment).

Runyard is in **private beta**. Request access at **[runyard.cloud](https://runyard.cloud)**.

<sub>Runyard is not affiliated with Apify.</sub>
