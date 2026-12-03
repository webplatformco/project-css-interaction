# Element references in CSS: `ref-name` and `ref-scope`

Discussion: [w3c/csswg-drafts#14840](https://github.com/w3c/csswg-drafts/issues/14840)

**TL;DR:** A general way to name an element from CSS (`ref-name`), bound the visibility of that name (`ref-scope`), and point at it from any feature that needs to reference another element (via a bare `<dashed-ident>` or a `ref(<dashed-ident>)`) . A generalization of `anchor-name` / `anchor-scope`.

## Problem

CSS features increasingly need to point at *another element*. Today each one picks its own mechanism.

### Feature-specific name + scope pairs

```css
.gallery {
	anchor-scope: --track;
	timeline-scope: --track;

	> .track {
		anchor-name: --track;
		scroll-timeline-name: --track;
	}
}
```

Used by:
- Anchor positioning: `anchor-name` + `anchor-scope`
- Scroll-driven animations: `scroll-timeline-name` / `view-timeline-name` + `timeline-scope`
- Animation triggers: `timeline-trigger-name` / `event-trigger-name` + `trigger-scope`

Works well, but:
- Every new feature mints another pair.
- The same element ends up named once per feature ([#7046](https://github.com/w3c/csswg-drafts/issues/7046)).

### Feature-specific names without scope

```css
.sidebar {
	container-name: sidebar;
	view-transition-name: sidebar;
}
```

Used by:
- Container queries: `container-name`
- View transitions: `view-transition-name`
- Paged media (unimplemented in browsers): `position: running()` + `element()`, `string-set` + `string()`
- CSS Regions (defunct): `flow-into` + `flow-from`

Same problems as the pairs, without reuse across instances.

### IDs

```css
background: element(#preview);
```

Used by:
- `element()`
- Directional focus navigation (defunct): `nav-up: #toolbar`

Problems:
- Document-unique, so it breaks on the second instance of a component.
- Requires markup access.
- Cannot be set from CSS (and should not be).

### IDREF strings

```css
aria-labelledby: "title";
```

Used by the `aria-*` relationship properties as proposed in [#14534](https://github.com/w3c/csswg-drafts/issues/14534). All the [ID problems](https://github.com/whatwg/html/issues/10143).

### Fragment URLs

```css
clip-path: url(#clip);
```

Used by:
- SVG resources: `clip-path`, `mask`, `filter`, `fill`, `stroke`, `marker-*`, `offset-path`
- Paged media cross-references (unimplemented in browsers): `target-counter()`, `target-text()`

Problems:
- All the problems of IDs.
- Base URL confusion.
- Needed a special case to become tree-scoped ([#3320](https://github.com/w3c/csswg-drafts/issues/3320)).

### One primitive

The WG has already concluded that the name + scope pairs should behave identically ([#12581](https://github.com/w3c/csswg-drafts/issues/12581), [#13364](https://github.com/w3c/csswg-drafts/issues/13364)). The next step is to stop minting them: if the lookup is the same, the name can be too, and even when it isn't, the constraint can live at the resolution point.

A generic reference primitive not only unifies these disparate designs, it also upgrades them across the board to support scoping, reducing code and making it more robust. And besides improving existing consumers, it opens up new possibilities, such as:
- CSS-declared invoker relationships, e.g. making a pseudo-element an interest invoker for an HTML tooltip ([#14763](https://github.com/w3c/csswg-drafts/issues/14763)). Pseudo-elements cannot carry `interestfor`, so the target has to be named from CSS.
- Reading values from another element: `attr()`, `counter()`, `var()`, `inherit()` and style queries that take a ref. A `counter()` that takes a ref subsumes `target-counter()`. `var()` and `inherit()` are cycle-prone and would need restrictions, but are only expressible at all with a reference primitive.
- CSS-based [portals](https://react.dev/reference/react-dom/createPortal) where an element is moved to another place in the DOM tree
- `content` that can take rich content from another element

These are only examples of what a reference primitive enables. Each would need to be evaluated separately.

## Proposal

### `ref-name` and `ref-scope`

Two properties, both initial `none`, not inherited, not animatable, apply to all elements and pseudo-elements:
- `ref-name` exposes the element under one or more names.
- `ref-scope` confines the listed names (or `all`) to the element's subtree, in both directions.

Syntax:
```
ref-name:  none | <dashed-ident>#
ref-scope: none | all | <dashed-ident>#
```

Lookup:
1. Walk up the ancestor chain to the scoping element
2. Collect *all* in-scope matches for the name, in tree order
3. The consumer decides how to reduce that list:
	- **Last match:** consumers that take a single element (same as #13364), e.g. `position-anchor`
	- **All matches:** consumers that take a list. No present consumers: CSS Regions (`flow-into`) are defunct, and #14534 (`aria-owns`, `aria-labelledby` etc.) is a proposal.
	- **Consumer-specific:** consumers can restrict the candidates further, e.g. container queries only consider ancestors, and paged media only the current page. Picking among the candidates could be a keyword in [`ref()`](#the-ref-function).

Names are tree-scoped. The reference itself carries no layout or rendering requirement. Each consuming feature decides what a valid referent is (e.g. an acceptable anchor, a scroll container, a paint server) and what happens when it is not.

### The `ref()` function

Where there is no ambiguity, a bare `<dashed-ident>` will be interpreted as a reference (e.g. as the argument to `element()`). When disambiguation is required, the `ref()` function provides it:

```
<element> = ref( <dashed-ident> )
```

- Resolves to the element found by the `ref-name` lookup for that name, as above.
- Computed value is as specified.
- Resolution happens at used-value time, since the referent can change without the declaration changing.
- If nothing matches, the reference is invalid, and each consuming feature defines what that means (e.g. for `clip-path`, the same as a `url()` that matches nothing). Level 2 could add an optional fallback argument.
- Even in places where a `<dashed-ident>` is automatically a ref, an explicit `ref()` should still be allowed:
	- It can be abstracted away (e.g. into a variable) without needing to know where it will be used.
	- It gives lookup refinements one home, as a keyword after the name (e.g. `ref(--chapter first)` for the first match), instead of every consumer growing its own argument.
- Existing feature-specific names (e.g. `anchor-name`/`anchor-scope`) keep their own namespace for `<dashed-ident>` and require `ref()` to use `ref-name`/`ref-scope`. Alternatives, if we want to gradually get rid of the feature-specific names and migrate to ref-only, both with footguns:
	- Fall back to refs if a feature-specific reference is not found
	- Define `ref-name`/`ref-scope` as a shorthand of all existing feature-specific names so that setting `ref-name` or `ref-scope` also sets all the `*-name` and `*-scope`

## Examples

### Existing patterns with refs

Brief sketches of how each [existing pattern](#problem) could work under the current form of this proposal.

**Name + scope pairs.** `ref-name` / `ref-scope` replace every pair, and one name serves every feature. Triggers work the same way.

```css
position-anchor: ref(--track);
animation-timeline: scroll(ref(--track) inline);
```

**Names without scope.**

- Container queries: `@container ref(--sidebar) (inline-size > 30em)`. No new capability, since the lookup stays restricted to ancestors, but a container that is also an anchor or a timeline source needs only one name ([#7046](https://github.com/w3c/csswg-drafts/issues/7046)).
- View transitions: `view-transition-group: ref(--card)`. `view-transition-name` itself stays, since it matches an element across two states, not within one tree.
- CSS Regions: `flow-from: ref(--article)` takes all matches in tree order. `flow-into` would only take content out of the flow, not name it.
- Paged media: one name for strings and running elements.
	- `string-set` is not needed: the consumer assembles the string from the referent's text and counters.
	- `running()` only takes the element out of the flow.
	- The lookup only considers matches on the current page, and `first`, `last` etc. move into `ref()`.

```css
h1 {
	ref-name: --chapter;
}

@page {
	@top-left {
		/* Today: h1 { string-set: chapter "Chapter " counter(chapter) ": " content() } */
		content: "Chapter " target-counter(--chapter, chapter) ": " target-text(--chapter);
	}

	@top-right {
		content: element(ref(--chapter first));
	}
}
```

**IDs and fragment URLs.** The ID becomes a ref.

```css
background: element(--preview);
clip-path: ref(--clip);
```

Likewise for the defunct `nav-*` and the unimplemented `target-counter()` and `target-text()`, which no longer need a link to the target:

```css
nav-up: --toolbar;
content: target-counter(--chapter, page);
```

**IDREF strings.** If the `aria-*` properties proposed in [#14534](https://github.com/w3c/csswg-drafts/issues/14534) go ahead, they would take refs instead:

```css
aria-labelledby: --title;
aria-owns: --option; /* all matches */
```

### Use cases

#### Sortable list with drag ghost

```css
.sortable {
	ref-scope: --dragged;

	> .dragging {
		ref-name: --dragged;
		opacity: 0.4;
	}

	> .ghost {
		position: fixed;
		inset: 0 auto auto 0;
		position-anchor: ref(--dragged);
		inline-size: anchor-size(inline);
		block-size: anchor-size(block);
		translate: var(--pointer-x) var(--pointer-y);
		background: element(--dragged);
		pointer-events: none;
	}

	&:not(:has(> .dragging)) > .ghost {
		display: none;
	}
}
```

Script only toggles `.dragging` and tracks the pointer. `element()` takes an ID today, so this would otherwise need a generated ID per dragged item, and a second name (`anchor-name`) for the sizing.

#### Two features, one name

One name, two existing features that each need their own name today (`anchor-name` and `scroll-timeline-name`):

```css
@keyframes grow {
	from { scale: 0 1; }
	to { scale: 1 1; }
}

.gallery {
	position: relative;
	ref-scope: --track;

	> .track {
		ref-name: --track;
		overflow-x: auto;
	}

	> .progress {
		position: absolute;
		position-anchor: ref(--track);
		position-area: block-end;
		transform-origin: 0 50%;

		@media (prefers-reduced-motion: no-preference) {
			animation: grow linear both;
			animation-timeline: scroll(ref(--track) inline);
		}
	}
}
```

The track is both the anchor of the progress bar and the source of its scroll timeline, under a single name.

## Open questions

### Boxless referents

Some consumers need to reference elements that do not generate a box:
- **SVG resources** (`<clipPath>`, `<mask>`, `<filter>`, gradients, `<pattern>`, `<marker>`), which never render. Every fragment URL consumer needs these, as does `element()` for paint servers.
- **Invoker targets** ([#14763](https://github.com/w3c/csswg-drafts/issues/14763)): a closed popover is `display: none` until shown.
- **Hidden labels and descriptions**, if the `aria-*` properties proposed in [#14534](https://github.com/w3c/csswg-drafts/issues/14534) go ahead. This includes content in a closed `<details>` or `hidden="until-found"`, which use `content-visibility: hidden`.

Anchors, scroll containers, timelines and query containers all require a box, so they are unaffected.

How hard this is depends on where `ref-name` is declared:
- **On the boxless element itself:** not a problem. Its style is computed anyway, since that is how the UA knows it is `display: none`. This covers closed popovers, and SVG resources in a rendered `<svg>`.
- **On a descendant of a `display: none` or `content-visibility: hidden` element:** engines skip style computation for these subtrees. This covers hidden labels inside a hidden container, and SVG resources inside a hidden `<svg>` (e.g. a sprite sheet).

IDs do not have this problem: the target is found through the DOM, and only styled once it is known to be used. A ref is found *through* style, so the UA cannot know that a skipped subtree contains a match without computing style for it.

Options for descendants:
1. They are not findable. Simple, but a regression from IDs for hidden sprite sheets and hidden labels.
2. Compute `ref-name` in skipped subtrees whenever a lookup's scope includes one. Correct, but costly.

### Shadow boundaries

Names are tree-scoped, so `::part()` and `::slotted()` rules can reference names from the same stylesheet's tree.

Open:
- Whether a host can deliberately export a name.
- What Typed OM exposes for a referent in a closed tree.

### Composition

Different sources setting `ref-name` / `ref-scope` trample on each other.

- The proper solution is additive CSS ([#1594](https://github.com/w3c/csswg-drafts/issues/1594)), but that is a big lift.
- A short-term solution could be a `@ref` rule, specified separately, that connects a selector to a reference. This complicates introspection (unless it affects computed values?).
- For `ref-scope` specifically, better resolution algorithms could reduce the need for it, e.g. picking the match with the nearest common ancestor instead of the last one in the tree.

### Naming

`ref-*` vs `element-*` vs `name` / `name-scope`.

## Alternatives considered

- **Generalize `anchor-name`.** Cheapest, since it has shipped. But the name is misleading for every other consumer, it does not apply to boxless elements, and its lookup includes anchor-specific acceptability. Still an option if `anchor-name` were redefined as a legacy alias of `ref-name` with the acceptability check moved to `position-anchor`.
- **`selector(<selector>)`** ([#5811](https://github.com/w3c/csswg-drafts/issues/5811)). No answer to "relative to what", so it cannot express "the nearest instance". Reverse matching cost and `:has()`-style invalidation on every consumer.
- **Keep IDs and make them tree-scoped** (the #3320 route). Fixes shadow trees, not repetition within one tree, and still needs markup access.

## Prior art

- `anchor-name` / `anchor-scope` ([#9045](https://github.com/w3c/csswg-drafts/issues/9045)), `timeline-scope` ([#7759](https://github.com/w3c/csswg-drafts/issues/7759)), `trigger-scope`
- Unified name lookup: [#12581](https://github.com/w3c/csswg-drafts/issues/12581), [#13364](https://github.com/w3c/csswg-drafts/issues/13364)
- "Do we need container-name references?" ([#7046](https://github.com/w3c/csswg-drafts/issues/7046)): reusing one name across features
- "Unify selector functions/values" ([#5811](https://github.com/w3c/csswg-drafts/issues/5811)): `<id>` vs `element()` vs `selector()`
- Tree-scoped fragment URLs ([#3320](https://github.com/w3c/csswg-drafts/issues/3320)) and tree-scoped names in general ([#1995](https://github.com/w3c/csswg-drafts/issues/1995), [#8135](https://github.com/w3c/csswg-drafts/issues/8135), [#12090](https://github.com/w3c/csswg-drafts/issues/12090))
- GCPM `position: running(name)` + `content: element(name)`: naming an element from CSS and referencing it by ident
- GCPM `string-set` + `string(name, first | start | last | first-except)`, and the same keywords on `element()`: one name, many matches, and the consumer picks which
- CSS Regions `flow-into` / `flow-from`: one name, all matching elements, in document order
