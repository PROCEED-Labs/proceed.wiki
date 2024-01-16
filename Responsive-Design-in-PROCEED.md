This page summarizes how to implement responsive design for PROCEED using Ant Design.

## Fundamentals and Best Practices
Responsive design aims to maximize a website's user experience by scaling the layout and content of a website according to the device's screen resolution that is being used without creating new versions of the website. Several tools can help us to create a fluid layout:

- Usage of media queries and breakpoints to specify certain layouts for certain screen sizes
- Usage of a grid consisting of rows with a variable number of cols for each media query
- Usage of [CSS flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) to set spacing between and alignment for elements
- Usage of scalable units according to use case

### Scalable Units:

| Unit | Description | Use Cases in the MS | 
| ----------- | ----------- | ----------- |
| px | Static pixel size | Use inside antd components - they will get transformed to rem automatically since we are using antd's px2remTransformer |
| rem | Size calculated based on the root (html) element's font size | Use outside of antd components, e.g. for margins and paddings |
| % | Percentage value relative to the parent element | Use for dimensions of containers, not for font size |
| dvh, dvw | Percentage value relative to the dynamic viewport height / width | Use for things such as containers that should take up a certain percentage of the whole screen | 
| ch | Unit representing the width of the character "0" in the current font, of particular use in combination with monospace fonts | Use for elements with a width of a certain character count |

## Implementation using Ant Design

We have defined 3 the following breakpoints for our responsive layout. Every PROCEED UI layout should be adjust to them accordingly:

**Smartphone View: < 576px** 
  - This view is for mobile phones
  - Usually, it has a restricted set of functionalities

**Tablet View: ≥ 576px, < 1200px** 
  - This view is for tablets

**Desktop View: ≥ 1200px** 
  - This for view is for laptops and desktops

We designed some scaffolds before implementing the UI. You can find the design file [here](https://drive.google.com/file/d/18EyZZXNRIfYrTUqoXMCQBjxZ51n7BGIP/view?usp=sharing).

### Breakpoints

Ant Design has a list of predefined breakpoints. We only use the highlighted ones:

| Breakpoint | Screen Size | Targeted Device |
| ----------- | ----------- | ----------- |
| **xs** | < 576px | Smartphone View |
| **sm** | ≥ 576px | Tablet View |
| md | ≥ 768px | |
| lg | ≥ 992px | |
| **xl** | ≥ 1200px | Desktop View |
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

todo: add more use cases / specific examples

| Component | Use Cases in the MS | 
| ----------- | ----------- |
| Space | Use for equidistant inline-elements (e.g. for tables or lists), also useful for button groups |
| Flex | Use for flexible control of block-elements to create responsive layouts, antd's customized implementation of flexbox | 

As an alternative for more complex responsive layouts, use CSS's flexbox.

### Further components

The following components have a property that allows for direct sizing using the breakpoints:
* Avatar
* Description
* Layout
* List
* Table
* Steps

### ConfigProvider
The ConfigProvider has two big use cases: Global configurations and localizations for the date, the language and the theme.

#### Gloabl Configuration
The ConfigProvider allows for global, uniform configurations of every antd component. In order to achieve this, add the props that you want to set globally for a specific component. Global props are called Design Tokens, whereas componenent props are called Component Tokens.
In the following example, the all button components within this ConfigProvider would have the class name "exampleClass" as well as a red background color:

```js

import { ConfigProvider } from 'antd';

const App = () => {
  return (
    <ConfigProvider
      componentSize="large"
      button={{ className: 'exampleClass', style: { backgroundColor: 'red' } }}
    >
    </ConfigProvider>
  );
};

export default App;
```
While you can add custom class names and styles for every component, specific components have more available props (please refer to the [Component Config documentation](https://ant.design/components/config-provider/#component-config)). There are also a few more general props available such as componentSize and componentDisabled (please refer to the [ConfigProvider API](https://ant.design/components/config-provider/#api)).

#### Localization: Theme
Customizations to the theme are mainly achieved through Design Tokens. In order to use a Design Token, simply add your desired configurations into the token prop of ConfigProvider's theme prop:

```js

import { ConfigProvider } from 'antd';
import React from 'react';

const App: React.FC = () => (
  <ConfigProvider
    theme={{
      token: {
        ...
      },
    }}
  >

```

An in-depth explanation regarding themeing can be found [here](https://ant.design/docs/react/customize-theme), whereas a list of possible tokens can be found in [this API](https://ant.design/docs/react/customize-theme#api).


#### Localization: Language
In order to configure locale text globally, simply add this code with the adjusted language:

```js
import { ConfigProvider } from 'antd';
import frFR from 'antd/locale/fr_FR';

return (
  <ConfigProvider locale={frFR}>
    <App />
  </ConfigProvider>
);
```

[Here](https://ant.design/docs/react/i18n#adding-newplanguage) is the full documentation including the list of available languages.

#### Localization: Date
Similarly to the language, you can set a locale date using the library dayjs. For further informtaion, please refer to the [this](https://ant.design/components/config-provider#examples) example code in antd's documentation.


## PROCEED specific guidelines
### Components with little content:
- In order to ensure an aesthetically pleasing layout, components with little content should not scale more than necessary. For this, center the content and set its max-width to a value between 40rem and 50rem depending on the content's size.

---
**TODO:** 
- Verwendung von ant.design komponenten anstatt HTML-Elemente
--> use Typography component in order to ensure consistency throughout different design sections