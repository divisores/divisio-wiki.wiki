### What is the best approach to analyze the code base healthy of existing projects?

It's quite common to review an existing codebase from existing projects before working on them, primarily for own safety, to give a more accurate quote for new features or maintenance.

### Approach:

- **Consistency**: If the project respects some pattern(s) and if it has a consistent architecture
- **Simplicity**: To analyze if it's easy or not to add new features without breaking existing functionalities
- **Fail-tolerant** If it's easy to change existing functionalities without breaking the whole project
- **Architecture improving points**: When I try to identify improvement points where the architecture can or need to be improved, for example: Add patterns, Makes more simple, consistent, the uses of deprecated or outdated libraries. To make the maintenance easier first.