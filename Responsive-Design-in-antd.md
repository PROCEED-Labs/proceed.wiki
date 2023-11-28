This page summarizes how to implement a responsive design for PROCEED using Ant Design.

## Fundamentals

- Fluid Design
- Media Queries

## Best practices

- 

## Specifics in Ant Design

Below you can find a table of Ant Design's breakpoints.

| breakpoint | screen size |
| ----------- | ----------- |
| xs  | < 576px |
| sm | ≥ 576px |
| md | ≥ 768px |
| lg | ≥ 992px |
| xl | ≥ 1200px |
| xxl | ≥ 1600px |

- The Grid component

- 24 sections
- Outside frame: 1 row with several cols (columns) (recommended: 1 - 4)
- for example 3 equally big cols:


```js

//JSX
<row>
<col span={8}></col>
<col span={8}></col>
<col span={8}></col>
</row>

```

provided by Ant Design offers the function Grid.useBreakpoint(). It allows you to extract the breakpoint the browser is currently using. 

```js

const breakpoint = Grid.useBreakpoint();

//JSX
{breakpoint.sm ? ... : ...}

```

