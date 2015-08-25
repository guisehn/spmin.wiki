## Priority: 1
[ ] Create a new release -- there are features done that are not in the latest release

[ ] Update README.md regarding `AddToHead` attribute

[x] `IncludeOnce` attribute in registration controls: won't add the script/CSS again if it is already on page, with default value to `true` -- currently there is no checking around that

## Priority: 2
[x] Make CssRegistration always render inside `<head>` tag, even if it's placed outside it

[ ] Cache invalidation for minified files based on modification timestamp, adding it in query string (test performance before implementing) - it is not the best cache invalidation practice, but it would work well before implementing the hash-based file names.

## Priority: 3
[ ] Write automated tests: test behavior for classes that are decoupled from SharePoint, and also write tests that connects to SharePoint using CSOM and tests the real event receiver working.

## Priority: 4
[ ] Move all minified assets to a new `SPMin` folder in Style Library's root folder. For `/Style Library/x/y/z.spm.css`, generate something like `/Style Library/SPMin/x-y-z.css`

[ ] Add cache invalidation based on file content's hash. For `/Style Library/x/y/z.spm.css`, generate something like `/Style Library/SPMin/x-y-z-5f039b4ef0058a1d652f13d612375a5b.css` whereas `5f039b4ef0058a1d652f13d612375a5b` is the hash for the file's content