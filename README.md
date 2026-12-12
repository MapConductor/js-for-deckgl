# @mapconductor/js-for-deckgl

The framework-independent half of the MapConductor deck.gl provider:
controller, overlay renderers, designs, view state and zoom/altitude
conversion, on top of deck.gl 9 (`@deck.gl/core`, `@deck.gl/layers`, `@deck.gl/geo-layers`). UI bindings add only a map view on top:
`@mapconductor/vue-for-deckgl` (and `react-for-deckgl` once it is switched over;
see `../VUE_PORT.md`).

Moved out of react-for-deckgl without behaviour changes; only `index.ts`, the
view-state file (the React hook `useDeckGLMapViewState` stays with the React binding), and `state.ts` differ.
Until react-for-deckgl is switched over, the same code exists in both places: fix bugs in both.

`./state` is an entry without deck.gl: the view state and designs only, for app
shells that create states for several providers before any map is shown (deck.gl
registers itself on `globalThis` and refuses a second version on the same page).

Apps do not install this directly; it comes with the binding package.

```shell
npm run build   # tsup (`index` and the deck.gl-free `state` entry)
npm test        # 7 node:test cases, no DOM or WebGL needed
```
