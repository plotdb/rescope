# Change Logs

## v5.1.4

 - fix bug: a library out of a bundle wasn't put into the peek window ( since v5.1.0, its exports are
   known from the bundle so it isn't run there ), so a library after it in the same `load` that uses
   it while loading failed in the peek - e.g., ctrlz reading `json0` ( "require is not defined" ),
   quill-image-plus reading `Quill`. it is now run once in the peek window when a later library in
   the batch has to be peeked.
 - test: a library using a bundled one before it in the same load, while loading.

## v5.1.3

 - fix bug: `load( libs, ctx, forceFetch = true )` refetched the code but handed back the exports of
   the previous run, so an updated library never took effect without restarting. it now runs the new
   code. the cached lib is reset only after the code arrives, so a failed refetch keeps the old one.
 - add `purge( libs )`: drop cached libs ( id, lib object or a list; all of this loader's when omitted )
   so the next `load` fetches and runs them again.
 - test: an updated library through `forceFetch` and `purge`, in both scopes.


## v5.1.2

 - fix bug: where storage is denied ( an iframe with third-party storage blocked, a page in about:blank ),
   every library loaded through the peek failed with `SecurityError: Failed to read the 'localStorage'
   property`. the peek reads each property of its window before and after running the library to find
   what it added, and reading `localStorage` / `sessionStorage` there throws. properties that throw are
   now left out of that diff ( `rsp.peek` ) - they are the platform's own.
 - test: libraries load through the peek on a page where reading `localStorage` throws.


## v5.1.1

 - fix bug: `scope: 'with'` didn't apply to a context made without a mode. `load` used the proxy it
   was given as is, and `rsp.dualContext()` / `new proxin()` build one in `default` mode - which is
   what @plotdb/block passes - so a UMD library's `window.x = ...` went to the real window ( and
   overwrote the host's ) instead of the context, and the caller got nothing. the loader's scope now
   decides: under `with`, `load` switches the proxy it is given to `with`.
 - `dualContext` takes `{mode}`.


## v5.1.0

Nothing was removed or renamed. Two defaults moved, though - the first two entries below are what
to read before upgrading.

 - **behaviour change**: a scoped library is now handed a `<script>` element of its own to be found
   by. While it runs, `document.currentScript` answers with an inert element carrying the library's
   real url, and that element stays in the document where the older
   `getElementsByTagName('script')` idiom finds it too. Libraries derive their base url this way -
   `amcharts-core.js` could not load at all without it, since `currentScript` is null inside an
   `eval` and the fallback found the page's own inline script. On by default, because `null` is not
   a neutral answer: a library that asks and gets nothing falls through to a worse heuristic or
   crashes, and one that never asks cannot tell the difference. `scriptElement: false` turns it
   off. The element's `type` is not a JS MIME type, so it is never fetched or executed, and the
   `currentScript` override is unwound as soon as the library's synchronous run ends - the host
   page's own scripts never see it. Libraries out of a bundle get one too: nothing fetches them, so
   `load` asks the registry where they would have come from. See doc/no-iframe.md.
 - **behaviour change**: the string form of `registry` ( which is also the default, `/assets/lib/` )
   built its path from `name` / `version` / `path` and ignored a lib's own `url`, while `_ref` takes
   the registry's answer over whatever the lib carried - so `new rescope!` loading `{url: '...'}`
   fetched `/assets/lib/undefined/main/index.min.js` and 404'd. A lib given a url now keeps it. A
   function registry could always express this itself and every caller of one already did
   ( `({url, name}) -> url or ...` ); this is the same rule for the form that could not.
 - no longer create an iframe just to read a pristine list of window property names. `proxin` now
   classifies the target window's own property descriptors instead, which was verified to give the
   same answer ( 1211 names against the iframe's 1192, the only platform name missed being
   `chrome`, now in `proxin.native-extra` ). loading six libraries went from 18 iframes to 6.
 - the peek window is created on demand and reused, so a page that never needs one never gets one.
 - `bundle` now records each library's export names as `prop`. a page loading such a bundle knows
   them up front, so it skips the peek entirely: no iframe, and each library runs once instead of
   twice. measured: six libraries from a bundle, zero iframes. an older rescope ignores the field
   and peeks as it always did, so bundles stay readable both ways.
 - add `scope: 'with'`. the library runs inside `with(scope)`, so every free identifier - `var`
   declarations included - resolves through the proxy. no peek, no iframe at all, and the host
   page's own globals stop leaking into scoped code ( `window.parent` no longer reaches the real
   window either ). costs library run time - roughly 3x on a `moment` format loop - so it is
   opt-in. see doc/no-iframe.md.
 - add `delivery: 'script'`. the wrapper is handed to a script element through a blob instead of
   being compiled, so CSP sees a script load rather than `eval`. combined with `scope: 'with'` or
   a bundle that carries `prop`, rescope runs with no `'unsafe-eval'` grant at all - verified under
   `nonce` + `strict-dynamic` and under `script-src 'self' 'unsafe-inline' blob:`.
 - generated wrappers now carry `//# sourceURL` and are compiled with an indirect `eval` rather
   than the `Function` constructor, which prepended a header and shifted every reported line by
   two. a library throwing from its line 4 now reports `lib.js:4:9` - the same as if it had been
   loaded with a plain `<script src>`, down to the column, and confirmed against `window.onerror`'s
   own `filename` / `lineno` / `colno` rather than against a parsed stack string. devtools
   registers it as a real source, so breakpoints survive a reload and the library's own
   sourceMappingURL resolves against the real library url rather than against a `blob:` one. what
   that map then points at is a half-step behind: line numbers match, but the wrapper's prologue
   shares the library's first line, so every column mapped on line 1 - which is every column of a
   minified file - is off by the prologue's length. see README's Source Maps section.
 - the peek's `eval` carries the same `sourceURL`. the peek runs a library *before* the wrapper
   does, so a library that throws while **loading** throws out of the peek, and that is the trace
   the caller gets - it used to name rescope's own file with no line of the library's in it.
 - fix bug: intrinsics were handed out as bound wrappers, so `global.Object === Object` was false.
   libraries fingerprint their global that way; lodash concluded it had not been given a real
   global, fell back to `Function('return this')()`, and installed itself on the host page -
   overwriting the page's own `window._` - while `load` rejected with `TypeError: Expected a
   function`. lodash now loads, in the browser and under jsdom.
 - fix bug: `_wrap` restored the host window's globals after the library's code, so a library that
   threw skipped every restore and left them blanked. the restores are in a `finally` now.
 - fix bug: `__win` was assigned without `var` in the generated wrapper, making it a global on the
   real window.
 - fix bug: `_exports` dropped `ctx` in its recursive call, so only the first library's props ever
   reached the caller's dual-context.
 - fix bug: reading a function off the proxy failed when `Reflect.get` declines to answer for a
   foreign receiver, which is how jsdom implements its interface objects.
 - fix bug: the generated wrapper continued on the same line as the library's last one, so a
   minified file ending in `//# sourceMappingURL=...` with no trailing newline had everything
   after it commented out - an unterminated `try`, or a lost `return`. found by `moment` under
   jsdom.
 - add a regression suite: `./build && npm test`. see test/README.md.

## v5.0.18

 - fix bug: forging `event.source` mutated the shared Event object, so the forged value leaked
   to every `message` listener registered after ours. libraries identifying their own iframe
   with `event.source == iframe.contentWindow` ( e.g. recaptcha ) then ignored their own
   messages and hung. the event is now left untouched and the callback gets a proxied view.
   this applies to both `addEventListener` and `onmessage`.
 - fix bug: the options argument ( capture / once / passive / signal ) of `addEventListener`
   and `removeEventListener` was dropped by the wrapper.


## v5.0.17

 - fix bug: removeEventListener isn't working, due to asymmetry in eventListener wrapper


## v5.0.16

 - fix bug: scoping caused unexpected behavior when library check `event.source == window`,
   where here `event.source` is the real window object, but `window` is our proxy object.


## v5.0.15

 - use Proxy + Reflect to replace `<<<` for preparing function attributes inaccessible due to `bind`
 - use callback mechanism to update local variable to sync members in window with local variables (rspvarsetcb)


## v5.0.14

 - extend the attr import from original function from `prototype` to all attributes.


## v5.0.13

 - in Proxy `get`, return the bound function with `prototype` updated from original value.
 - prevent declaration of variables with illegal variable names in `_wrap`.


## v5.0.12

 - remove sandbox attribute from iframe since we do need to interact between iframe and its host.


## v5.0.11

 - fix bug: strict mode workaround in the previous version doesn't work


## v5.0.10

 - workaround: cancel strict mode for correct prop parsing


## v5.0.9

 - fix bug: bundler incorrect ignores `http` protocol


## v5.0.8

 - fix bug: object set via `defineProperty` can't be reached again.


## v5.0.7

 - catch library error and provide additional information for this error in log for better debugging experience.


## v5.0.6

 - fix bug: some libs may access local vars but prepare it via global object, leading to variable not found issue.


## v5.0.5

 - fix bug: `async` in 5.0.4 is not required and causes issues.


## v5.0.4

 - fix bug: `async` feature isn't supported correctly


## v5.0.3

 - remove unnecessary log


## v5.0.2

 - fix bug: will try using `fs` once defined even in browser.


## v5.0.1

 - fix bug: `_ref` pollutes the input bid.


## v5.0.0

 - `registry` should not return Promise now, and should consider `url` parameter now.


## v4.2.3

 - fix bug: `id()` should generate path depending on the type in bid.
 - remove scoping since it's not necessary in node.js
 - audit and fix dependencies vulnerabilities


## v4.2.2

 - fix building issue
 - scope script properly


## v4.2.1

 - add missing `ns` in cache / id parser


## v4.2.0

 - restructure code for node / browser and bundler
 - upgrade / audit fix modules for vulnerability fixing


## v4.1.7

 - also consider `ns` in rescope.id


## v4.1.6

 - fix bug: self is undefined ( but should be window )


## v4.1.5

 - fix bug: semantic version pattern matching incorrect


## v4.1.4

 - add `dummy.js` for testing libraries loading without rescope
 - fix bug: `window` should be `win` for server side usage


## v4.1.3

 - add missing `@plotdb/semver`


## v4.1.2

 - fix bug: for `window` function may not be in attributes, but we check for `attr` before looking in `func`, which leads to function not found.


## v4.1.1

 - downgrade `node-fetch` back to `v2.6.7` to make it work in nodejs


## v4.1.0

 - fix bug: registry.fetch is used even if not defined.
 - default empty in version / path when building id
 - lookup acceptable versions in cache if version range provided.
 - support custom registry that return content + version directly.
 - use minimized dist file as main / browser default file
 - upgrade modules
 - patch test code to make it work with upgraded modules
 - release with compact directory structure


## v4.0.5

 - dedup in bundler
 - fix typo in id generation


## v4.0.4

 - temporarily remove `gen` from bundled code since there are bugs yet to be fixed.


## v4.0.3

 - adding a parameter for skipping ctx since bundler doesn't need to calculate exports and update ctx.


## v4.0.2 

 - fix bug: iframe context doesn't work since we never keep it result, causing multi-phase loading failed.


## v4.0.1

 - fix bug: `prop-initing` should be true once we are going to init the lib


## v4.0.0

 - rename `rescope.js` to `index.js` - remove `rescope.js` and `rescope.min.js`
 - `context` no longer pollute `window` object - a proxy for `window` is used instead.
 - support bundling, rebundling and bundle loading
 - remove ldquery dependency
 - support nodejs context


## v3.0.2

 - prevent from accessing deprecated attributes.
 - upgrade @zbryikt/template and fix test code building
 - add `index.js` and `index.min.js` to deprecated `rescope.js` and `rescope.min.js`
 - fix bug: missing var decalration in `load-in-frame`
 - use `index.js` as `main` file in package.json
 - support fetch in nodejs context
 - prepare module by checking window against existence instead of value

## v3.0.1

 - minimize js further
 - upgrade modules for test code
 - add `title` in iframe for accessibility


## v3.0.0

 - rename `set-registry` to `registry`.
 - update in-frame scope when calling `registry`.
 - align registry logic with `@plotdb/csscope` and `@plotdb/block`.
 - change from `lib` to `assets/lib` for default registry root


## v2.1.2

 - add meta charset information in iframe HTML code to prevent some browser warning;
 - add `prejs` option for injecting pre-requirement such as polyfills


## v2.1.1

 - re-enable polluting global scope with context call, but only for in-frame context.


## v2.1.0

 - support module style( `{name,version,path}` ) style url
 - support customizing `registry` for module style url


## v2.0.1

 - mutex to prevent re-entrance of `load` function between simultaneously multiple calls.


## v2.0.0

 - dont pollute global scope with context call since we can't store global scope when context calls overlap.
 - remove dependency to `@loadingio/ldquery`


## v1.1.8

 - remove unused function `_wrapper` and rename `_wrapper-alt` to `_wrapper`.
 - hide global libraries temporarily if we are going to load them in rescope.


## v1.1.7

 - add caching feature


## v1.1.6

 - make position of delegator iframe to top left 0 to prevent from visual impact of the host document.


## v1.1.5

 - make position of delegator iframe absolute to prevent from visual impact of the host document.


## v1.1.4

 - track window injection and ignore injected members from capturing in context.
 - keep window properties from iframe at initial time


## v1.1.3

 - update dist folder


## v1.1.2

 - merge local window and global window by prototype chain and `hasOwnPropery` checking, so we can both
   - check custom members from libraries.
   - provide access to window native members for libraries.


## v1.1.1

 - correctly handling promise in recursive `load` call.
 - load variables both into local scope and global scope in wrapper.
 - force global related variables in wrapper to `this`. may lead to some unwanted issue if libraries access
 - restore global session by iterating the correct object.


## v1.1.0

 - add support to loading with custom context. this is useful with multiple stages loading.


## v1.0.0

 - upgrade packages and fix vulnerabilities
 - rewrite the entire module - wrap libraries in scope to prevent failure when running asynchronous task inside library context.


## v0.2.2

 - bug fix: rejection during loading failure should be passed to rejection callback.


## v0.2.1

 - bug fix: if context function return Promise, we should wait until it resolve to discharge scope.
   - add `until-resolve` parameter in `context` for enabling this.
   - this is only for script loading procedure. 
 - add random name in delegator for identifying current scope.


## v0.2.0

 - in context, passing only the loaded libraries instead of the whole global object to callback function.


## v0.1.0

 - by default use `delegate`. calculate imported variables with `delegate`.
 - add `useDelegateLib` option for original `delegate` effect.
