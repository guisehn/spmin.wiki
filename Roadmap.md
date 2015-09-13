## Priority: 1
[ ] Update README.md regarding `AddToHead` attribute

[x] Move all minified assets to a new `SPMin` folder in Style Library's root folder. For `/Style Library/x/y/z.spm.css`, generate something like `/Style Library/SPMin/x-y-z.css`

## Priority: 2
[ ] Add cache invalidation based on file content's hash. For `/Style Library/x/y/z.spm.css`, generate something like `/Style Library/SPMin/x-y-z-5f039b4ef0058a1d652f13d612375a5b.css` whereas `5f039b4ef0058a1d652f13d612375a5b` is the hash for the file's content

[ ] Write automated tests: test behavior for classes that are decoupled from SharePoint, and also write tests that connects to SharePoint using CSOM and tests the real event receiver working.