Use when you need to take web [[Screenshots]] of many hosts using Chrome headless — fast, modern, and Go-based.

## 🎯 Best Scenario

- After [[httpx]] probe — visually review hundreds of live hosts
- Need a quick gallery to identify interesting admin panels, login pages

## ⚡ Quick Example

- `gowitness scan file -f urls.txt --screenshot-path ./screenshots`
- Single: `gowitness single https://target.com`

## 🔗 Related

- [[EyeWitness]] → alternative with default cred detection
- [[aquatone]] → similar visual inspection tool
- [[httpx]] → generates the input URL list
