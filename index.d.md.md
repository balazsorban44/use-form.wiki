# Table of contents

* [index.d.ts][SourceFile-0]
    * Functions
        * [useForm][FunctionDeclaration-0]
        * [getForms][FunctionDeclaration-1]
        * [FormProvider][FunctionDeclaration-2]
    * Interfaces
        * [ChangeHandler][InterfaceDeclaration-0]
        * [UseForm][InterfaceDeclaration-1]
        * [FormProviderProps][InterfaceDeclaration-4]
    * Types
        * [SubmitCallback][TypeAliasDeclaration-0]
    * Variables
        * [default][VariableDeclaration-0]

# index.d.ts

## Functions

### useForm

Set up a form, or hook into one deifned in `FormProvider`.

```typescript
function useForm<N extends string, F extends FieldValues, V extends Validators<F>, S extends SubmitCallback<N, F>>(useFormParams: { name: N; initialState?: F | undefined; validators?: V | undefined; onSubmit?: S | undefined; onNotify?: NotifyCallback<F, NotificationType> | undefined<F>; }): UseForm<N, F, V, keyof ReturnType<V>, S>;
```

**Type parameters**

| Name | Constraint                                     |
| ---- | ---------------------------------------------- |
| N    | string                                         |
| F    | FieldValues          |
| V    | Validators<F>       |
| S    | [SubmitCallback][TypeAliasDeclaration-0]<N, F> |

**Parameters**

| Name          | Type                                                                                                                                                                                |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| useFormParams | { name: N; initialState?: F &#124; undefined; validators?: V &#124; undefined; onSubmit?: S &#124; undefined; onNotify?: NotifyCallback<F, NotificationType> &#124; undefined<F>; } |

**Return type**

[UseForm][InterfaceDeclaration-1]<N, F, V, keyof ReturnType<V>, S>

----------

### getForms

Returns an unmutable object
that contains all the forms in the FormContext.

```typescript
function getForms(): Forms<Object>;
```

**Return type**

Forms<Object>

----------

### FormProvider

Should be declared as high as possible (preferebly in App) in 
the component tree to survive unmounts of the form components.
This way, the form data is saved, even if the user navigates
away from any of the form, as long as the component holding
this provider is not unmounted.

```typescript
function FormProvider<T extends Forms<Object>, N1 extends NotificationHandler<NotificationType>, N2 extends NotificationHandler<SubmitNotificationType>>(props: FormProviderProps<T, N1, N2>): Element;
```

**Type parameters**

| Name | Constraint                                                                                       |
| ---- | ------------------------------------------------------------------------------------------------ |
| T    | Forms<Object>                                                         |
| N1   | NotificationHandler][TypeAliasDeclaration-14]<[NotificationType>       |
| N2   | NotificationHandler<SubmitNotificationType> |

**Parameters**

| Name  | Type                                                   |
| ----- | ------------------------------------------------------ |
| props | [FormProviderProps][InterfaceDeclaration-4]<T, N1, N2> |

**Return type**

Element

## Interfaces

### ChangeHandler

```typescript
interface ChangeHandler<F, V> {
    (fields: Partial<F>, validations?: V[] | undefined<V>): void;
    (event: FormEvent<Element>, validations: Array<V>): void;
}
```

**Type parameters**

| Name |
| ---- |
| F    |
| V    |
#### Call

```typescript
(fields: Partial<F>, validations?: V[] | undefined<V>): void;
```

**Parameters**

| Name        | Type                    | Description                                                                                                                                                                    |
| ----------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| fields      | Partial<F>              | An object. The property names must correspond
to one of the fields in `initialState`.                                                                                          |
| validations | V[] &#124; undefined<V> | When field values change, they are validated
automatically. By default, only validations with
corresponding names are run, but you can override
which validations to run here. |

**Return type**

void

```typescript
(event: FormEvent<Element>, validations: Array<V>): void;
```

**Parameters**

| Name        | Type               | Description                                                                                                                                                                    |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| event       | FormEvent<Element> | event.target.{name, value, type, checked} are used
to infer the intended change.                                                                                               |
| validations | Array<V>           | When field values change, they are validated
automatically. By default, only validations with
corresponding names are run, but you can override
which validations to run here. |

**Return type**

void


----------

### UseForm

```typescript
interface UseForm<N, F, V, KV, OnSubmitCallback extends (args: any[]) => any> {
    name: N;
    fields: FieldValuesAndErrors<F>;
    hasErrors: boolean;
    handleChange: ChangeHandler<F, KV>;
    handleSubmit: (event?: FormEvent<Element> | undefined) => ReturnType<OnSubmitCallback>;
    loading: boolean;
    inputs: InputPropGenerators<F>;
    validators: V;
}
```

**Type parameters**

| Name             | Constraint           |
| ---------------- | -------------------- |
| N                |                      |
| F                |                      |
| V                |                      |
| KV               |                      |
| OnSubmitCallback | (args: any[]) => any |

**Properties**

| Name         | Type                                                                          | Optional | Description                                                                                                                                                                                                                                                                                                                                   |
| ------------ | ----------------------------------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name         | N                                                                             | false    | Name of the form                                                                                                                                                                                                                                                                                                                              |
| fields       | FieldValuesAndErrors<F>                             | false    | An object containing all the fields' values and
if they are valid.                                                                                                                                                                                                                                                                            |
| hasErrors    | boolean                                                                       | false    | `true` if any of the fields contains an error.
To determine the error status of each fields individually,
have a look at the `fields`                                                                                                                                                                                                         |
| handleChange | [ChangeHandler][InterfaceDeclaration-0]<F, KV>                                | false    | Call it to respond to input changes.                                                                                                                                                                                                                                                                                                          |
| handleSubmit | (event?: FormEvent<Element> &#124; undefined) => ReturnType<OnSubmitCallback> | false    | Invokes `onSubmit`. Before that, it runs all field
validations, and if any of them fails, a notification
is emitted with type `validationErrors` and a list of
failed validations.                                                                                                                                                            |
| loading      | boolean                                                                       | false    | Tells if there is some async operation running in the form,
like sending data to server. Can be used to for example disable
the UI while something happens that we should wait for.                                                                                                                                                           |
| inputs       | InputPropGenerators<F>                              | false    | A convinient way to connect input fields to certain values
in the form.
Instead of using `handleChange` and define
`name`, `id` `type` and `value` attributes individually 
on each input elements,
you can use `inputs` to spread all the necessary props.
([For more, see the docs](https://github.com/balazsorban44/use-form/wiki#inputs)) |
| validators   | V                                                                             | false    |                                                                                                                                                                                                                                                                                                                                               |

----------

### FormProviderProps

```typescript
interface FormProviderProps<T, N1, N2> {
    children: ReactElement<any, string | (props: any) => ReactElement<any, string | any | (new (props: any) => Component<any, any, any>)> ... | new (props: any) => Component<any, any, any>>;
    initialState: T;
    validators?: AllValidators<T> | undefined<T>;
    onSubmit?: SubmitFunction<T, N2, Form<T>, keyof T> | undefined<T, N2, Form<T>, keyof T>;
    onNotify?: N1 | undefined;
}
```

**Type parameters**

| Name |
| ---- |
| T    |
| N1   |
| N2   |

**Properties**

| Name         | Type                                                                                                                                                                                                | Optional | Description                                                             |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------- |
| children     | ReactElement<any, string &#124; (props: any) => ReactElement<any, string &#124; any &#124; (new (props: any) => Component<any, any, any>)> ... &#124; new (props: any) => Component<any, any, any>> | false    | You can utilize useForm anywhere from this element down the tree.       |
| initialState | T                                                                                                                                                                                                   | false    | Give the initial state of the forms.                                    |
| validators   | AllValidators<T> &#124; undefined<T>                                                                                                                                                                | true     | The validators for the forms. Mirrors the structure of `initialState`.  |
| onSubmit     | SubmitFunction<T, N2, Form<T>, keyof T> &#124; undefined<T, N2, Form<T>, keyof T>                                                                                        | true     |                                                                         |
| onNotify     | N1 &#124; undefined                                                                                                                                                                                 | true     |                                                                         |

## Types

### SubmitCallback

```typescript
type SubmitCallback<N, F, T = any> = (submitParams: { name?: N | undefined; fields: F; setLoading: Dispatch<SetStateAction<boolean>>; notify: NotifyCallback<F, SubmitNotificationType>; }) => T;
```

**Type parameters**

| Name | Default |
| ---- | ------- |
| N    |         |
| F    |         |
| T    | any     |

**Type**

(submitParams: { name?: N | undefined; fields: F; setLoading: Dispatch<SetStateAction<boolean>>; notify: NotifyCallback<F, SubmitNotificationType>; }) => T

## Variables

### default

Context that holds the forms 

```typescript
var default: {}<any>;
```

**Type**

{}<any>

[SourceFile-0]: index.d.md#indexdts
[FunctionDeclaration-0]: index.d.md#useform
[TypeAliasDeclaration-0]: index.d.md#submitcallback
[InterfaceDeclaration-1]: index.d.md#useform
[FunctionDeclaration-1]: index.d.md#getforms
[FunctionDeclaration-2]: index.d.md#formprovider
[InterfaceDeclaration-4]: index.d.md#formproviderprops
[InterfaceDeclaration-0]: index.d.md#changehandler
[InterfaceDeclaration-1]: index.d.md#useform
[InterfaceDeclaration-0]: index.d.md#changehandler
[InterfaceDeclaration-4]: index.d.md#formproviderprops
[TypeAliasDeclaration-0]: index.d.md#submitcallback
[VariableDeclaration-0]: index.d.md#default