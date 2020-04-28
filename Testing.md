#Testing

[Resource](https://jestjs.io/docs/en/tutorial-react-native)

```// Install dependencies
npm install --save-dev jest babel-jest jest-react-native babel-preset-react-native react-test-renderer
```

Add

// package.json
```
"scripts": {
  "test": "jest"
},
"jest": {
  "preset": "jest-react-native",
    "transformIgnorePatterns": [
      "node_modules/(?!(jest-)?react-native|react-clone-referenced-element|@react-native-community|expo(nent)?|@expo(nent)?/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base)"
    ]
}
```
// .babelrc
```
{
  "presets": ["react-native"]
}
```

Run `npm test`