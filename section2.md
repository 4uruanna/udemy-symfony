# Section 2 - Les fondations pour comprendre

1. Create new project

```shell
# Complete web application:
symfony new monpremierprojet --version="8.0.*" --webapp

# Microservice, console application or API:
symfony new monpremierprojet --version="8.0.*" 
```

2. Root directories

| path           | description                |
|:---------------|:---------------------------|
| `bin`          | Binaries                   |
| `config`       | Configuration              |
| `migrations`   | Doctrine migrations        |
| `public`       | Public assets (JS, CSS...) |
| `src`          | Controllers & entities     |
| `templates`    | Views                      |
| `tests`        | Tests                      |
| `translations` | Translations               |
| `var`          | Cache & logs               |
| `vendor`       | External dependencies      |

3. Run local server

```shell
cd ./monpremierprojet

symfony serve
```

4. Create new controller

```shell
symfony console make:controller Home
```

5. Update the [controller](./monpremierprojet/src/Controller/HomeController.php)

6. Update the [template](./monpremierprojet/templates/home/index.html.twig)

## Twig

Dump value

```html
dump(values)
```

For loop

```html
{% for value in values %}
  {{ value }}
{% endfor %}
```

Extends and block

```html
{% extends 'base.html.twig' %}

{% block custom_block %}Home page{% endblock %}


{% block body %}
  <!-- ... -->
```
