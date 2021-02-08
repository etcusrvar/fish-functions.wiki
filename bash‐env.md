### Example

* Add to $__fish_config_dir/config.fish. Used to load environment variables from /etc/profile, among others.
```fish
if status is-login || set -q SSH_CLIENT
    bash-env -o "--login"
end
```
