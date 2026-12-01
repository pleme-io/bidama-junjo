# bidama-junjo

junjo (順序): ordering — sort, binary search, min_by

junjo (順序): a blue bidama: ordering — sort, binary search, min_by

## Use

In a project's Bluefile:

```
source("bidama-junjo", "github:pleme-io/bidama-junjo", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("junjo", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/junjo/junjo.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/junjo` with its history.
