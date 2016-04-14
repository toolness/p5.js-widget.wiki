This is a [React](http://facebook.github.io/react/) tutorial for people who are already familiar with [p5.js](http://p5js.org). A basic conceptual familiarity with the [Document Object Model](https://en.wikipedia.org/wiki/Document_Object_Model) is also highly recommended: if you're unfamiliar with it, consider reading p5's [Beyond the canvas](https://github.com/processing/p5.js/wiki/Beyond-the-canvas) tutorial.

This tutorial is a riff on p5's [Get Started](http://p5js.org/get-started/) tutorial, because it's both familiar and fun.

## Your First (React) Sketch

Start out with the following HTML file:

```html
<!DOCTYPE html>
<meta charset="utf-8">
<title>React Sketch</title>
<div id="sketch"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.1/react.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.1/react-dom.js"></script>
<script src="react-sketch.js"></script>
```

And the following JS file:

```js
// react-sketch.js

var Sketch = React.createClass({
  render: function() {
    return React.createElement('svg', {
      width: '640',
      height: '480'
    }, React.createElement('circle', {
      cx: '50',
      cy: '50',
      r: '40',
      stroke: 'black',
      fill: 'white'
    }));
  }
});

ReactDOM.render(
  React.createElement(Sketch),
  document.getElementById('sketch')
);
```

Loading this page should give you a stationary circle:

<img src="http://p5js.org/img/get-started/first-sketch.png">

Let's examine the code you just wrote.

In the HTML, you're loading two libraries, React and ReactDOM. There actually used to be just one library, and the distinction between the two isn't actually completely obvious. You're welcome to [read an explanation on StackOverflow](http://stackoverflow.com/a/34114665/2422398), but it's totally fine if you skip it.

In the JS, you're doing a number of things:

1. You're calling a function called [`React.createClass()`](https://facebook.github.io/react/docs/top-level-api.html#react.createclass) and assigning its return value to a variable called `Sketch`. Here you're creating something called a React *component*, and it's the fundamental building block of React-powered programs. Components are nicely self-contained chunks of functionality that you can hook together to build awesome things.

2. You're calling a function called [`ReactDOM.render()`](https://facebook.github.io/react/docs/top-level-api.html#reactdom.render) and passing a DOM node as its second argument. This basically "injects" your React program into the web page.

The `Sketch` component has only one method called [`render()`](https://facebook.github.io/react/docs/component-specs.html#render), and it's actually a little bit like the `draw()` method of a p5 sketch, with a few notable exceptions:

* It's not called 60 times per second. In fact, it's only called whenever the **state** of the component changes. **State** is just data which uniquely determines how the component should display itself--more on that later.

* It generally doesn't call many functions itself, but rather *returns* a [React Element](https://facebook.github.io/react/docs/glossary.html#react-elements) which represents what the DOM controlled by React should look like.

Our `render()` function is calling [`React.createElement()`](https://facebook.github.io/react/docs/top-level-api.html#react.createelement), which is the primary mechanism through which React Elements are created. In our case, we're creating an [`<svg>` element](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/svg) with `width` and `height` attributes; the single child of this element is an [SVG `<circle>` element](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/circle) with `cx`, `cy`, `r`, `stroke`, and `fill` attributes. Its HTML representation looks like this:

```html
<svg width="640" height="480">
  <circle cx="50" cy="50" r="40" stroke="black" fill="white" />
</svg>
```

## JSX

It turns out that React rendering code is so peppered with calls to `React.createElement()` that its creators made some [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) for it called JSX. In JSX, the following is literally equivalent to our `Sketch` component's `render()` method:

```jsx
function render() {
  return (
    <svg width="640" height="480">
      <circle cx="50" cy="50" r="40" stroke="black" fill="white"/>
    </svg>
  );
}
```

You can read more about JSX in React's documentation on [JSX Syntax](https://facebook.github.io/react/docs/displaying-data.html#jsx-syntax). JSX isn't required to use React, but it tends to make React code read more concisely.
