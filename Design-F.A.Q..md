#### **Q**: How do I cause side-effect / re-render ?

**A**: There is no direct way to cause side-effects, it is also not recommended to call `render` manually or try to mutate components. Any side effects should be caused indirectly, more precisely by updating a cursor for the relevant piece of state, that will trigger a re-render and there for side effects both at the passed cursors level and DOM level.

#### **Q**: Does any side-effect re-renders everything, isn't that inefficient ?

**A**: In terms of model that's exactly a way to see it. Any change will re-invoke `Browser` component that will generate whole new DOM. Although it is not inefficient as it may seem, as React checks weather input to component has changed from last update & if it didn't it won't be retrogressed instead last result is reused.


#### **Q**: How to make sure I trigger only components that need to re-render ?

**A**: Since only components who's inputs have changed will be re-triggered on updates, best way to avoid useless re-renders is to pass only parts of the state that component needs to generate a DOM, any extra state will cause component to re-render if that state changes.

#### **Q**: How do update state that I don't need to render ?

**A**: Components can take a second argument, changes to which do not re-trigger component. There for you could pass in event handlers from the parent competent with access to that piece of state to modify it:

```js
const LikeButton = Component((root) => {
  const label = root.get('liked') ? 'like' : `haven't liked`;
  return DOM.p({}, [
     DOM.span(null, label), 
     Button(root.cursor('button'), {
       onClick: (_) => root.update('liked', x => !x)
     })
  ]);
});
```

As you may notice `LikeButton` will be re-rendered every time `root` cursor updates, which is where we create new `onClick` event listener, but still `Button` will only be re-triggered if `root.button` updates since event handlers
were passed as second argument changes to which do not re-trigger component. 

#### **Q**: How do I know what is being re-rendered ?

**A**: You can execute `require('omniscient').debug()` ([see docs](http://omniscientjs.github.io/api/01-omniscient-api-reference/#omniscientdebugpattern) on more details) after that you should see console output like this one:
   
```
"<Deck key=tabstrip>: render" omniscient.js:2021:27
"<Tab key=4865e852-3e23-4c57-b4dc-e01d65ade060>: render" omniscient.js:2021:27
"<Deck key=web-viewers>: render" omniscient.js:2021:27
"<WebViewer key=4865e852-3e23-4c57-b4dc-e01d65ade060>: render"
```

You can also find out why certain component were re-rendered by executing `require('omniscient').shouldComponentUpdate.debug()`. After that you should see more output in console, with messages like:

```
"<NavigationPanel key=navigation>: shouldComponentUpdate => true (cursors have changed)" omniscient.js:2021:27 
"<WindowControls key=controls>: shouldComponentUpdate => true (properties have changed)" omniscient.js:2021:27
"<NavigationControls key=navigation>: shouldComponentUpdate => true (cursors have different keys)" omniscient.js:2021:27
"< key=progressbar>: shouldComponentUpdate => true (cursors have changed)" omniscient.js:2021:27
"<Deck key=tabstrip>: shouldComponentUpdate => true (cursors have changed)" omniscient.js:2021:27
"<Tab key=4865e852-3e23-4c57-b4dc-e01d65ade060>: shouldComponentUpdate => true (cursors have changed)"
```

#### **Q**: How do I find out where time is spend:

**A**: People using react tend to use it's performance tools to get a better insight on where time is spend. It's usually gives more cleaner picture than plain profiler, please check out this page that describes how they can be used: https://facebook.github.io/react/docs/perf.html

#### **Q**: How does derived state is computed and where ?
   
**A**: In general if state can be computed out of the existing fields it's best to do so in the render function. The best place in terms of component hierarchy it's best to compute derived state at the level where state is going to be used. If two different components depend on same derived state then computation of it is best put at the first common ancestor and then passed down the flow. 

#### **Q**: How to avoid recomputing derived state on each update ?

**A**: If component generating derived state tracks big chunk of state you wind up computing derived state over and over even if input to computation function has not changed. Although such computations can be optimised to short cirquit if it's repeatedly given an equal input. You can use `require('omniscient').cached(compute)` API to decorate computation function in order to cache last input & output of the computation, that will reduce eliminate computation costs for repeated calls with same arguments.

#### **Q**: Why `.set`, `.push` or `.update` does not change my structure ?

**A**: All the application state is represented via immutable structures from [immutable.js](http://facebook.github.io/immutable-js/) any update operation returns new value without mutating existing one, similar to how operation on strings create new strings instead of changing existing one. Cursors to immutable structures are used to notify root component about updates that will trigger new render with an updated value.

#### **Q**: Can I inspect current state ?

**A**: `window.state` can be inspected to see currently rendered state in form of immutable map. Although immutable data does not have obvious structure (which would prevent most optimisations), there for inspecting `window.state.toJSON()` may be a better option for a quick look at the state.