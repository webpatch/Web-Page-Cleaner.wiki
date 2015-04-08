#Edit custom rules file

## Example
```
[
    {
        "site":"http://sample.com/*",
        "hold":".post",
        "delete":[
            "#deleteTags1",
            ".deleteTags2"
        ],
        "css":"body{backgroud-color:#fff;}"
    },
    {
        "site":"http://hikiny.com/*",
        "hold":".post"
    }
]
```

##Params description

|params|type|description|
|---|---|---|
|`site`|string|which site do you want to apply rules, you can use RegEx (start with `^`) or Wildcards (`*`)|
|`holdTag`|string|The article's container tag selector|
|`removeTags`|string array|The container's tag selectors that need to be removed|
|`css`|multi-line string|custom css text <br><b>Warning: Don't delete `/* */`<b>|

> All tag selector based on jQuery

##Modify Example

```
[
    {
        "site":"http://sample.com/*",
        "hold":".post",
        "delete":[
            "#deleteTags1",
            ".deleteTags2"
        ],
        "css":"body{backgroud-color:#fff;}"
    },
    {
        "site":"http://hikiny.com/*",
        "hold":".post"
    }
]
```
Save.Disable and then enable the extension.


