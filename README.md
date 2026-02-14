# Valentine Proposal

A cute, personalized Valentine's Day proposal page with a "running away" No button!

## How to add your photos

1. Put your image files in **this same folder** as `index.html`.
2. Name them: `photo1.jpeg`–`photo5.jpeg` (one per question page) and `photo6.jpeg` (for the Yes/success screen).
3. Or use different names and edit `index.html`: change each `src` to match your filenames.

## How to run

Just open `index.html` in your browser! Double-click it or right-click → Open With → your browser.

You can also run a simple local server if you prefer:
```bash
# Python
python -m http.server 8000

# Node (if you have npx)
npx serve .
```

Then visit http://localhost:8000

## Customize

- **Question text**: Edit the `<h1>` and `<p class="question">` in the card
- **Success message**: Edit the text inside `.success-overlay`
- **Her name**: Add it to the question! e.g. "Will you be my Valentine, [Name]?"
