This page summarizes how to implement a responsive design for PROCEED using Ant Design.

## Fundamentals and Best Practices

- Relative font sizes using rem or calc()
- Fluid layouts
- Flexbox layouts
- Media queries

## Specifics in Ant Design

### Breakpoints in Ant Design

| breakpoint | screen size |
| ----------- | ----------- |
| xs  | < 576px |
| sm | ≥ 576px |
| md | ≥ 768px |
| lg | ≥ 992px |
| xl | ≥ 1200px |
| xxl | ≥ 1600px |

### Grid component
- provides fluid grid with 24 sections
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

### Setting responsive size
- Depending on component (TODO: search for available components): can adjust size just easily using the breakpoints
- Example for col (TODO: insert picture):

```js

//JSX
  <Row>
    <Col xs={2} sm={4} md={6} lg={8} xl={10}>
      Col
    </Col>
    <Col xs={20} sm={16} md={12} lg={8} xl={4}>
      Col
    </Col>
    <Col xs={2} sm={4} md={6} lg={8} xl={10}>
      Col
    </Col>
  </Row>

```


In order to extract the browser's current size, use the Grid.useBreakpoint() function provided by Ant Design's grid component:

```js

const breakpoint = Grid.useBreakpoint();

//JSX
{breakpoint.sm ? ... : ...}

```