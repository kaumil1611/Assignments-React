# Assignment 1 Theory
## Question 1: What is Emmet?

**Answer:**  
Emmet is the essential toolkit for web-developers.

Emmet is a plugin for text editors that enables fast and efficient HTML and CSS coding by allowing developers to use shorthand syntax to generate code snippets quickly. It helps improve productivity by expanding abbreviations into complete code structures.

## Question 2: What is a Library?

**Answer:**  
A library is a collection of prewritten code snippets that can be used and reused to perform certain tasks. A particular JavaScript library code can be plugged into application code, which leads to faster development and fewer vulnerabilities to have errors.  
**Examples:** React, jQuery

## Question 3: What is a Framework?

**Answer:**  
A framework provides a basic foundation or structure for building a website or an application. It offers predefined architecture and tools to streamline development.  
**Examples:** Angular

## Question 4: What are the similarities between a Library and a Framework?

**Answer:**  
Frameworks and libraries are both collections of code written by third parties to solve common problems or optimize performance in software development.

## Question 5: What is the key difference between a Library and a Framework?

**Answer:**  
The key difference is *Inversion of Control*.  
- With a library, the developer controls when and how to use its functions.
- With a framework, the framework controls the flow and calls the developer's code as needed.

## Question 6: Difference between a Library and Framework?

**Answer**
| Library  | Framework |
| ------------- | ------------- |
| A collection of reusable code that provides specific functionality.  | A complete structure that dictates the architecture of your application.  |
| You call the library functions when needed (you are in control).  | The framework calls your code at certain points (inversion of control).  |
| Easier to integrate with other libraries.  | Often requires you to follow its conventions and structure.  |
| Examples: React, Lodash.  | Examples: Angular, Django.  |

## Question 7: What is CDN? Why do we use it?

**Answer:**  
A CDN (Content Delivery Network) is a network of distributed servers that deliver web content to users based on their geographic location.  
We use CDNs to improve website performance, reduce latency, and enhance security by serving content from servers closer to the user, resulting in faster load times and better reliability.

## Question 8: Why is React known as React?

**Answer:**  
React is named for its ability to "react" to changes in data and update the user interface efficiently. It uses a reactive programming approach, automatically rendering components when the underlying data changes, resulting in dynamic and interactive web applications.

React is a JavaScript Library. The name ‘React’ was chosen because the library was designed to allow developers to react to changes in state and data within an application, and to update the user interface in a declarative and efficient manner.

## Question 9: What is `crossorigin` in the `<script>` tag?

**Answer:**  
The `crossorigin` attribute in the `<script>` tag is used to control how browsers handle cross-origin requests for the script file. It determines whether credentials (such as cookies or HTTP authentication) are sent when fetching the script and how errors are reported.

- `crossorigin="anonymous"`: Requests the script without credentials. Errors are reported to the developer console.
- `crossorigin="use-credentials"`: Requests the script with credentials included.

This attribute is important when loading scripts from a CDN or another domain, especially for security and proper functioning of features like Subresource Integrity (SRI).


## Question 10: What is the difference between React and ReactDOM?

**Answer:**  
React is the core library responsible for creating and managing components and their state.  
ReactDOM is a separate package that provides DOM-specific methods to render React components to the browser.  
- React handles the logic and structure of components.
- ReactDOM interacts with the actual DOM to display those components.

## Question 11: What is the difference between `react.development.js` and `react.production.js` files via CDN?

**Answer:**  
- `react.development.js` includes helpful warnings, error messages, and debugging features for development purposes.  
- `react.production.js` is optimized for performance, with warnings and extra checks removed, resulting in a smaller and faster file for production use.

## Question 12: What is `async` and `defer`?

**Answer:**  
Both `async` and `defer` are attributes for the `<script>` tag that control how external scripts are loaded and executed.

- `async`: The script is downloaded in parallel with the page and executed as soon as it’s available, potentially before the HTML parsing is complete.
- `defer`: The script is downloaded in parallel but executed only after the HTML parsing is finished.

`defer` is recommended for scripts that need to access the DOM after it is fully loaded.