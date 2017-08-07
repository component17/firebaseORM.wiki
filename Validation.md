```js
        let fields = {
            name: {
                required: true,
                type: String,
                min: 3,
                max: 20
            },
            email: {
                required: true,
                type: 'email',
            },
            password: {
                required: true,
                type: String,
                regex: /^[a-z0-9]{3,32}$/i
            },
            phone: {
                type: Number,
                defaults: 89663632121
            }
};
```

## fields type
| type | description |
|----| ----------|
| String | String |
| Number | Number |
| email | email |
