This page summarizes how to implement a responsive design for PROCEED using Ant Design.

## Fundamentals and Best Practices

- Fluid Design
- Media Queries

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

### The Grid component:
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


provided by Ant Design offers the function Grid.useBreakpoint(). It allows you to extract the breakpoint the browser is currently using. 

```js

const breakpoint = Grid.useBreakpoint();

//JSX
{breakpoint.sm ? ... : ...}

```

