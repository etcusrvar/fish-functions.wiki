Helps with using multiple config paths.

For a given `<path>`,
* Adds<sup>[[1]](#footnote1)</sup> `<path>/completions` to `fish_complete_path`
* Sources `<path>/conf.d/*` files (if any)
* Adds<sup>[[1]](#footnote1)</sup> `<path>/functions/*` subdirectories (if any) and `<path>/functions` to `fish_function_path`
* Sources `<path>/config.fish` (if it exists)

<a name="footnote1">1.</a> Prepends, or brings to the front of the list

### Usage

`> fish-config-paths add <path>[, <path>]`

### Examples

* Add to $__fish_config_dir/config.fish. This is helpful if you have `fisher_path` defined.
```fish
source $fisher_path/functions/fish-config-paths.fish
fish-config-paths add \
    $fisher_path \
    $__fish_config_dir/foo \
    ~/fish \
    $__fish_config_dir
```

* While working on a project.
```fish
cd foo-project
fish-config-paths add .
```
