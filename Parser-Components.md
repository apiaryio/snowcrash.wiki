Components of the Snow Crash parser – libraries and logical units. 


- [**Sundown**](https://github.com/apiaryio/sundown)

  _Markdown lexical & syntactical analysis_.

- [**Markdown Parser**](https://github.com/apiaryio/markdown-parser) (`mdp`)

  _Wraps Sundown, provides C++ Markdown AST_.

- **Snow Crash Parser Library** (`scpl`)

  _Section-oriented Markdown AST processor infrastructure_. To be separated from Snow Crash itself.
 
- **MSON parser** (`mson`)

  _[MSON](https://github.com/apiaryio/mson) parser built on top of `scpl`._ To be separated from Snow Crash itself.

- [**Snow Crash**](https://github.com/apiaryio/snowcrash) (`snowcrash`)

  _[API Blueprint](https://github.com/apiaryio/api-blueprint) parser_.

> **NOTE:** The name in parentheses denotes the C++ namespace or the respective component
