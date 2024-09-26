the purpose of this project is to generate fields map from struct.
```
    tagI1 := Define("../")
    err := tagI1.Generate()
    if err != nil {
        logrus.Error(err)
        return
    }
    fmt.Sprintf("%v", tagI1)
```