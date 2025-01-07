## 最多只能提取350，超出无效且浪费

server=="cloudflare"：服务器提供商是 Cloudflare。

port="443"&& port!="80"： 排除 443 和 80 端口

country=="JP"：服务器位于日本。

asn=="31898" || asn=="45102" || asn=="906" || asn=="198100"：ASN（自治系统号）阿里云（31898） 甲骨文（45102） DMIT（906）WAP.AC (198100)

asn!="13335" && asn!="209242"：排除 Cloudflare ip

```txt
server=="cloudflare" && port!="443" && port!="80"&& country=="JP" && (asn=="31898" || asn=="45102" || asn=="906" || asn=="198100") && (asn!="13335" || asn!="209242")
```

360 QUAKE

```txt
server: "cloudflare " AND NOT port: "443" AND NOT port: "80" AND country: "JP" AND (asn:"31898" AND asn:"45102" AND asn:"906" AND asn:"198100") AND (NOT asn:"13335" AND NOT asn:"209242")
```