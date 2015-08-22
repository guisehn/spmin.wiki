- Create a new release

- [Priority: 3] Write unit tests
- [Priority: 2] `IncludeOnce` attribute in registration controls: won't add the script/CSS again if it is already on page, with default value to `true` -- currently there is no checking around that
- [Priority: 3] Make CssRegistration always render inside `<head>` tag
- [Priority: 3] Cache invalidation for minified files based on modification timestamp (test performance before implementing)
- [Priority: 4] Move all minified assets to a new `SPMin` folder in Style Library's root folder. And add cache invalidation based on file content's hash.