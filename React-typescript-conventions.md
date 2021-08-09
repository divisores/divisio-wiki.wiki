## Basic Rules
- Must follow [Javascript conventions](https://github.com/divisioinc/divisio-styleguide/wiki/Javascript-conventions)
- Prefer to use `type` over `interface` to type components props
- Components and their props should live in the same file
- Components local props should be called as `Props`
- Components exportable props should have the component name as a prefix

## References
- Typing a component

    ```typescript
    type Props = {
      fo: string
      bar: string
    }

    const FooBar = ({fo, bar}: Props) => {
      return (
        ...
      )
    }
    ```
- Component exportable props
  
  ```typescript
  export type FooBarProps = {
    fo: string
    bar: string
  }
  ```

  Usage:
  ```typescript
  import FooBar, { FooBarProps } from 'components/FooBar'
  ```
