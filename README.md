# Form

Type-safe composable forms with validation, field state tracking, and headless rendering for Canopy applications.

## Overview

This package provides a declarative way to build forms using **applicative composition**. You define the shape of your output type, append fields with validators, and the library handles state management, validation, and rendering.

```canopy
import Form
import Form.Field as Field
import Form.Validate as Validate
import Form.View as View

type alias LoginData =
    { email : String
    , password : String
    }

loginForm : Form.Form LoginData
loginForm =
    Form.succeed LoginData
        |> Form.append
            (Field.emailField
                { id = Form.FieldId "email"
                , label = "Email"
                , placeholder = "you@example.com"
                , disabled = False
                , validator = Validate.all [ Validate.required, Validate.email ]
                , parse = identity
                }
            )
        |> Form.append
            (Field.passwordField
                { id = Form.FieldId "password"
                , label = "Password"
                , placeholder = ""
                , disabled = False
                , validator = Validate.all [ Validate.required, Validate.minLength 8 ]
                , parse = identity
                }
            )
```

## Architecture

The package is split into four modules:

- **Form** -- Core types (`Form`, `Model`, `Msg`) and TEA integration (`init`, `update`, `fill`, `submit`). Forms compose with `succeed` and `append`.
- **Form.Field** -- Pre-built field constructors (`textField`, `emailField`, `passwordField`, `checkboxField`, etc.) that produce `Form` values.
- **Form.Validate** -- Composable validators (`required`, `minLength`, `email`, `int`, `float`, `pattern`, etc.) that can be combined with `all`, `andThen`, and `map`.
- **Form.View** -- Headless rendering helpers that produce semantic HTML with ARIA attributes but no imposed styles.

## Integration

Store a `Form.Model` in your application model and delegate `Form.Msg` to `Form.update`:

```canopy
type alias Model =
    { formModel : Form.Model
    }

type Msg
    = FormChanged Form.Msg
    | Submit LoginData

update : Msg -> Model -> ( Model, Cmd Msg )
update msg model =
    case msg of
        FormChanged formMsg ->
            ( { model | formModel = Form.update formMsg model.formModel }
            , Cmd.none
            )

        Submit loginData ->
            -- handle submission
            ( { model | formModel = Form.setSubmitting model.formModel }
            , sendLoginRequest loginData
            )

view : Model -> Html Msg
view model =
    View.toHtml
        { onSubmit = Submit
        , onChange = FormChanged
        , validation = Form.ValidateOnBlur
        }
        loginForm
        model.formModel
```

## Validation Strategies

Control when validation errors become visible to the user:

- `ValidateOnSubmit` -- errors shown only after the form is submitted
- `ValidateOnBlur` -- errors shown after a field loses focus
- `ValidateOnChange` -- errors shown immediately as the user types

## Custom Rendering

Use `View.filledFields` to get field metadata for fully custom rendering instead of the default `View.toHtml`:

```canopy
view : Model -> Html Msg
view model =
    let
        fields =
            View.filledFields loginForm model.formModel Form.ValidateOnBlur
    in
    Html.div []
        (List.map myCustomFieldRenderer fields)
```

## Cross-Field Validation

Use `Form.andThen` for validation that depends on multiple field values:

```canopy
passwordForm =
    Form.succeed Tuple.pair
        |> Form.append passwordField
        |> Form.append confirmField
        |> Form.andThen (\( pw, confirm ) ->
            if pw == confirm then
                Form.succeed pw
            else
                Form.fail (Form.FieldId "confirm") "Passwords do not match"
        )
```
