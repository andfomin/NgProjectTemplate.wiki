#### Message
Warning : A "baseHref" path must be specified in .angular-cli.json and it must start and end with a slash.

#### Explanation
You might see that message during publishing the project. Make sure you have specified a path in _.angular-cli.json_. It may be a root path like
```
  "apps": [
    {
      "root": "src",
      "outDir": "dist",
      "baseHref": "/",
```
or a nested path like
```
  "apps": [
    {
      "root": "src",
      "outDir": "dist",
      "baseHref": "/my/ng/app/",
```

You might see the following text in the Output window when publishing the project:
> Path "Value cannot be found." is specified as "baseHref" in .angular-cli.json.

One of the causes may be an outdated version of Angular CLI. Old versions of the CLI didn't support the `"baseHref"` property in _.angular-cli.json_.
