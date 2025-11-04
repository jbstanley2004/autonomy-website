# Autonomy Website

## Clone Attempt: Pipe Capital Site

This repository was created to clone the website at https://pipe.com/products/capital

### Current Status

The website has strong anti-bot protection measures that prevented automated cloning:

- Direct HTTP requests (curl, wget, Python requests): **Blocked with 403 Forbidden**
- WebFetch tool: **Blocked with 403**
- Playwright headless browser: **Page crashes after loading**
- Selenium: **No compatible browser binary available**

### Alternative Approaches

To get the website content, consider:

1. **Manual Download**:
   - Open https://pipe.com/products/capital in a browser
   - Right-click → "Save Page As" → "Webpage, Complete"
   - Add the downloaded files to this repository

2. **Archive.org**: Check if the page is available on the Wayback Machine

3. **Contact Pipe.com**: Request access to their content or check if they have a public API

4. **Different Approach**: Consider recreating similar functionality instead of cloning

### Repository Structure

```
.
├── README.md           # This file
├── .gitignore         # Git ignore rules
├── package.json       # Node.js dependencies (Playwright)
└── package-lock.json  # Lock file for dependencies
```

### Next Steps

Once the website content is obtained through one of the alternative methods above, it should be placed in a directory like `src/` or `public/` in this repository.
