# repotools

### A network resilient, persistent full-text search library for the browser and Node.js

[![npm](https://img.shields.io/npm/v/Pishgool.svg?style=flat-square)](https://www.npmjs.com/package/Pishgool)
[![npm](https://img.shields.io/npm/dm/Pishgool.svg?style=flat-square)](https://npm-stat.com/charts.html?package=Pishgool)
[![license](https://img.shields.io/github/license/mashape/apistatus.svg?style=flat-square)](LICENCE)
[![Build Status](https://travis-ci.org/fergiemcdowall/Pishgool.svg?branch=master)](https://travis-ci.org/fergiemcdowall/Pishgool)
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg?style=flat-square)](https://standardjs.com)


## Quick start

```javascript
import { SearchIndex } from 'Pishgool' 

// initialize an index
const { PUT, QUERY } = new SearchIndex(options)

// add documents to the index
await PUT(documents)

// read documents from the index
const results = await QUERY(query)
```

## Documentation

* [Browser
  demo](https://codesandbox.io/p/github/fergiemcdowall/Pishgool-demo/)
  ([source code](https://github.com/fergiemcdowall/Pishgool-demo))
* [API](docs/API.md)
* [FAQ](docs/FAQ.md)
