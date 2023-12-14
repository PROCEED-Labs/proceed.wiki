This page summarizes how to implement responsive design for PROCEED using Ant Design.

## Fundamentals and Best Practices
Responsive design aims to maximize a website's user experience by scaling the layout and content of a website according to the device's screen resolution that is being used without creating new versions of the website. Several tools can help us to create a fluid layout:

- Usage of media queries and breakpoints to specify certain layouts for certain screen sizes
- Usage of a grid consisting of rows with a variable number of cols for each media query
- Usage of [CSS flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) to set spacing between and alignment for elements
- Usage of scalable units according to use case

#### Scalable Units:

| Unit | Description | Use Cases in the MS | Limitations
| ----------- | ----------- | ----------- | ----------- | 
| rem | Size calculated based on the root (html) element's font size | font-size, margin, padding | Changing root element can change whole layout |
| % | Percentage value relative to the parent element | dimensions (width, height), not for font size | Parent's dimensions need to be known, deep nesting can become complex | 
| ch | Unit representing the width of the character "0" in the current font, of particular use in combination with monospace fonts. | if we want to set a width for a specific number of characters | |
| vh, vw | Percentage value relative to the viewport height / width | ? | Not suitable for fonts, rather for container sizes | 
| ----------- | ----------- | ----------- | ----------- | 
| em | Size calculated based on the current font size of its parent element. If parent element's font size is 16px then 1em equals 16px | not really used in the MS | Complexity in nested situations, requires careful management |
| px, pt | Corresponds directly to pixels on the screen | not often used: box shadows, blur;  | Not fluid, accessibility issues |

[Source](https://codedamn.com/news/frontend/difference-between-em-rem-px-and-percentage-units-in-css)

**TODO:** 
- 1. Config-Provider zum Text-Size anpassen
--> tba
- 2. verwendung von ant.design komponenten anstatt HTML-Elemente
--> no need for <Typography> ?
- DVH, SVH, lvh units - when top use?
--> use DVH & DVW bc it's able to adjust to the current viewport size e.g. when scrolling on a phone and the top bar disappears, dvh/dvw is able to adjust to the current viewport size dynamically

### Common breakpoints for devices

| Device | Screen Size |
| ----------- | ----------- |
| Mobile devices  | 320px - 480px |
| Tablets | 481px - 768px |
| Small screens, laptops | 769px - 1024px |
| Desktops, large screens | 1025px - 1200px |
| Extra large screens, TV | ≥ 1201px |

## Implementation using Ant Design

### Breakpoints

| Breakpoint | Screen Size | Targeted Device |
| ----------- | ----------- | ----------- |
| xs  | < 576px | Mobile phones (Portrait) |
| sm | ≥ 576px | Mobile phones (Landscape) |
| md | ≥ 768px | Tablets (Portrait) |
| lg | ≥ 992px | Tablets (Landscape) |
| xl | ≥ 1200px | Laptops, Desktops |
| xxl | ≥ 1600px | |

In order to extract the breakpoint of the user's window, use the Grid.useBreakpoint() function provided by Ant Design's grid component:

```js

import Grid from 'antd';
const breakpoint = Grid.useBreakpoint();

//JSX

{breakpoint.sm ? ... : ...}

```

### The Grid component
The grid component provides a fluid layout for content using 24 sections. It is used by inserting columns into one row. Ant Design recommends to use 1 - 4 columns per row. This example shows one row with three equally big columns:

```js

import { Row, Col } from 'antd';

//JSX

<row>
<col span={8}></col>
<col span={8}></col>
<col span={8}></col>
</row>

```

Similarly to bootstrap classes, the size of each column can be set responsively using the breakpoints as properties:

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

### Components for element spacing

Space:
> Space is used to set the spacing between inline elements. It will add a wrapper element for each child element for inline alignment. Suitable for equidistant arrangement of multiple child elements in rows and columns. [Use when wanting to] avoid components clinging together and set a unified space.

Flex:
> Flex is used to set the layout of block-level elements. It does not add a wrapper element. Suitable for layout of child elements in vertical or horizontal direction, and provides more flexibility and control. Good for setting spacing between elements. Suitable for setting various horizontal and vertical alignments.


### Further components

The following components have a property that allows for direct sizing using the breakpoints:
* Avatar
* Description
* Layout
* List
* Table
* Steps

-----
for components with less content:
- center & max-width [40rem - 50rem] --> try max-width size for different components and generalize after testing out different sizes?
- rem --> changing for the whole site seems to be problematic --> possibly read font size out of html during run time and change it to rem afterwards? --> ask Kai

todo
- rem in maxwidth for content that should not scale too much
- examples: when to use grid / flex / ...
- put device breakpoints into breakpoint table