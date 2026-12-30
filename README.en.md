[Português](README.md) · **English**

# Form validation with JavaScript

A sign-up page that checks its fields in the browser and shows, next to each one, whether it is correct or what needs fixing. The interface is in Portuguese.

This is a study project, built while following a video by **Felipe Rocha**, from **Full Stack Club**.

## Validation rules

The check runs when you click **Enviar** (Submit):

| Field | Rule |
| --- | --- |
| Username | Cannot be empty |
| Email | Must have a valid format |
| Password | Must have at least 7 characters |
| Password confirmation | Must match the password |

When every field passes, the project logs a message to the browser console. It does **not** create accounts or send data to a server.

## Tech stack

HTML5 · CSS3 · JavaScript · Font Awesome · Google Fonts

## Getting started

There is nothing to install. Clone the repository and open `index.html` in your browser:

```bash
git clone https://github.com/eubastosdev/estudos_formulario.git
```

The icons and font need an internet connection to load.

## Project structure

```text
index.html    Form fields
styles.css    Appearance plus error and success states
scripts.js    Validation rules and messages
```

## What I practiced

- Intercepting the submission with `preventDefault()`
- Reading and comparing field values
- Validating an email with a regular expression
- Showing errors and success by switching CSS classes

## Next steps

- [ ] Validate each field as the person types
- [ ] Reject names made only of spaces
- [ ] Announce errors to screen readers with `aria-invalid` and `aria-describedby`

## Credits

Based on a video by **Felipe Rocha**, from **Full Stack Club**.

## Author

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
