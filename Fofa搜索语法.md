## 最多只能提取350，超出无效且浪费

server=="cloudflare"：服务器提供商是 Cloudflare。

port="443"&& port!="80"： 排除 443 和 80 端口

country=="JP"：服务器位于日本

- ASN（自治系统号）
- 阿里云（AS45102） 
- 甲骨文（AS31898） 
- DMIT（AS906）
- WAP.AC (AS198100)
- 亚马逊(AS16509)

asn!="13335" && asn!="209242"：排除 Cloudflare ip

- 单asn区

```txt
server=="cloudflare" && asn=="31898"
```

- 全部

```txt
server=="cloudflare" && port!="443" && port!="80"&& country=="JP" && (asn=="31898" || asn=="45102" || asn=="906" || asn=="198100")
```

360 QUAKE

- 但asn区

```txt
server: "cloudflare" AND asn:"31898"
```

- 全部

```txt
server: "cloudflare" AND NOT port: "443" AND NOT port: "80" AND country: "JP" AND (asn:"31898" OR asn:"45102" OR asn:"906" OR asn:"198100")
```