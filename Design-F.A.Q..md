1. **Q**: How do I cause side-effect / re-render ?

   **A**: There is no direct way to cause side-effects, it is also not recommended to call `render` manually or try to mutate components. Any side effects should be caused indirectly, more precisely by updating a cursor for the relevant piece of state, that will trigger a re-render and there for side effects both at the passed cursors level and DOM level.

1. **Q**: How does derived state is computed and where ?
   
   **A**: In general if state can be computed out of the existing fields it's best to do so in the render function. The best place in terms of component hierarchy it's best to compute derived state at the level where state is going to be used. If two different components depend on same derived state then computation of it is best put at the first common ancestor and then passed down the flow. 