## Scoped styles

If you want to make the CSS of a component relevant only to that component itself, you can use the `scoped` attribute (or alternatevely, `data-scoped`)

### How does it work?

When you use the `scoped` attribute, the original element is nested within a randomly custom element, and as such is placed in the shadow DOM and isolated from the rest of the document. 

E.G.: This code...

    <div scoped>
        <p>Hello</p>
        <style>p {color: green;}</style>
    </div>

...will render as:

    <scoped-fo3ktvlm9ze id="test">
        <div scoped>
            <p>Hello</p>
            <style>p {color: green;}</style>
        </div>
    </scoped-fo3ktvlm9ze>

## Normalization

boosted-html automatically imports [modern normalize](https://github.com/sindresorhus/modern-normalize) in the `<head>` of the document.

**Note:** modern normalize will not apply to scoped elements, so to disable it when using a CSS framework you can just set a scoped style to the body