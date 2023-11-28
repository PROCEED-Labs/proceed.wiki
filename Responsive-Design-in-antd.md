Responsive design aims to maximize a user's experience by scaling the layout and content of a website according to the device's screen resolution that is being used. 
This page summarizes how to implement responsive design for PROCEED using Ant Design.

## Fundamentals and Best Practices

### Fluid layouts
- Grids, font & margin sizes

### Flexbox layouts

### Media queries

## Specifics in Ant Design

### Breakpoints

| breakpoint | screen size |
| ----------- | ----------- |
| xs  | < 576px |
| sm | ≥ 576px |
| md | ≥ 768px |
| lg | ≥ 992px |
| xl | ≥ 1200px |
| xxl | ≥ 1600px |


In order to extract a window's current breakpoint-size, use the Grid.useBreakpoint() function provided by Ant Design's grid component:

```js

import Grid from 'antd';
const breakpoint = Grid.useBreakpoint();

//JSX
{breakpoint.sm ? ... : ...}

```

The following components have a property that allow for direct sizing using the breakpoints:
* Avatar
* Description
* Grid
* Layout
* List
* Table
* Steps
* more to be added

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
- Like bootstrap classes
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
