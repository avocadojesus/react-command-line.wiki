*repo: https://github.com/avocadojesus/react-command-line*
# What is React

React is a javascript library which allows you to essentially invent your own HTML tags. It is also thought of as the `V` in the `MVC` design pattern for those who are familiar with it. This is, of course, a very simplified view of React, and does not do nearly enough justice in actually articulating what it does, but it helps some people to visualize it that way from the beginning. The power of creating your own HTML tags is in the ability to customize both the appearance and behavior of these components in a very modular fashion. In fact, React ships with several default components which allow it to replicate the entire HTML spec, so you are free to write into your code whatever you like.

``` javascript
// jquery:
$('body').append('<div class="my-component">hello world</div>')
$('.my-component').click(function(){
  alert('hello!')
})

// react:
<div
  className='my-component'
  onClick={function(){
    alert('hello!')
  }}>
  Hello World
</div>
```

Composing this way is possible through a syntax called [jsx](https://facebook.github.io/react/docs/jsx-in-depth.html). In a web browser, this code would render as invalid javascript, but our precompiler will take care of translating the `jsx` into valid javascript for us.

In addition to allowing fluid and modular composition of component architecture, react also gives us the added bonus of providing a sophisticated DOM change detection system which only repaints sections of the DOM that are necessary, as DOM manipulation is very taxing on browser resources, especially when it is frequently re-drawn.

React also ships with 2 way data binding, and trickles any changes in data to all child components that are dependent on the data. Because of the way these changes affect all regarded components, react behaves most efficiently in a system dominated by top-down architecture, much like a pyramid. At the tip of the pyramid, you would have a data store. Any changes to data happen at the top of the pyramid, and then those changes are distributed down the pyramid, which is composed entirely of components, many of which are dependent on that data to operate effectively. Enter `Flux`

## Resources
* https://facebook.github.io/react/blog/2013/06/05/why-react.html
* http://blog.andrewray.me/reactjs-for-stupid-people/