## Scoped styles

If you want to make the CSS of a component relevant only to that component itself, you can use the `scoped` attribute.

### How does it work?

When you use the `scoped` attribute, an `all:initial` rule is applied to the element to avoid outside interactions. To avoid that the component CSS conflicts with existing one, a random class is generated for the element and added as a prefix to all CSS blocks

E.G.: This code...

    <div scoped>
        <p>Hello</p>
        <style>p {color: green;}</style>
    </div>

...will render as:

    <div scoped="" class="TRXf5vJ4VDbuxYODymAqdHn1mL7in5KzqQ0zU8pePoI3w2HUWfAiEr0lN42CCdPY" style="all:initial">
        <p>Hello</p>
        <style>.TRXf5vJ4VDbuxYODymAqdHn1mL7in5KzqQ0zU8pePoI3w2HUWfAiEr0lN42CCdPY p {color: green;}</style>
    </div>

## Normalization

boosted-html automatically imports [modern normalize](https://github.com/sindresorhus/modern-normalize) in the `<head>` of the document.

**Note:** modern normalize will not apply to scoped elements, so to disable it when using a CSS framework you can just set a scoped style to the body