## Rules
- Must use `styled-components`
- Styling must be created separately from the components' file
- Every component must have only one styling file. Called `styles.ts`
- Use css classes only when necessary. Prefer to create a different styled instance for different cases
- Must use named exports for styled instances
- Styles must be imported using `S` as aliases to refer to the styles file
- The **root** wrapper of the component must be called `Container`
- Prefer to use `css` helper when having more than 1 property at once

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
