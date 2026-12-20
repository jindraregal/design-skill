# Review with screenshots

Take screenshots of the running page, not of what you think the code does. Python Playwright:

```python
from playwright.sync_api import sync_playwright

URL = "http://localhost:8000/"
SIZES = {"phone": (390, 844), "desktop": (1440, 900)}

with sync_playwright() as p:
    browser = p.chromium.launch()
    for name, (w, h) in SIZES.items():
        page = browser.new_page(viewport={"width": w, "height": h},
                                device_scale_factor=2 if name == "phone" else 1,
                                has_touch=(name == "phone"))
        errors = []
        page.on("console", lambda m: errors.append(m.text) if m.type == "error" else None)
        page.on("pageerror", lambda e: errors.append(str(e)))
        page.goto(URL, wait_until="networkidle")
        page.screenshot(path=f"shot-{name}-fold.png")
        page.screenshot(path=f"shot-{name}-full.png", full_page=True)
        overflow = page.evaluate("document.documentElement.scrollWidth > innerWidth")
        small = page.evaluate("""[...document.querySelectorAll('a,button,input,select,textarea,[role=button]')]
            .filter(e => e.offsetParent).map(e => e.getBoundingClientRect())
            .filter(r => r.width < 44 || r.height < 44).length""")
        print(name, "errors:", errors, "overflow:", overflow, "small targets:", small)
        page.close()
    browser.close()
```

For a detail view use `page.screenshot(clip={"x":..,"y":..,"width":..,"height":..})` or `locator.screenshot()` on one region.

## Reading the shots

**Whole (first look, a few seconds):**
- Where does the eye land first? It should be the main content or the primary action.
- Can you tell what this is and what to do, without reading the small text?
- Does it read as the chosen taste, or as a default template?
- Is the space balanced, or is everything crowded to the top with a dead bottom half?

**Detail (region by region):**
- Text cut off, overlapping, or wrapping one lonely word onto a new line.
- Edges that almost line up. Make them line up or clearly not.
- Spacing that is not from the scale. Uneven gaps inside one group.
- Low-contrast grey text, thin light lines that vanish on a phone.
- Icons of different weights or sizes side by side.
- Tap targets that are smaller than a fingertip or too close together.

**States:** shoot the empty, error, loading and finished states too, not just the happy one.

## Fix order

1. Tokens (colour, type size, spacing): one change fixes many places.
2. Layout of the region (grid, order, alignment).
3. A component.
4. Only then a one-off rule.

After each round of fixes take new shots and compare them with the old ones side by side. Stop when a fresh look finds nothing worth changing, not after a fixed number of rounds.
