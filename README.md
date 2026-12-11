# Project Fiero

The website for Project Fiero, a 1988 Pontiac Fiero Formula that sat for 25 years and is being brought back to the road in Phoenix, Arizona.

## Pages

- **Videos** (home): search every build video from YouTube, TikTok and Instagram, plus a suggestion box
- **Story**: the car and the build
- **Build**: where the build stands and what is coming next
- **Sponsors**: current partners, what partners get and decal zones
- **Contact**: email and social links

## How it works

The whole site is one file, `index.html`, with no build step. It works on phones, tablets and computers.

To add a new video, open `index.html`, find the list that starts with `const V=[`, and add a line in the same format:

```
["YouTube","Video title","Dec 12, 2026","3:10","https://www.youtube.com/watch?v=...","search words"],
```

The suggestion box opens the visitor's email app with their idea filled in, addressed to dossbray65@gmail.com.

## Follow the build

Instagram, TikTok and YouTube: @project_fiero
