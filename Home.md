## Related Modules

### Virtual DOM Core

* [vtree](https://github.com/Matt-Esch/vtree/) - Virtual DOM data structures.
* [virtual-hyperscript](https://github.com/Raynos/virtual-hyperscript/) - DSL for creating vtrees.

### Rendering

* [vdom](https://github.com/Matt-Esch/vdom/) - Virtual DOM diff and patch algorithm.
* [main-loop](https://github.com/Raynos/main-loop/) - Batch virtual DOM changes. Update the virtual tree at most once per request animation frame.
* [vdom-thunk](https://github.com/Raynos/vdom-thunk/) - Memoise functions returning virtual DOM nodes.
* [html-patcher](https://github.com/azer/html-patcher) - Render HTML templates using virtual-dom
* [vdom-live](https://github.com/unframework/vdom-live) - Automatically run virtual DOM rendering (with batching like [main-loop](https://github.com/Raynos/main-loop/)) by detecting page user and AJAX events (via [zone.js](https://github.com/angular/zone.js)).

### Events

* [value-event](https://github.com/Raynos/value-event/) - create event handlers that you can embed in a virtual DOM. These event handlers work with both the native DOM and `dom-delegator`.
* [dom-delegator](https://github.com/Raynos/dom-delegator/) - Embed event handlers on your virtual DOM elements without having to manage adding or removing actual event listeners.

### HTML to VDOM

* [html-to-vdom](https://github.com/TimBeyer/html-to-vdom)
* [virtual-html](https://github.com/azer/virtual-html)
* [vdom-virtualize](https://github.com/marcelklehr/vdom-virtualize/) Does not require a parser (uses browser's innerHTML). Best for browser conversion of HTML to VDOM.
* [htext-converter](http://crowdecon.com/tools/htext_converter.php) Convert any website's HTML to virtual hyperscript.
* [html2hyperscript](https://www.npmjs.com/package/html2hyperscript) Convert legacy HTML code to virtual hyperscript, preserving comments and whitespace
* [vdom-parser](https://github.com/bitinn/vdom-parser) Lightweight html to vdom module, fully tested, designed for progressive enhancement
* [dom2hscript](https://github.com/AkeemMcLennon/dom2hscript) - Frontend library for parsing HTML into hyperscript using the browser's built in parser.

### VDOM to HTML

* [virtual-dom-stringify](https://github.com/alexmingoia/virtual-dom-stringify/) (deprecated)
* [vdom-to-html](https://github.com/nthtran/vdom-to-html)

### DOM to VDOM

* [vdom-virtualize](https://github.com/marcelklehr/vdom-virtualize/) - Virtualize DOM nodes.

### Frameworks

* [Zorium](https://zorium.org/) - A CoffeeScript Web Framework
* [cycle](https://github.com/staltz/cycle) - An honestly reactive web application framework using virtual DOM and RxJS.
* [mach-react](https://github.com/rolandpoulter/mach-react) - Fast, and tiny react component implementation using virtual-dom. (Experimental)
* [mercury](https://github.com/Raynos/mercury/) - Modular front-end framework using virtual DOM.
* [angular-virtual-dom](https://github.com/teropa/angular-virtual-dom) - An experimental virtual DOM based view renderer for AngularJS
* [plastiq](https://github.com/featurist/plastiq) - A small and beautiful front-end framework with routing.
* [trifl](http://algesten.github.io/trifl/) - Views as function with routing and unidirectional data flow.
* [Dominator](https://github.com/dubiousdavid/dominator) - [ClojureScript](https://github.com/clojure/clojurescript) FRP framework inspired by [Elm](http://elm-lang.org).
* [Cape.JS](https://github.com/oiax/capejs) - A lightweight JavaScript UI library based on virtual-dom. 

### Others

* [chai-virtual-dom](https://github.com/staltz/chai-virtual-dom) - Chai assertion helpers to test virtual-dom elements.
* [hyperscript-helpers](https://github.com/ohanhi/hyperscript-helpers) - elm-html inspired helpers for writing hyperscript or virtual-hyperscript.
* [jsx-transform](https://github.com/alexmingoia/jsx-transform/) - JSX transpiler compatible with `virtual-hyperscript`.
* [vtree-select](https://www.npmjs.com/package/vtree-select) - Select virtual-dom nodes using CSS selectors.
* [virtual-stache](https://github.com/tetsuo/virtual-stache) - template engine for creating virtual trees.