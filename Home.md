# Documentation (🚧 WIP)
This is the documentation of `another-use-form-hook` v3.

## useForm
### parameters
#### name
#### <a name="use-form-validators"></a>validators
#### <a name="use-form-submit"></a>submit
See: [submit](#form-provider-submit)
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
#### initialState
#### <a name="form-provider-validators"></a>validators
#### <a name="form-provider-submit"></a>submit
```ts
({name: string, fields: FormFields, notify: NotifyCallback, setLoading: LoadingCallback }) => void
```
This is the function that gets executed when you call `handleSubmit`.
You can define it either globally as a prop of FormProvider, 
or provide it as a parameter of (useForm)[#useForm].

#### onNotify <a name="form-provider-onNotify"></a>