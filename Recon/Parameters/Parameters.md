# Parameters

Discover hidden GET and POST parameters on web applications — crucial for finding injection points.

## Tools

- **[[Arjun]]** → best HTTP parameter discovery suite
- **[[ParamSpider]]** → mine params from Web Archives
- **[[x8]]** → hidden parameter discovery (Rust, fast)
- **[[parameth]]** → brute-force GET/POST params
- **[[param-miner]]** → Burp extension for hidden params (great for [[Web Cache Poisoning]])

## Workflow

1. Run [[ParamSpider]] on target → get params from archives
2. Use [[Arjun]] to brute-force hidden params
3. Test discovered params for [[XSS]], [[SQL Injection]], [[SSRF]]
