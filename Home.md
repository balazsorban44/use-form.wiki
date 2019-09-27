# Documentation (🚧 WIP)
This is the documentation of `another-use-form-hook` v3.

## useForm
### parameters
#### name
#### initialState
#### <a name="use-form-validators"></a>validators
#### <a name="use-form-onSubmit"></a>onSubmit
See: [onSubmit](#form-provider-onSubmit)
#### <a name="use-form-onNotify"></a>onNotify
See: [onNotify](#form-provider-onNotify)
### return
#### <a name="return-name"></a>name
#### fields
#### handleChange
#### handleSubmit
#### loading
#### inputs

## FormProvider
### props
#### children
#### initialStates
#### <a name="form-provider-validators"></a>validators
#### <a name="form-provider-onSubmit"></a>onSubmit
#### <a name="form-provider-onNotify"></a>onNotify
```ts
({name: string, fields: FormFields, notify: NotifyCallback, setLoading: LoadingCallback }) => void
```
This is the function that gets executed when you call `handleSubmit`.
You can define it either globally as a prop of FormProvider, 
or provide it as a parameter of [useForm](#useForm).

#### onNotify <a name="form-provider-onNotify"></a>