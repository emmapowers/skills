# UI smell baseline

What `ui-loop` reviewers judge against. A **smell** is a labelled heuristic ("possible KPI row"), always a judgement call against the page's purpose line. A project's own UI criteria file extends this baseline and overrides it.

Each smell reads _what it is_ → _the usual fix_. Score each heading the product has pages for, out of 10.

## Hierarchy

- **Flat page**: every element has the same size, weight and colour, so nothing says where to look first. → make the one thing the purpose line names dominant by muting the rest.
- **Loud labels**: a label is as heavy as the value it names. → mute the label and let the value carry the weight.
- **Buried lead**: what the purpose line names sits below or after secondary content. → move it to the top and leading side.
- **Rival actions**: two controls compete as primary, or the page's main action is not its most prominent control. → one primary per view.
- **Loud chrome**: navigation, labels, borders or toolbars draw more attention than the data. → quieten the frame.

## Content

- **Inventory**: fields, columns, sections or controls shown because they exist, not because the purpose needs them here. → remove them, or disclose them on demand.
- **KPI row**: a strip of equal number cards opens the page by habit. → lead with the figure or exception the user acts on, at the size of its importance; fold the rest into a line of text or drop them.
- **Echo**: text that repeats its neighbour: an eyebrow above a heading, a subheading that restates it, a note that explains the obvious. → delete it.
- **Ornament**: a mark that carries no information: an icon tile on every card, an emoji, a badge on every row, a stripe on a card edge, a status dot with no state. → remove it.
- **Filler copy**: words that fit any product ("Welcome back", "Manage your settings", "Submit", "Something went wrong"). → name the real object and action.

## Data

- **Bare number**: a figure with no unit, period or comparison, or with more precision than the reader uses. → answer "compared to what?" and round.
- **Ragged numbers**: a numeric column aligned left or with mixed decimals. → right-align, tabular figures, one precision.
- **Dead column**: a table column whose values repeat, stay empty, or that nobody scans. → drop it or fold it into another.
- **Chart for show**: a chart, ring or sparkline where a number or a table says as much. → keep a chart only for a pattern a number cannot show.

## Consistency

- **Local dialect**: the same kind of thing (a summary, a table, an empty state, an action row, a status) is drawn differently on two pages. → one shared component.
- **Mixed signals**: one colour, icon or badge style carries two meanings, or one meaning has two styles. → one style per meaning.

## Surface

- **Stock kit**: the component library's defaults untouched: its font, accent, radius and shadow on everything. → choose each for this product, and scale radius and elevation by role.
- **Spent accent**: the accent, or several hues, appear on so many things that colour marks nothing. → a neutral base, with colour for the one emphasis and for status.
- **Type sprawl**: many text sizes, or hierarchy by size alone. → about three sizes, then weight and colour.

## Legibility

- **Ghost control**: a control that does not read as one against its surface, or whose states look alike. → 3:1 or more against its surface.
- **Faint text**: small, light or pale text under 4.5:1 (3:1 for large text). → darken it or raise the weight.
- **Colour alone**: a state shown only by colour. → add a word or an icon.

## Layout

- **Card soup**: cards and borders around every group, or nested. → group with spacing and alignment; keep a card for an item the user acts on by itself.
- **Even spacing**: the same gap inside groups and between them. → tight inside, loose between.
- **Stranded content**: a small island in an empty viewport, or a narrow strip stretched across a wide one. → size the layout to the content.
- **Template page**: every page is the same grid of cards, whatever its task. → shape the page for the task: a queue, a list with detail, an editor.
- **Stacked desktop**: the phone page is the desktop columns in one long stack. → recompose for what the user does on a phone.
- **Small targets**: touch targets under 44 pt, or packed together. → 44 pt or more, with gaps.

## States

- **Blank state**: an empty page or a bare "No data". → say what belongs here and offer the first action.
- **Dead end**: an error or blocked state that does not say what is wrong or what to do next, or that appears far from its cause. → put it at the cause, with the problem and the way out.
- **Brittle layout**: a long name, a large number or a missing value clips, overlaps or leaves a hole. → design for short, long and missing content.

## Forms

- **Placeholder label**: hint text inside a field stands in for its label. → a visible label above the field.
- **Field grid**: fields side by side, or all one width. → one column, each field sized to its answer.
- **Stray submit**: the primary action sits away from the fields. → under them, at their leading edge.
- **Locked submit**: a disabled submit that gives no reason. → keep it enabled and say what is missing.

## Marketing pages

- **Template hero**: a centred headline with a badge above it, gradient text and a "Get started" / "Learn more" pair. → show the product and say what it does.
- **Vague promise**: a headline that fits any product. → name what it does and for whom.
- **Card trio**: three matching feature cards or numbered steps, placed by habit. → take the structure from the content.
- **Invented proof**: testimonials, logos or figures with no source. → real proof or none.

## Against the references

No smells. Score how the app stands beside its paired references.

## Not covered yet

Motion and feedback after an action: stills cannot show them. Note what a journey sequence suggests about them, unscored.
