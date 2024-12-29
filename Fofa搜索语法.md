server=="cloudflare"：服务器提供商是 Cloudflare。

port=="443"：服务器使用的是 443 端口（通常是 HTTPS）。

country=="JP"：服务器位于日本。

asn=="31898" || asn=="45102" || asn=="906"：ASN（自治系统号）是 31898、45102 或 906。

asn!="13335" && asn!="209242"：排除 ASN 为 13335 和 209242 的服务器

```
server=="cloudflare" && port=="443" && country=="JP" && (asn=="31898" || asn=="45102" || asn=="906") && asn!="13335" && asn!="209242"
```