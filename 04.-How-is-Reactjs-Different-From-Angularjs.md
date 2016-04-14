*repo: https://github.com/avocadojesus/react-command-line*
## How is Flux different from Angularjs?

Ultimately, both frameworks share a lot of similarities. Angular has many built-in classes which are essentially responsible for communicating and delegating information back to their view layer. Flux and Angular fundamentally only disagree on implementation. In Angular, all of these fixtures are built into the framework, making a simple angular hello world relatively complicated. In React, most of these complications evaporate in favor of a simple component model that can perform at all layers of the application. This can be illustrated below:

### Angularjs
* router
* controllers
* directives
* modules
* filters

### React
* components

You can see that React ships by default with much less overhead. Because of it's design, React allows you to take a very simple (but well-designed) structure and exploit it to the most complex application states. Of course, if you want to build a single page application, you will need to import your own router (many use [react-router](https://github.com/reactjs/react-router)), and if you wish to delegate actions through an event-based system, you will want to implement `flux`. Once this is done, your application will resemble an angular app in complexity.

Where react shines is in understanding that you can exploit their 2 way binding and lifecycle events without all of the extra application overhead.
