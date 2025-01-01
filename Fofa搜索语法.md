server=="cloudflare"：服务器提供商是 Cloudflare。

port=="443"：服务器使用的是 443 端口（通常是 HTTPS）。

country=="JP"：服务器位于日本。

asn=="31898" || asn=="45102" || asn=="906"：ASN（自治系统号）阿里云（31898） 甲骨文（45102） DMIT（906）

asn!="13335" && asn!="209242"：排除 Cloudflare ASN

header="Forbidden" 带有Forbidden字段

```txt
server=="cloudflare" && header="Forbidden" && port=="443" && country=="JP" && (asn=="31898" || asn=="45102" || asn=="906") && asn!="13335" && asn!="209242"
```

```txt
server=="cloudflare" && header!="Forbidden" && port!="443" && port!="80" && country=="JP" && (asn=="31898" || asn=="45102" || asn=="906") && asn!="13335" && asn!="209242"
```