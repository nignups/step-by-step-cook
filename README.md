# Step-by-step cook

A kitchen companion for your phone, laid out as one portrait column. Paste a recipe and it is split into cooking stages, shown one at a time in big type.

- Each stage lists only the ingredients that stage needs, with the amount to use now.
- Stages with a time get a countdown timer (it uses the low end of a range, like "10–12 minutes") that rings and vibrates when done. The timer shows the time the recipe gives, such as "Recipe says 10–12 minutes".
- The screen stays awake while you cook.

## How it works

The whole app is a single file, `index.html`, with no build step.

To turn a pasted recipe into stages, the page asks Claude to read it. It does this through the `sample` capability that Claude artifacts provide (`claude.use('sample')`), so **recipe parsing only works when the page is opened as an artifact on claude.ai**. The live version is here: https://claude.ai/artifact/Sg7gcKYQ5Q6Mr4wipevv5d

If you open `index.html` directly in a browser, or host it somewhere like GitHub Pages, the page loads but shows "Claude is not available in this view" and cannot break recipes down. Running it outside claude.ai would need a different way of calling Claude, such as a small backend that calls the Claude API with your own API key.

## Ideas for later

- Scaling servings
- Unit conversion
- Saving recipes
- Other inputs: a recipe URL, photo or PDF
