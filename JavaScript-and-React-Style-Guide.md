Airbnb has written a really nice style guide for ES6 here. We follow Airbnb's JavaScript style guide, with some special additional conventions for React code in future.

#### Importing

**Alignment of Import Statements**

Do not align the `from <package>` in `import` statements as they are troublesome to realign when new `import` statements are added and do not serve much purpose besides aesthetics.

```
// Bad
import _        from 'lodash';
import $        from 'jquery';
import React    from 'react';
import Router   from 'react-router';

// Good
import _ from 'lodash';
import $ from 'jquery';
import React from 'react';
import Router from 'react-router';
```

## React

#### Classes 

**Component Naming**

Component class names should always begin with an upper case character. React expects elements starting with a lower case character to be built-in HTML elements and will throw an error if your component starts with one.

```
// Bad
class myComponent extends React.Component {

// Good
class MyComponent extends React.Component {
```

**File Naming**

File names for components should be in CamelCase and follows the class name (JS) of the component such as `MyComponent.jsx` and not `my-component.jsx`.

**Methods Ordering**

Methods should generally be ordered by the following:

- `constructor`
- Lifecycle methods in order of first to last
- Custom methods
- `render`
- `props` and `context`

```
class MyComponent extends React.Component {
  constructor: function () {}
  componentWillMount : function () {}
  componentWillUnmount : function () {}
  handleButtonClick : function () {}
  myCustomMethod: function () {}
  render : function () {}
});

MyComponent.propTypes = {};
MyComponent.defaultProps = {};
MyComponent.contextTypes = {};
```

**Declaring Props**

Always define the component's props in a `propTypes` object. This makes it easy to quickly see all of the props that are used in the component, gives the reader an idea of what the component does, and adds validation to incoming props on a new instance. Comment these `props` generously and alphabetize them if there are many.

**Render Comes Last**

The `render` method should always be last - this way you can easily find it by scrolling to the bottom of the file.

**Method Naming**

Event handlers should be named as `handle{EventName}`. Props that pass event handlers should be named as `on{EventName}`.

```
handleButtonClick : function () {}

<Component onButtonClick={this.handleButtonClick.bind(this)} />
```

#### Refs

**Refs Naming Convention**

React docs use camelCase for naming of `ref`.

```
// Bad
<InputForm ref="driver_name" driver={someObj} />
<InputForm ref="driver-name" driver={someObj} />

// Good
<InputForm ref="driverName" driver={someObj} />
```

#### JSX

**Double Quotes for Attributes**

Following the convention of HTML, we use double quotes `"` for attribute strings in JSX.

```
// Bad
<p className='content'>This is some text.</p>

// Good
<p className="content">This is some text.</p>
```

**Enclose user-defined Props in braces**

User-defined props should be passed into the component by wrapping in `{}` even if they are strings. This way, we can easily identify which props are user-defined and which are standard HTML attributes. Also, `count={'1'}` and `count={1}` makes a difference when compiled into JS, the former compiles into `{count: "1"}` while the latter compiles into `{count: 1}`.

```
// Bad
<MyComponent statusText="content"/>
 
// Good
<MyComponent statusText={'content'}/>
```

**camelCase for Props**

`props` can also be seen as attributes, and the convention set by React is to use camelCase for JSX attributes.

```
// Bad
<MyComponent status-text="content"/>

// Good
<MyComponent statusText="content"/>
```

**Using JS in JSX**

Statements wrapped in braces are considered JavaScript and hence should adhere to the JS conventions. There should not be spaces before and after the opening and closing braces `{`, `}`.

```
// Bad - no double quotes in JS and spaces around { }
<p> { I18n.t("translation.for.text") } </p>

// Good
<p>{I18n.t('translation.for.text')}</p>
```

**Naming Convention of id**

Following the CSS convention of hyphen-delimiters for CSS selectors in `id` and `class`, JSX `id` will also be delimited with hyphens.

```
// Bad
<InputForm ref="driver_name" id="driverName" />
<InputForm ref="driver_name" id="driver_name" />

// Good
<InputForm ref="driver_name" id="driver-name" />
```

**JSX as a Variable or Return Value**

JSX variables should be wrapped in parentheses regardless of number of lines.

```
// Multi-line example
var multilineJsx = (
  <header>
    <Logo />
    <Nav />
  </header>
);

// Single-line example
var singleLineJsx = (
  <h1>Simple JSX</h1>;
);
```

**Self-Closing Tags**

Components without children should simply close themselves.

```
// Bad
<Logo></Logo>

// Good
<Logo />
```

**Formatting Attributes**

For elements with attributes that cannot fit into a single line, a cleaner and easier indentation would be to indent each attribute on a separate line as opposed to aligning attributes after the tag, which is still more readable than no indentation, but takes a little more attention than it should.

```
// Bad
<input type="text"
       value={this.state.newDinosaurName}
       onChange={this.inputHandler.bind(this, 'newDinosaurName')} />

// Good
<input
  type="text"
  value={this.state.newDinosaurName}
  onChange={this.inputHandler.bind(this, 'newDinosaurName')} />
```

**Rendering List of Components**

When rendering a list of components from an array, do it inline if it makes sense. If the map function is too long or complicated, consider extracting it out into its own method on the component class.

```
<ul>
  {items.map(function (item, i) { 
    return <li key={i}>{item}</li>;
  )}
</ul>
```

**References**

- [https://github.com/airbnb/javascript](https://github.com/airbnb/javascript)
- [http://reactjsnews.com/react-style-guide-patterns-i-like/](http://reactjsnews.com/react-style-guide-patterns-i-like/)
- [https://github.com/jrskerritt/react-coding-standards](https://github.com/jrskerritt/react-coding-standards)