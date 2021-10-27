# Overview

The purpose of this document is to provide a clear outline of the architecture adopted to the project. Some decisions made may have your whys in different sections answered here.

The following aspects must be followed aiming at a reasonable, maintainable, and scalable architecture:

- Type safety
- Separation of Concern
- Feature Encapsulation
- Simple Deployability

**Type safety**

Most of the time, bugs involve calling functions with wrong parameters or usage of invalid and undefined properties. Even with unit tests, we cannot assure 100% test coverage and even 100% cases. So, it can turn out to be a **million-dollar mistake**.

Benefits:

- Avoid run-time errors
- Most of the non-covered errors are about missing typing checking.
- Intellisense works better. Make the development experience more effortless.
- Safe refactor

**Separation of Concern**

One of the most important principles is to have the ability to change your code without big surprises. Separation of Concern is about setting boundaries between layers. Avoid duplication and have a singularity of purpose of the individual components rendering a system easy to maintain.

Benefits:

- Avoid duplication
- The singularity of purpose between components and layers.
- Increase maintainability and extensibility
- Safe refactor
- Easy reuse

**Feature Encapsulation**

We should group the files related to a single feature together. Grouping the files makes the maintenance and developer experience easier. This organization also helps build a virtual logical structure to find a particular file while writing code that needs it as a dependency.

Benefits:

- Increase maintainability
- Safe refactor
- Colocation: **What's change should live together**.
- Feature re-usage, even across projects

**Simple Deployability**

How much time your code takes to achieve your staging or production environment? How many steps you need to do each time?. The answer to these questions should be one. Merely pushing the code to the desired branch, and that's it. You can achieve this in several ways, implementing CI/CD using Github Actions, Circle CI, Travis CI, setup a docker environment, or even using cloud services (Heroku, Vercel, Netlify (frontend only), and others.

# Tech Stack FAQ

### Why Typescript?

**Characteristics:**

- TypeScript is nothing but JavaScript with some additional features.
- It is a javascript superset.
- Supports static typing
- **Allow partial adoption:** You don't need to worry about typing everything. You can have .js and .ts both living together. Typescript starts and ends with JavaScript. Same syntax.

**Benefits**

- **Powerful type system**: As said in **the Type Safety** **section** above, lots of bugs might involve calling a function with wrong parameters or invalid usage and undefined properties. Typescript gracefully solves this. He tells you all errors related to non-supportive parameters.
- **Intellisense did not work great for Javascript**: A significant factor nowadays is asking yourself how much your compiler helps you. Javascript is a powerful language but weakly typed. You don't how the available properties are in an Object or passing valid parameters to a function. Typescript makes your IDE extremely powerful.
- **Avoid run-time errors and unexpected results**: The Typescript compiles and fails with a verbose message telling you what's wrong while you're typing your code — no need to wait for users to complain about errors that we can easily avoid.
- **Make your code more understandable:** Typescript may work like documentation. You can define interfaces and types, clarify your objects' purpose and what functions support as parameters while coding.

**Myths and truths**:

- "**I gonna need to learn everything again":** No, this is a myth! Typescript is still Javascript, but with types, the same syntax. If you already know Javascript, you already know Typescript. Some details you might need to learn, yes, like interfaces and generics, for instance. But the language itself is still the same.
- **"I gonna need to refactor everything to Typescript"**: No, also a myth! You can have partial adoption working with both on the same project. Even working in a Typescript configured environment, remember, it's still Javascript. Both can perfectly coexist.
- **"I already write tests, so I don't need this":** Well. I'm happy you write tests. It's quite essential indeed, so honestly, congratulations. But there are cases where tests won't catch. Several unit tests are about typing errors, and it's about unexpected behavior. Writing tests might give you confidence, but combining this with Typescript will provide you with even more.
- **"Typescript only works with Object-Oriented Programming (OOP)"**: This is not true. Typescript also works very well with functional programming or any paradigm you want to.
- **"Typescript is too verbose; I need to type everything":** Also not true. You will write more code because you need to define the types manually. But this not necessarily means you will need to do this for everything. Typescript has a feature called type-inference, where the compiler, in some cases, already know which type is expected and there's no need to type that.
- **"We can use PropTypes, and it will work the same":** This is mainly for React developers and also not true. PropTypes can help you, but It doesn't throw errors or tells you if something is wrong with your code, and you can still do everything you want to. PropTypes only throw a warning in run-time. Typescript prevents you from writing invalid code in development-time.

## Why React Native?

**Characteristics & Benefits**

- Framework that allows you to build delightful mobile apps using Javascript/Typescript
- Makes easy to build a mobile app without the needed to maintain two codebases for Android and IOS
- **Learn once, code everywhere**. React Native is the best fit to reuse the same knowledge you have in the web development
- **React Native is Native**: React Native is not hydrid. It generates native code behind the scenes, which makes easy switch between javascript and native layer when needed.
- **UI Focused:** Easy to build delightful "native feel" apps while you are just coding JavaScript. **** Is thoroughly responsive with built-in flex layout support and has great rendering capabilities.
- **Strong Community:** React Native have a awesome community support in terms of cross-platform mobile app development. It's one of most popular and versatile framework nowadays.

**Popular apps that uses React Native**

- Facebook
- Instagram
- Skype
- Tesla
- Walmart
- Discord
- Bloomberg

**React Native's market share**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8ddf9119-b7b8-4b56-b4bd-71d16ea54630/Untitled.png)

## Why Styled Components?

**Characteristics & Benefits**

- Styled-components is a CSS-in-JS styling framework that uses tagged template literals in JavaScript and the power of CSS to provide a platform that allows you to write actual CSS to style React components.
- **JS Friendly**: Quite powerful when a component style relies on JavaScript logic. It gives us control of components' states back to CSS instead of using multiple conditionals based on class names.
- **Separation of concerns:** Styles Components makes easy to separate styling and element architecture and make components more readble. It enforces write components in 'JSX style' follwing the React compositive way.
- **Readability:** Styled Components enforces the use of props in the place of classes. This help to maintain and follow best practices for controlling behavior of a component.
- **Cross platform consistency**: Styled Components also works in React Native, allowing you use the same knowledge and partners from web codebase