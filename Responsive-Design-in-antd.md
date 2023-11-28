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

The Grid component provided by Ant Design offers the function Grid.useBreakpoint(). It allows you to extract the breakpoint the browser is currently using. 

```js

const breakpoint = Grid.useBreakpoint();

//JSX
{breakpoint.sm ? ... : ...}

```