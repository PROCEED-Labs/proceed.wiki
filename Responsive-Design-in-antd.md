This page summarizes how to implement a responsive design for PROCEED using Ant Design.

## Fundamentals


## Best practices

## Specifics in Ant Design

Breakpoints

| breakpoint | screen size |
| ----------- | ----------- |
| xs  | < 576px |
| sm | ≥ 576px |
| md | ≥ 768px |
| lg | ≥ 992px |
| xl | ≥ 1200px |
| xxl | ≥ 1600px |

In components, using the function Grid.useBreakpoint() provided by Ant Design's Grid component allows you to extract which breakpoint the browser's using right now.