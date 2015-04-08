#Edit custom rules file
![edit_rules](https://raw.githubusercontent.com/webpatch/Web-Page-Cleaner/master/screenshot/e_edit_rules.png)  
choose “Edit custom rules file”, open the rules file.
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
    }
]
```

##Params description

|params|type|description|
|---|---|---|
|`site`|string|which site do you want to apply rules, you can use RegEx (start with `^`) or Wildcards (`*`)|
|`holdTag`|string|The article's container tag selector (optional)|
|`removeTags`|string array|The container's tag selectors that need to be removed (optional)|
|`css`|string|custom css text ,single line (optional)|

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
Save. Disable and then enable the extension again.


