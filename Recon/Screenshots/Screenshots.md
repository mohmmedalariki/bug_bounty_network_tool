# Screenshots

Take screenshots of web assets to visually identify interesting targets quickly.

## Tools

- **[[gowitness]]** → Go-based, Chrome headless (best modern choice)
- **[[EyeWitness]]** → screenshots + headers + default creds
- **[[aquatone]]** → visual inspection across many hosts
- **[[screenshoteer]]** → CLI screenshots + mobile emulation
- **[[WitnessMe]]** → screenshots with Pyppeteer
- **[[eyeballer]]** → AI-based screenshot analysis (CNN)
- **[[scrying]]** → RDP + web + VNC screenshots
- **[[Depix]]** → recover passwords from pixelated screenshots
- **[[httpscreenshot]]** → mass screenshot grabber

## Workflow

1. Feed [[httpx]] output → [[gowitness]] or [[aquatone]]
2. Review screenshots to prioritize interesting targets
3. Use [[eyeballer]] to auto-classify screenshots at scale
