## Floating language selector - inline css

```
<div id="lang" style="font-family: 'Open Sans', Arial, Helvetica, Verdana, sans-serif; background: #333; position: fixed; right: 0; top: 150px; padding: 1em;">
    <ul style="font-family: 'Open Sans', Arial, Helvetica, Verdana, sans-serif; margin: 0; padding: 0;font-family: 'Open Sans', Arial, Helvetica, Verdana, sans-serif; margin: 0; padding: 0;">
        {{#each languages}}
            <li style="font-family: 'Open Sans', Arial, Helvetica, Verdana, sans-serif; list-style-type: none; font-size: 14px; text-align: center;">
                <a href="{{url}}" style="font-family: 'Open Sans', Arial, Helvetica, Verdana, sans-serif; list-style-type: none; font-size: 14px; text-align: center; text-decoration: none; color: rgba(255,255,255,.7)!important;">{{short_name}}</a>
            </li>
        {{/each}}            
    </ul>
</div>
```