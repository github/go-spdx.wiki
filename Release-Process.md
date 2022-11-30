### 1. Clean up dependencies _(Removes any packages no longer in use.)_

```sh
go mod tidy
```

View generated documentation at: http://localhost:6060/pkg/github.com/github/spdx-expression/spdxexp

### 2. Generate documentation to be sure it is correct

```sh
godoc -http=:6060 &
```
    
### 3. [Draft a new release](https://github.com/github/spdx-expression/releases/new)

    1. Choose a tag -> type new tag number starting with a `v` and following [Semantic Versioning](https://semver.org/) principles (e.g. v0.2.0)
    1. Set title (e.g. Release v0.2.0)
    1. Write release notes including sections: ([example](https://github.com/github/spdx-expression/releases/tag/v0.2.0))
        1. Overview - brief description of the primary change(s)
        1. Require Action for Upgrading - list any steps that are required to update to this version
        1. Details - include a subsection with a description, examples, and other details for each change that impacts usage or functioning
        1. What's Changed - simple list of major changes and link to diff from previous release to this release

#### 4. Release to go packages

