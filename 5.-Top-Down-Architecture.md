*repo: https://github.com/avocadojesus/react-command-line*
# Top Down Architecture
Because of the way data binding naturally works, the simplest model for optimal behavior is a top down approach. Another way of visualizing this is to imagine a pyramid.

### Typical Component Tree Structure
![alt component tree](https://github.com/avocadojesus/react-command-line/blob/wiki-images/public/img/component-dom-tree.png)

In any two-way data binding framework, this approach is always safest to keep consistent data across the application. This can solve problems in the long run like, for example, what happens when a component nested deep within the tree decides to update, say, a user photo. bubbling this event all the way to the top of the component tree,
