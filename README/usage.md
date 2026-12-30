Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-social
```

Then list your profiles, in the order to show them:

```yaml
params:
  social:
    - https://www.youtube.com/c/AuthenticGermanLearning
    - https://www.instagram.com/authenticgermanlearning/
    - https://t.me/AuthenticGermanLearning
```

And show them in a layout, with the names next to the icons if you like:

```go-html-template
{{ partial "footer/social" (dict "Class" "social" "AddLabel" true) }}
```

The icons come from [font-font-awesome](https://github.com/faetools/font-font-awesome) through [module-css-bundler](https://github.com/faetools/module-css-bundler), so each page needs `{{ partial "head/css" . }}` in its head.

To link to one profile somewhere else, `get/social` returns them all by name:

```go-html-template
{{ with (partial "get/social" .).youtube }}
	<a href="{{ .followURL }}">Watch us on {{ .name }}</a>
{{ end }}
```
