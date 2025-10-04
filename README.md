## Antora Docs Testing

### Why?
To test the ability to build, compile and deploy a distributed doc setup using maven dependencies for managing all doc pages/content etc.

### Modules

1. [docs-no-gen](docs-no-gen) - app that has docs that doesn't gen anything
2. [docs-not-app](docs-not-app) - repo that contains overview docs, no code, no app, no gen
3. [docs-with-gen](docs-with-gen) - app that has docs, but also gen's from code too (doesn't actually but would put into the target dir)
4. [docs-whole-thing](docs-whole-thing) - the place where it's all processed, doesn't contain docs, just the **doing** i.e. poms, actual antora gen to HTML etc.
5. [root-parent-pom](root-parent-pom) - contains all dep management, plugins used in all other 'repos' and their modules

### How to run?

1. each module run a `mvn clean install` so -docs are installed to local `.m2`
```bash
mvn -f root-parent-pom clean install \
  && mvn -f docs-no-gen clean install \
  && mvn -f docs-not-app clean install \
  && mvn -f docs-with-gen clean install
```
2. in `docs-whole-thing`, run `mvn antora` and watch the magic unfold
```bash
mvn -f docs-whole-thing clean antora
```
3. in [the generated content](docs-whole-thing/target/site), view the HTML page

### Guides/References
- [antora maven plugin](https://docs.antora.org/maven-plugin/latest/)
- [antora docs](https://docs.antora.org/antora/latest/)