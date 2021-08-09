## Rules
- Must follow [React conventions](https://github.com/divisioinc/divisio-styleguide/wiki/React-conventions)
- All files must be written in Typescript with `tsx` extension
- All files must be formatted using [eslint & prettier rules]
- Styling must use `styled-components` following the [Components styling] standard
- Component's file names must be written using `[PascalCase]` (See anatomy below)

## Anatomy
```
├── /[ComponentName]/
      ├── /index.tsx   # Component file
      ├── /styles.ts   # Component styled-components styles
```

## Folder structure
```
├── /src
│   ├── /components/          # Global reused components: (LoginForm, Listing, Input, Button, etc)
│   ├── /hooks/               # Custom utility hooks
│   ├── /pages/               # Pages: Only pure pages.
│   ├── /styles/              # Global styling and theme
│   ├── /templates/           # Pages templates: Compound components for pages
│   ├── /utils/               # Utilities, config, formatters, mappers
|   |-- /types/               # Global andreused type
```

## Anatomy outlined

### components
All global components of the app.

- Which can be: Simple components like: Button, Input, Text, or Smart like: Forms, Listings, Menu, etc.
- There no predefined rule about what's should be a separated component or no. **Just keep in mind**:
  - The goal is to keep your **pages** and **templates** small and predictable, breaking the responsibilities into individual components.
  - Think about the **components**like small parts of the app and it must have only one responsibility.
  - To make testing and maintenance easier, prefer to use helpers or hooks for that to isolate the logic and business rules.
  - All components must contain the same structure as detailed in [Components anatomy](https://github.com/divisioinc/divisio-styleguide/wiki/Boilerplate-anatomy#anatomy)

**`Pro tip`**: You can use `yarn generate [ComponentName]` to create a new component respecting the established pattern :)

### pages
All page components of your app. Which will turn into routes of your application(Next & Gatsby only).

The only responsibility of a page must be to fetch and process data(if necessary) and pass as props for their childrens, which can be others **templates** or **components**.

### templates
Template components purpose is to compound all the necessary components to create a page. Ex: Home, Profile, etc, or shared layouts between pages and other templates.

Is not required to create a template for every page. The decision should be made in how much that template will be used

### utils
Utility functions in general. Which can be a date or string formatters. Mappers to normalize data, configurations for third-party apis, etc.

### hooks
Custom hooks should be used to separate the logical structure and business rules of components.

### types
Global reused types which can be:
- API entity types (i.e Product, User, etc). Created below `/types/api.ts` file
- Custom library modules `.d` declarations (i.e `styled.d.ts`, etc)

## Components patterns
- [Compound Component](https://kentcdodds.com/blog/compound-components-with-react-hooks)

