# Long-Term Goals

This is where I see `elm-css` going in the long term.

**tl;dr** like [CSS Modules](https://github.com/css-modules/css-modules), except without `composes` (gzip makes it moot if you have mixins) and where you can define the styles in the same file as your view, but still compile them to a separate `.css` file. Dead code elimination means nothing `elm-css` related ends up in compiled `.js` files, just class name literals.

Now for the reasoning!

## State of the Industry

Prior to Christopher Chedeau's [presentation about "CSS in JS"](https://speakerdeck.com/vjeux/react-css-in-js) in 2014, the consensus best practice for years had been to put all your CSS in a separate .css file, with the possible exception of a few situational inline styles like a `display:none` for hiding things. And even then, you still feel like a class called `hidden` might be better.

The "separate .css file" approach has some benefits. The styles [load a lot faster](https://www.ctheu.com/2015/08/17/react-inline-styles-vs-css-stupid-benchmark/#conclusion), and once they're loaded, they get cached separately from the rest of the page—relevant when loading and viewing multiple pages. You can already use this approach in `elm-css`.

[The presentation](https://speakerdeck.com/vjeux/react-css-in-js) calls out some shortcomings of the .css file approach:

1. Global Namespace
2. Dependencies
3. Dead Code Elimination
4. Minification
5. Sharing Constants
6. Non-deterministic Resolution
7. Isolation

* Because `elm-css` lets you write stylesheets in Elm, you get dependencies and sharing constants for free.
* I was surprised how in the presentation, "Dead Code Elimination" turned out to be "Dead Code Elimination where the programmer does it by hand"—and since `elm-css` easily lets you sharing constants between view code and stylesheets, manual cleanup gets a lot easier. That said, in the future, *automatic* dead code elimination on `elm-css` stylesheets seems plausible—courtesy of a future `elm-make` release.
* `elm-css` has `namespace` to help with the Global Namespace problem, but it's not a bulletproof solution. We can do better.
* I doubt minifying classnames moves the needle for most of us, especially once the stylesheets are gzipped. At Facebook's scale, though, the traffic coefficient means that every byte shaved is a pile of money, so maybe this is a reasonable thing to consider.
* Non-deterministic resolution and Breaking Isolation could be resolved by a helper library that exposes a "safe subset" of `elm-css` where doing things like increasing specificity or breaking isolation is an error at build time.

On the other hand, the "inline styles" approach recommended by the above presentation (which you should totally watch!) has some different benefits. You can write your styles right there in your view logic rather than having to keep them in a separate file. There's a performance penalty on load, and download sizes for multiple views increase because you miss out on caching.

## Other Approaches

https://github.com/css-modules/css-modules
https://github.com/threepointone/glamor
https://github.com/styled-components/styled-components

## Reliability without Runtime Cost

The CSS spec is large, and since `elm-css` aspires to present a reliable API to it, `elm-css` has (and will always have) a lot of functions in it. This means that even assuming Dead Code Elimination, anyone who uses `elm-css` for runtime (inline) style creation will get a larger and larger JS download the more different CSS properties they use.

[ WIP ]