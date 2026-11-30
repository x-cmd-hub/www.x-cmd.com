---
url: /mod/plwr/cookbook-1.md
---

# How to screenshot a webpage

I recently needed to share some interesting sites on social media. Some sites do not recognize off-site links correctly. An image also lets people see the highlights quickly, and it is handy as a note. So I needed an easy way to export a webpage as an image and share it.

Below are three situations, and a matching way to turn a webpage into an image for each one.

## x-cmd command line: `x plwr shot`

This one is based on Playwright.

## The simplest way -- a browser extension

If you do not need batch processing, a browser extension is the simplest option.

I currently use GoFullPage.

A browser extension can also follow your browser preferences (a proxy, for example). By comparison, `x plwr shot` does not use your current browser configuration.

Before you use any browser extension, look carefully at the permissions it asks for.

## Other online converters

The sites below carry ads. Also watch your privacy.

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): advanced parameter settings
- [i2img](https://www.i2img.com/url-to-image): supports 800px, 1280px, and 1440px, and you can choose jpeg, png, or webp

Or search on your own:

- DuckDuckGo [search webpage to picture](https://duckduckgo.com/?q=webpage+to+picture)
- Bing [search webpage to picture](https://www.bing.com/search?q=webpage+to+picture)

## Other solutions I did not adopt

Not adopting them does not mean they fail or are poor. I have not tried them yet, and I have not looked further into project quality.

I think this kind of solution has to render HTML fully, so it needs a mainstream, widely used browser framework. Older or less common options run into trouble in the details.

So I did not go with CutyCapt, which is based on Qt WebKit.

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
