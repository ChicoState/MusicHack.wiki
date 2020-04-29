# Testing

Create `__tests__` under `src` folder

[React Native Testing Library](https://github.com/callstack/react-native-testing-library)

[Library Home Page](https://callstack.github.io/react-native-testing-library/)

Installation

```
yarn add --dev react-native-testing-library
```

[Example Test](https://github.com/callstack/react-native-testing-library/blob/master/src/__tests__/questionsBoard.test.js)

API / Usage
The public API of react-native-testing-library is focused around these essential methods:

[render](https://callstack.github.io/react-native-testing-library/docs/api#render) – deeply renders given React element and returns helpers to query the output components.

Defined as:

```javascript
function render(
  component: React.Element<any>,
  options?: {
    /* A React Component that renders `component` as children */
    wrapper?: React.ComponentType<any>,
    /* You won't often use this, but it's helpful when testing refs */
    createNodeMock: (element: React.Element<any>) => any,
  }
): RenderResult {}
```

Deeply renders given React element and returns helpers to query the output components structure.

```javascript
import { render } from 'react-native-testing-library';
import { QuestionsBoard } from '../QuestionsBoard';

test('should verify two questions', () => {
  const { queryAllByA11yRole } = render(<QuestionsBoard {...props} />);
  const allQuestions = queryAllByA11yRole('header');

  expect(allQuestions).toHaveLength(2);
});
```

[fireEvent](https://callstack.github.io/react-native-testing-library/docs/api#fireevent) - invokes named event handler on the element.

[waitForElement](https://callstack.github.io/react-native-testing-library/docs/api#waitforelement) - waits for non-deterministic periods of time until your element appears or times out.

[flushMicrotasksQueue](https://callstack.github.io/react-native-testing-library/docs/api#flushmicrotasksqueue) - waits for microtasks queue to flush.


# Jest

[Jest Framrwork](https://jestjs.io/docs/en/tutorial-react-native)

```
// Install dependencies
npm install --save-dev jest babel-jest jest-react-native babel-preset-react-native react-test-renderer
```

Add

# package.json

```javascript
"scripts": {
  "test": "jest"
},
"jest": {
  "preset": "jest-react-native",
    "transformIgnorePatterns": [
      "node_modules/(?!(react-native|my-project|react-native-button)/)"
    ]
}
```
# .babelrc
```
{
  "presets": ["react-native"]
}
```

Run `npm test`

# Snapshot Test (Component):
Tests if snapshot renders as expected(complete match)

# Intro.js
```javascript
import React, {Component} from 'react';
import {StyleSheet, Text, View} from 'react-native';

const styles = StyleSheet.create({
  container: {
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
    flex: 1,
    justifyContent: 'center',
  },
  instructions: {
    color: '#333333',
    marginBottom: 5,
    textAlign: 'center',
  },
  welcome: {
    fontSize: 20,
    margin: 10,
    textAlign: 'center',
  },
});

export default class Intro extends Component {
  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.welcome}>Welcome to React Native!</Text>
        <Text style={styles.instructions}>
          This is a React Native snapshot test.
        </Text>
      </View>
    );
  }
}
```

# __tests__/Intro-test.js
```javascript
import React from 'react';
import Intro from '../Intro';

import renderer from 'react-test-renderer';

test('renders correctly', () => {
  const tree = renderer.create(<Intro />).toJSON();
  expect(tree).toMatchSnapshot();
});
```

# __tests__/__snapshots__/Intro-test.js.snap
```javascript
exports[`Intro renders correctly 1`] = `
<View
  style={
    Object {
      "alignItems": "center",
      "backgroundColor": "#F5FCFF",
      "flex": 1,
      "justifyContent": "center",
    }
  }>
  <Text
    style={
      Object {
        "fontSize": 20,
        "margin": 10,
        "textAlign": "center",
      }
    }>
    Welcome to React Native!
  </Text>
  <Text
    style={
      Object {
        "color": "#333333",
        "marginBottom": 5,
        "textAlign": "center",
      }
    }>
    This is a React Native snapshot test.
  </Text>
</View>
`;
```
Run `npm test`

# Property Matchers
```javascript
it('will fail every time', () => {
  const user = {
    createdAt: new Date(),
    id: Math.floor(Math.random() * 20),
    name: 'LeBron James',
  };

  expect(user).toMatchSnapshot();
});

// Snapshot
exports[`will fail every time 1`] = `
Object {
  "createdAt": 2018-05-19T23:36:09.816Z,
  "id": 3,
  "name": "LeBron James",
}
`;
```

Also can use:

```javascript
"createdAt": Any<Date>,
  "id": Any<Number>,
```
To test for expected value types.