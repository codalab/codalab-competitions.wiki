Create 2 buckets, 1 public and 1 private, for example:

* `coda-private`
* `coda-public`

## `coda-private`

Set bucket permissions so it is not publicly readable.


Set this CORS configuration:

```json
[
    {
        "origin": ["*"],
        "responseHeader": ["Content-Type"],
        "method": ["GET", "PUT", "OPTIONS", "HEAD"],
        "maxAgeSeconds": 3600
    }
]
```

## `coda-public`

Set the public to publicly readable by all users:

![image](https://user-images.githubusercontent.com/2185159/38580026-b7f75530-3cbd-11e8-8817-ace0ac8703a2.png)
