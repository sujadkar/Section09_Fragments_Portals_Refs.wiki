## React Refs, Fragments, Portals

**React Refs:** Refs provide a way to access DOM nodes or React elements created in the render method.

**Use Case :** We know that when we want to modify a child in React, we use props and re-render a child with new props to change the child. But sometimes we need to change the child apart from the standard data flow and in such cases, we need to use refs. So we can say that refs help us in accessing the DOM nodes or the React elements which are created in the render method.

We should not use refs unnecessarily, they should not be used for any cases which can be done declaratively. Before using refs we should first think properly about how we can put states in the hierarchy so that we don’t need to use refs.

We can create refs as shown in following image

![image](https://user-images.githubusercontent.com/16307466/210313671-06c0e7e9-d07c-40d7-b2bf-a672cf592157.png)

We can access refs value as shown in following image

![image](https://user-images.githubusercontent.com/16307466/210313709-0f5926a6-cf40-46b9-bd1c-d344a84ca7f6.png)

We can bind ref to HTML Dom as shown in the following image

![image](https://user-images.githubusercontent.com/16307466/210313826-2da5c433-f4e6-4074-916d-7ff6789ceafa.png)


Controlled vs Uncontrolled Components : 
In the controlled component the form input element's values and mutations are **totally driven by event handlers** and the value of the input element is always inferred from the **state**. Suitable for a large project.

Uncontrolled Components **don’t use any states** on input elements or any event handler. This type of component doesn’t care about an input element’s real-time value changes. By using Refs we can access HTML DOM elements. Suitable for a small project.


**React Fragments:** A common pattern in React is for a component to return multiple elements. Fragments let you group a list of children without adding extra nodes to the DOM. In React, the component is a simple JS function that returns a value. 

**Use Case :** In JS, we can return a single value at a time. So we have to group multiple Html elements into single-parent elements. React Fragment is useful when we don't want to create unnecessary div elements in DOM.

We can use <> </> or <React.Fragment></React.Fragment> as shown in the following snippets.

![image](https://user-images.githubusercontent.com/16307466/210313422-8acbfce4-bb5c-4a93-87d8-b949172fba31.png)

![image](https://user-images.githubusercontent.com/16307466/210313487-3c717325-f0d9-4b04-aacf-f8059368b335.png)
 

**React Portals:** : Portals provide a first-class way to render children into a DOM node that exists outside the DOM hierarchy of the parent component.

By default, React append a component to the nearest parent HTML element. If we want to change this behavior then we can use the portal.

**Use Case:** Suppose we have an Error Model that we would to like add in the body instead of each component parent element.

Syntax : ReactDOM.createPortal(child, container)

As shown in the following image, the portal is bind to the DOM element.
![image](https://user-images.githubusercontent.com/16307466/210314044-f5781417-232f-4151-96b1-65e10bd6985a.png)

![image](https://user-images.githubusercontent.com/16307466/210314126-3c7df218-835d-4dc2-97ba-782493575403.png)

