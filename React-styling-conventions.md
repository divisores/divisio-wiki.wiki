## Rules
- Must use `styled-components`
- Styling must be created separately from the components' file
- Every component must have only one styling file. Called `styles.ts`
- Use css classes only when necessary. Prefer to create a different styled instance for different concerns
- Must use named exports for styled instances
- Styles must be imported using `S` as aliases to refer to the styles file
- The **root** wrapper of the component must be called `Container`
- Prefer to use `css` helper when having more than 1 property at once
- Use `styled-media-query` to handle responsivity over default css media queries

## References
-  Common styled file

   ```javascript
   // root
   export const Container = styled.div`
     width: 100%;
     height: 100%;
     display: flex
   `

   export const Title = styled.span`
     font-weight: bold;
    `
   ```

   usage:
   ```typescript
   import * as S from './styles'

   const FooBar = () => {
     return (
       <S.Container>
         <S.Title>Foo bar<S.Title>
       </S.Container>
     )
   }
   ```


- Use PascalCase for component's names

    ```js
    // bad
    const container = styled.div`
      // css goes here
    `

    // good
    const Container = styled.div`
      // css goes here
    `
    ```

- Do not use Styled prefix in component's names
  - However, there are cases that you will be importing other components, and if you can't alias the import, it's ok to use Styled prefix

    ```js
    // bad
    import { Button } from '@/style-guide'

    const StyledButton = styled(Button)`
      // css goes here
     `

    // good
    import { Button as ButtonComponent } from '@/style-guide'

    const Button = styled(ButtonComponent)`
      // css goes here
    `

    // good, when you can't alias the import
    import CalculatorStructure from '@/components/CalculatorStructure'

    const StyledCalculatorStructure = styled(CalculatorStructure)`
      // css goes here
    `
    ```

- [`styled-media-query`](https://www.npmjs.com/package/styled-media-query) for responsiveness
  > You need `styled-components` as well

  ```js
  import media from "styled-media-query"

  // bad
  const Box = styled.div`
    background: black;

    @media (min-width: 768px) {
    /* screen width is greater than 768px (medium) */
      background: blue;
    }
  `


  // good
  import styled from "styled-components"
  import media from "styled-media-query"

  const Box = styled.div`
    background: black;

    ${media.greaterThan("medium")`
      /* screen width is greater than 768px (medium) */
      background: blue;
    `}
  `
  ```
