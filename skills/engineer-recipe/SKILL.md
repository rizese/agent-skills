---
name: engineer-recipe
description: Convert a recipe into Michael Chu's "Cooking for Engineers" tabular format, with ingredients on the left and steps as bracket cells spanning the rows they combine. Invoke on /engineer-recipe, or when the user asks for a recipe "in engineer format", "as a bracket table", or "Cooking for Engineers style".
---

Turn a recipe into the tabular format from Michael Chu's *Cooking for Engineers*. It reads like a tournament bracket. Each ingredient is a row on the left, and each step is a cell to the right that spans the rows of everything it combines. The final cell spans every row.

## Get the recipe

- If the user gives a URL or has a recipe page open, read the actual ingredients and steps from the page. Don't rebuild them from memory.
- If they paste text, use that.
- Keep every quantity, cut size, time, and heat level. Reword the steps into short actions. Don't copy the source's prose.

## Build the dependency tree first

Before laying anything out, work out:

1. **Branches:** groups of ingredients prepped separately before they meet, like the dry mix, the sauce, or the toast.
2. **Joins:** the step where each ingredient or branch first meets the main line. That step is where the ingredient's row gets absorbed.
3. **Order of rows:** put ingredients that join earliest at the top, and keep each branch's ingredients next to each other. An ingredient that joins only at the end, like salt to season, goes at the bottom.

## Layout rules

These come from Chu's originals. Follow them exactly.

- **Ingredient cell:** the quantity and the ingredient in one cell, with the prep in the same cell, as in `1 lb stew beef, 1" cubes`. Don't make a separate quantity column.
- **One action per cell.** "5 min on medium-high" and "flip, cook 4 min" are two cells next to each other in the same row span, not one cell. Split compound steps like "combine, boil, cover, simmer 1½ hr".
- **Rowspan = what the step touches.** A step cell spans exactly the rows of the ingredients in the pot at that moment.
- **Bordered blank cells.** An ingredient that waits fills the gap between its name and its join with one bordered, empty, merged cell (colspan across the waiting columns). Never leave invisible or borderless gaps. The visible blank is what makes it read as a bracket.
- **Columns are dependency depth, not exact clock time.** A parallel branch, like deglazing liquid or toasting muffins, sits in the column just before the step it feeds.
- **Last cell spans all rows.** If it's tall and narrow (like "assemble" or "season and serve"), set its text vertical (`writing-mode: vertical-rl`).
- Add a title row or caption with the dish name and the yield, like "(serves 4)".

## Output

Render it as an HTML `<table>` that uses `rowspan`/`colspan`, with a solid border on every cell and a thicker outer border. Use plain styling and no fill colors.

- If an inline visual tool is available, render it inline.
- Otherwise, write a self-contained `.html` file named after the dish, like `beef-stew-engineer.html`, and tell the user where it is.
- Wrap the table in a horizontally scrollable container, because long recipes get wide.

## Check before delivering

- Count the cells in each row against the column count. Every row's cells plus the rowspans from above should equal the total number of columns.
- Each ingredient's blank cell ends exactly where its join step begins.
- No cell holds two actions.
- Every quantity and time from the source appears somewhere.

After the table, add one or two sentences, and only if they help. Point out anything the format hides, such as a step that has to reuse the same pot or happen after another one in the same column. Also point out what can be prepped during a long wait.

## Example (abridged)

```html
<table>
<tr><td>¼ cup flour</td>
  <td rowspan="3">toss to coat</td>
  <td rowspan="4">brown in batches</td>
  <td rowspan="6">combine, boil</td>
  <td rowspan="6">simmer 1½ hr</td>
  <td rowspan="7" style="writing-mode:vertical-rl">season and serve</td></tr>
<tr><td>¼ tsp pepper</td></tr>
<tr><td>1 lb beef, 1" cubes</td></tr>
<tr><td>5 tsp oil</td><td></td></tr>
<tr><td>1 cup red wine</td><td colspan="2" rowspan="2"></td></tr>
<tr><td>3½ cups broth</td></tr>
<tr><td>2 tsp salt</td><td colspan="4"></td></tr>
</table>
```
