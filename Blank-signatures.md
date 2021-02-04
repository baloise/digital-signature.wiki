> Why did bother to write this macro?

> Why is [this strange error message](https://github.com/baloise/digital-signature/pull/62) displayed when I insert the macro?

> Isn't this un-wikish?

> Why provide [markdown support](https://github.com/baloise/digital-signature/issues/4) when we already have a rich text editor?


Well exactly, digital-signature is situated on the warp between the world of wiki, where everyone can always edit anything and the world of compliance and contracts.

We want to ensure that ...
1. Nobody can modify a signed document or cut-and-paste a signature to a different document.
1. Nobody can withdraw a signature or change its date.

Therefore all signed content needs to go into the macro title and body.
We reduced the macro body from full confluence features to markdown without links and embedded HTML, because we must ensure that from one page load to the other the content stays the same.

But most important there needs to be content, other wise you a giving a [blank signature](https://www.merriam-webster.com/dictionary/blank%20signature).



**See also**

- https://github.com/baloise/digital-signature/issues/46#issuecomment-620633969
- https://github.com/baloise/digital-signature/issues/51
- https://github.com/baloise/digital-signature/issues/1#issuecomment-391788012
