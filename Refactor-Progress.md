The purpose of this document is to track the parser architecture refactor works on [#114](https://github.com/apiaryio/snowcrash/issues/114).

## Parser Architecture Refactor

The main interest are `***Parser.h` files with the exception of the `UriParser.h` file and the `parse()` route. Necessary Markdown-AST processing files were already refactored and are not included in this list.

The list is ordered in the way the work should be done (first to last):

- [x] `AssetParser.h`
- [x] `HeadersParser.h`
- [x] `PayloadParser.h`
- [x] `ParameterDefinitionParser.h`
- [x] `ParametersParser.h`
- [x] `ActionParser.h`
- [x] `ResourceParser.h`
- [ ] `ResourceGroupParser.h`
- [ ] `BlueprintParser.h`
- [ ] `snowcrash.cc`

> Note: Section parsers are now solely a partial specifications of `SectionProcessor`.

### Test Refactor
Tests should be refactored alongside with the respective files mentioned above, as such they are not listed on this Wiki.

> Note: Tests should no longer construct Markdown AST, instead parse blueprint snippets using provided `SectionParserHelper::parse()`