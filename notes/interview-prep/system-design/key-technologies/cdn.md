# CDN

#### **Things you should know about CDNs**

1. **CDNs are not just for static assets**. While CDNs are often used to cache static assets like images, videos, and javascript files, they can also be used to cache dynamic content. This is especially useful for content that is accessed frequently, but changes infrequently. For example, a blog post that is updated once a day can be cached by a CDN.
2. **CDNs can be used to cache API responses**. If you have an API that is accessed frequently, you can use a CDN to cache the responses. This can help reduce the load on your servers and improve the performance of your API.
3. **Eviction policies**. Like other caches, CDNs have eviction policies that determine when cached content is removed. For example, you can set a time-to-live (TTL) for cached content, or you can use a cache invalidation mechanism to remove content from the cache when it changes.

#### **Examples of CDNs**

Some of the most popular CDNs are [**Cloudflare**](https://www.cloudflare.com/), [**Akamai**](https://www.akamai.com/), and [**Amazon CloudFront**](https://aws.amazon.com/cloudfront/).