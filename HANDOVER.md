# Mimi's Bakery - Handover Guide

This guide is for someone who has never coded before and wants to keep the website updated, including by asking AI coding tools for help.

## 1. What this website is

Mimi's Bakery is a simple website made from plain files. It does not use a database, login system, or build tool.

The live website is:

**https://suki-amalie.github.io/mimis-bakery/**

After an edit is committed to GitHub, GitHub Pages may take a little time to publish the change. Keep the live page open and refresh it after a minute or two. It can take longer sometimes.

Most of the website's menu content is stored in one file:

- `products.js` - menu categories, product names, descriptions, prices, and photos

The other important files are:

| File | Purpose |
| --- | --- |
| `index.html` | The page structure: header, menu section, About section, footer, and product popup |
| `products.js` | Product data and all Vietnamese menu text |
| `script.js` | How the category buttons, product cards, popup, and Mimi button behave |
| `style.css` | Colours, fonts, spacing, desktop/mobile layout, and animation |
| `images/` | Photos used by the website |
| `qr.html` | Tool for generating and printing QR tags |
| `README.md` | Short edit reference |


## 2. How to open the project

### Easiest method: use the live website

For a small text change, edit `products.js` directly on GitHub:

1. Open the GitHub repository.
2. Open `products.js`.
3. Select the pencil edit icon.
4. Make the change.
5. Select **Commit changes**.
6. Open https://suki-amalie.github.io/mimis-bakery/ and refresh after a minute or two.
7. If the change is not visible yet, wait a little longer and refresh again. GitHub Pages may take time to publish it.

### For local work

1. Install Visual Studio Code.
2. Install Git.
3. Open Visual Studio Code.
4. Select **Clone Repository**.
5. Paste this repository URL:
   `https://github.com/suki-amalie/mimis-bakery.git`
6. Open the cloned folder.
7. Open `index.html` in a web browser to view the local copy.


## 3. Preview a change safely

Before publishing:

1. Open the project in VS Code.
2. Open the local website in a browser.
3. Check the page on a phone-sized screen and a normal desktop browser.
4. Test:
   - every category button
   - every product card
   - the product popup
   - the Mimi button
   - photos and prices

Opening the local website only shows changes saved on that computer. To make an edit appear on the public website, commit it and push it to the repository's `main` branch (or merge its pull request into `main`). GitHub Pages then publishes the update; it may take a little while. View and refresh https://suki-amalie.github.io/mimis-bakery/ to check.

## 4. Add or change a product

The product list starts in `products.js` under:

```javascript
products: [
```

Copy an existing product block, including its curly braces, and place the copy before the closing `]`.

Example:

```javascript
{
  id: "lemon-cookies",
  category: "cookies",
  image: "images/lemon-cookies.jpg",
  focus: "50% 50%",
  price: "180.000đ",
  vi: {
    name: "Bánh quy chanh",
    desc: "Bánh quy chanh thơm, vị chua ngọt nhẹ."
  }
}
```

### Rules for product fields

| Field | What it means | Example |
| --- | --- | --- |
| `id` | Unique internal name; lower-case letters and hyphens only | `"lemon-cookies"` |
| `category` | Must match a category `id` in the `categories` list | `"cookies"` |
| `image` | Path to a photo inside `images/` | `"images/lemon-cookies.jpg"` |
| `focus` | Which part of a photo stays in the centre | `"50% 50%"` |
| `price` | Optional displayed price | `"180.000đ"` |
| `vi.name` | Product name shown on the page | `"Bánh quy chanh"` |
| `vi.desc` | Product description shown in the popup | `"Bánh quy chanh thơm."` |

An omitted `price` is allowed. It will hide the price in the popup.

Keep commas correct:

- put a comma after every field except the final field in a block
- put a comma after the block when another product follows
- do not put a comma after the final product

JavaScript syntax errors can stop every product from appearing. VS Code's Problems panel can show syntax problems.

## 5. Change a price or mark a product unavailable

To change a price, edit `price`:

```javascript
price: "180.000đ",
```

To omit a price, remove the `price` line or leave it absent.

There is no complete sold-out system in the current code. To remove a sold-out product temporarily, remove its product block or ask AI to add a supported `available: false` feature consistently. Do not assume adding `available: false` alone will work.

## 6. Add a photo

1. Put the photo in the `images/` folder.
2. Use the exact file name in the product's `image` field.
3. Prefer a `.jpg` or `.png` file.
4. Keep the photo reasonably small. Large phone photos may make the page slow.
5. If the file name contains Vietnamese letters or spaces, copy the name exactly.

Example:

```javascript
image: "images/lemon-cookies.jpg",
```

Photo names are case-sensitive on GitHub Pages. `Photo.jpg` and `photo.jpg` are different names.

## 7. Add or change a category

Categories are in `products.js` under `categories: [`.

```javascript
{ id: "cookies", emoji: "🍪", vi: "Bánh quy" }
```

For a new category:

1. Add a new category object.
2. Give it a unique lower-case `id`.
3. Set its Vietnamese display label.
4. Set each matching product's `category` to that same `id`.

Example:

```javascript
{ id: "gift-boxes", emoji: "🎁", vi: "Hộp quà" }
```

Then use `"gift-boxes"` in each gift-box product block.

## 8. Change website text

Use `index.html` for section structure and `products.js` for most visible content.

The main text in `products.js` is inside:

```javascript
ui: {
  vi: {
```

Examples:

```javascript
"hero.title": "Bánh homemade",
"hero.sub": "Bánh quy, mứt và bánh flan.",
"menu.title": "Sản phẩm",
"footer": "Làm với 🧡 tại nhà · Mimi's Bakery",
```

Do not change text in brackets such as `hero.title` unless you also update `index.html` or `script.js`.

Do not delete the quote marks or final text comma.

## 9. Change colours

Open `style.css` and edit the variables at the top under `:root`:

```css
--peach: #FBE3D3;
--cream: #FFF8F0;
--lime: #8CC63F;
--brown: #5A3A2A;
```

These values are hexadecimal colour codes. Avoid changing unrelated values until you know what each section controls.

## 10. Change layout or behavior

- `index.html`: add, remove, or rename page sections
- `style.css`: change visual layout, spacing, size, and colour
- `script.js`: change category filtering, popup behavior, and Mimi interactions

Before asking AI to add a feature, name the file and describe:

- what users should see
- what happens when they click
- whether it works on mobile
- what existing behavior must stay unchanged

Ask for small changes, not an entire rewrite.

## 11. QR page

Open `qr.html` through the real live website address, such as:

```text
https://suki-amalie.github.io/mimis-bakery/qr.html
```

Do not open it only as a local file and print the result. The QR encodes the website address it sees.

Before making printed QR tags:

1. Confirm the website address is final.
2. Generate the tag.
3. Download the PNG.
4. Print a test copy.
5. Scan it with a real phone camera.

The QR code becomes wrong if the website address later changes.

Current technical note: `qr.html` still expects `p.en.name` for product labels even though `products.js` currently defines only `vi.name`. It should be adjusted to use `p.vi.name` before relying on generated product QR labels. The project also currently has no code in `script.js` that reads `?p=<product id>` and opens that product automatically.

## 12. Git and publishing basics

Git is the system that records and publishes repository changes.

Common terms:

| Term | Meaning |
| --- | --- |
| Repository | The project folder and its history |
| Commit | A saved change with a description |
| Branch | A named line of development |
| Main | The main live branch |
| Push | Send local commits to GitHub |
| Pull | Download GitHub changes to the local computer |

Safe workflow:

1. `git pull` to get current changes.
2. Make and preview the change.
3. Test the page.
4. Commit with a short specific message.
5. Push the commit to `main`, or open a pull request and merge it into `main`.

The public website does not show local edits or unmerged pull requests. After the change reaches `main`, GitHub Pages needs time to publish it. Then refresh https://suki-amalie.github.io/mimis-bakery/ to see the update.

Example commit message:

```text
Add lemon cookie product
```

Do not run destructive Git commands such as `git reset --hard` or force-push unless the owner has explicitly approved it.

## 13. Using AI to continue development

Give the AI this context when starting a new conversation:

```text
This is a plain static website with HTML, CSS, JavaScript, and a static products.js file.
Do not introduce React, Next.js, npm, or a database unless I explicitly ask.
The main menu data is in products.js.
The page structure is in index.html.
The behavior is in script.js.
The visual styling is in style.css.
Make the smallest change that satisfies the request.
Preserve existing Vietnamese text and mobile behavior.
Before editing, inspect the relevant files.
After editing, explain what changed and how to test it.
Do not delete or rename unrelated files.
```

For a product request, use this template:

```text
Add this product to products.js:
- id: lemon-cookies
- category: cookies
- photo: images/lemon-cookies.jpg
- price: 180.000đ
- Vietnamese name: Bánh quy chanh
- Vietnamese description: Bánh quy chanh thơm, vị chua ngọt nhẹ.
Add category and product entries without changing existing items.
Then show me the exact lines to verify and how to test it.
```

For a design request:

```text
Change [specific section] in style.css.
Keep the existing layout and mobile responsiveness.
Do not change product data or behavior.
Show me a screenshot or describe exactly what changed.
```

For debugging:

```text
The page problem is: [describe it].
The problem happens on: [desktop/mobile/both].
The browser console says: [paste error].
Inspect the relevant files before editing.
Fix the root cause and keep the existing behavior.
Explain the fix in simple terms.
```

## 14. Checks before every publication

- `[ ]` There are no extra commas or missing commas in `products.js`
- `[ ]` Every category ID matches a product category
- `[ ]` Every `image` path matches an existing file exactly
- `[ ]` The product name and description are in the `vi` object
- `[ ]` Prices are correct
- `[ ]` The page loads on desktop
- `[ ]` The page loads on mobile
- `[ ]` Category filters work
- `[ ]` Product popups open and close
- `[ ]` The browser console has no JavaScript errors
- `[ ]` The GitHub commit contains only intended files
- `[ ]` The live page refreshes at https://suki-amalie.github.io/mimis-bakery/ after allowing a little time for GitHub Pages

## 15. When something is wrong

### Products do not appear

Check `products.js` for missing or extra commas, missing brackets, or an image path that does not exist.

### An image is broken

Check:

1. the file is inside `images/`
2. the capitalization matches exactly
3. the file extension matches exactly
4. the full path begins with `images/`

### Styles do not change

Confirm the browser refreshed, then test with a hard refresh. Confirm the changed CSS variable or class is in `style.css`, not another file.

### JavaScript does nothing

Open browser developer tools:

1. Press `F12`.
2. Open **Console**.
3. Read the newest red error.
4. Paste the exact error into the AI conversation.

### GitHub Pages is not updating

Check that changes were committed to the repository's published branch, usually `main`, and wait one or two minutes. Also hard-refresh the browser or open the live link in a private window.
