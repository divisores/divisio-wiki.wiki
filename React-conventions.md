## Table of Contents

  1. [Basic Rules](#basic-rules)
  1. [Function vs Class vs stateless](#function-vs-class-vs-stateless)
  1. [Mixins](#mixins)
  1. [Naming](#naming)
  1. [Imports](#imports)
  1. [Declaration](#declaration)
  1. [Alignment](#alignment)
  1. [Quotes](#quotes)
  1. [Spacing](#spacing)
  1. [Props](#props)
  1. [Refs](#refs)
  1. [Parentheses](#parentheses)
  1. [Tags](#tags)
  1. [Methods](#methods)
  1. [`isMounted`](#ismounted)
  1. [Styled Components](#styled-components)
  1. [Hooks](#hooks)
  1. [Context](#context)
  1. [Ordering](#Ordering)
  1. [Translation](#translation)

## Basic Rules

  - Always use JSX syntax.
  - Do not use `;` at the end of each line.
  - Only include one React component per file.
    - However, multiple [Stateless, or Pure, Components](https://facebook.github.io/react/docs/reusable-components.html#stateless-functions) are allowed per file.
  - Always name **everything** in english as a pattern.

**[⬆ back to top](#table-of-contents)**

## Function vs Class vs stateless

  - If you have internal state, prefer `useState` over `class extends React.Component` with `state`.

    ```js
    // bad
    class Listing extends React.Component {
      state = {
        hello: 'Hi'
      }

      render() {
        return <div>{this.state.hello}</div>
      }
    }

    // good
    // ...
    const Listing = () => {
      const [hello, setHello] = useState('Hello world!')

      return <div>{hello}</div>
    }
    ```

    And if you don’t have `state` or `refs`, prefer arrow functions (not normal functions) over classes anyway:
    >**Note**: Same if you have `props` or not.

    ```js
    // bad
    class Listing extends React.Component {
      render() {
        return <div>{this.props.hello}</div>
      }
    }

    // bad
    function Listing({ hello }) {
      return <div>{hello}</div>
    }

    // good
    const Listing = ({ hello }) => (
      <div>{hello}</div>
    )
    ```

**[⬆ back to top](#table-of-contents)**

## Naming

  - **Extensions**: Use `.tsx` extension for React components.
  - **Filename**: Use PascalCase for filenames. E.g., `ReservationCard.tsx`.

    ```js
    // bad
    import reservationCard from './ReservationCard'

    // good
    import ReservationCard from './ReservationCard'

    // bad
    const ReservationItem = <ReservationCard />

    // good
    const reservationItem = <ReservationCard />
    ```

  - **Component Naming**: Use the filename as the component name. For example, `ReservationCard.js` should have a reference name of `ReservationCard`. However, for root components of a directory, use `index.js` as the filename and use the directory name as the component name:

    ```js
    // bad
    import Footer from './Footer/Footer'

    // bad
    import Footer from './Footer/index'

    // good
    import Footer from './Footer'
    ```
**[⬆ back to top](#table-of-contents)**

## Declaration

  - Do not use `displayName` for naming components. Instead, name the component by reference. Use the export after the component is named.

    ```js
    // bad
    export default ReservationCard = () => {
      // stuff goes here
    }

    // good
    const ReservationCard = () => {
      // stuff goes here
    }

    export default ReservationCard
    ```

**[⬆ back to top](#table-of-contents)**

## Props

  - Always use camelCase for prop names.

    ```js
    // bad
    <Foo
      UserName="hello"
      phone_number={12345678}
    />

    // good
    <Foo
      userName="hello"
      phoneNumber={12345678}
    />
    ```

  - Prefer use spread over declare each property individually when use `map`
    ```js
    //bad
    {data.map((item) => {
      return (
        <FooItem
          name={item.name}
          title={item.title}
          value={item.value}
        />
      )
    })}

    // good
    {data.map((item) => {
      return (
        <FooItem {...item} />
      )
    })}
    ```

**[⬆ back to top](#table-of-contents)**

## Refs

  - Always use `useRef()` hook.

    ```js
    // bad
    <Foo
      ref="myRef"
    />

    // good
    const myRef = useRef()

    <Foo
      ref={myRef}
    />
    ```

**[⬆ back to top](#table-of-contents)**

## Methods

  - Use arrow functions to close over local variables. It is handy when you need to pass additional data to an event handler. Although, make sure they [do not massively hurt performance](https://www.bignerdranch.com/blog/choosing-the-best-approach-for-react-event-handlers/), in particular when passed to custom components that might be PureComponents, because they will trigger a possibly needless rerender every time.

    ```js
    const ItemList = (props) => (
      <ul>
        {props.items.map((item, index) => (
          <Item
            key={item.key}
            onClick={event => doSomethingWith(event, item.name, index)}
          />
        ))}
      </ul>
    )
    ```

  - Use arrow functions (not normal functions) to create methods.

    ```js
    // bad
    const CardCoffee = () => {
      function onClickDiv() {
        // do stuff
      }

      return <div onClick={onClickDiv} />
    }

    // good
    const CardCoffee = () => {
      const onClickDiv = () => {
        // do stuff
      }

      return <div onClick={onClickDiv} />
    }
    ```

**[⬆ back to top](#table-of-contents)**

## Hooks

  - Use camelCase for naming hooks.

    >**Note**: Use `set` prefix when naming `useState()`

    ```js
      const [count, setCount] = useState(0)
    ```

  - Use Multiple Effects to separate concerns

    ```js
    const [count, setCount] = useState(0);
    useEffect(() => {
      // Stuffs related to count
    });

    const [isOnline, setIsOnline] = useState(null);
    useEffect(() => {
      // Another stuffs related to isOnline
    });
    ```

  - Use **Skipping Effects** to optimize performance if you can.

    ```js
      useEffect(() => {
        document.title = `You clicked ${count} times`;
      }, [count]); // Only re-run the effect if count changes
    ```
  - Keep your hooks simple. This is another *feeling* case. If you feel that the code abstraction will make it more complicated, leave it as it is. But if you notice that an abstraction/optimization would help to simplify the code, go on then. Here is an example for  how to do that.

    >**Note**: Use `/hooks` folder to keep your abstracted codes, and `useWhatever` naming convention

    ```js
      // Before abstraction
     // Remember, DRY code can be sustained to keep it simple
     const MyComponent = () => {
       useHooks(...)
       useHooks(...)
       useHooks(...)

       return <div>test</div>
     }

     // After abstraction
     import { useCustomHooks } from '@/hooks'
     const MyComponent = () => {
       useCustomHooks()

       return <div>test</div>
     }
    ```

**[⬆ back to top](#table-of-contents)**

## Context

- Useful tips:
  - Do not reaching for context to solve every state sharing problem
  - Context does not have to be global to the woole app, but it can be if necessary
  - Use multiple logically separated contexts in your app

- For de next examples, lets use this `SomeProvider.tsx` file

    ```js
      // file SomeProvider.tsx
      // ...

      const CountStateContext = createContext()
      const CountDispatchContext = createContext()

      const CountProvider = ({ ... }) => {
        // ...

        return (
          <CountStateContext.Provider value={state}>
            <CountDispatchContext.Provider value={dispatch}>
              {children}
            </CountDispatchContext.Provider>
          </CountStateContext.Provider>
        )
      }

      const useCountState = () => {
        const context = useContext(CountStateContext)

        if (context === undefined) {
          throw new Error('useCountState must be used within a CountProvider')
        }

        return context
      }

      const useCountDispatch = () => {
        const context = useContext(CountStateContext)

        if (context === undefined) {
          throw new Error('useCountDispatch must be used within a CountProvider')
        }

        return context
      }

      export {CountProvider, useCountState, useCountDispatch}
    ```
- Do not export `CountContext`. This approach expose only one way to provide the context value and only one way to consume it

- Usage reference

    ```js
      import {useCountState, useCountDispatch} from '@/SomeProvider'

      const CounterComponent = () => {
        const state = useCountState()
        const dispatch = useCountDispatch()

        // ...
      }
    ```

**[⬆ back to top](#table-of-contents)**
