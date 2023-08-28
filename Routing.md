boosted-html comes with a minimalist router called boosted-router. You can enable it in a div using the `route` attribute, like this:

    <div route>
        <a href="/route.html">Hello!</a>
    </div>

An event listener will be attached to the anchor that will prevent the default behavior, swap the body of the document with the body of the route and change the URL with the Histroy API, which is also used for back and forward navigation. If the URL does not allow CORS or it's not an HTML file, the anchor will fallback to default behavior. 

**Note**: the router only works with anchors. Forms will be implemented in the future. 

## Best practices

If you need a `<link>` or `<script>` tag to be the present across the entire website, keep it in the head. If any of these tags is relevant only to a single page, keep it in the body. 

    