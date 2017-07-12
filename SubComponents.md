# SubComponents

![](https://github.com/cacato86/DaggerPlayground/blob/2-subcomponents/diagram/SubComponent.png)

### How to use:

_Application.class_
```
applicationComponent = DaggerApplicationComponent.builder()
                       .applicationModule(new ApplicationModule(this))
                       .build();
```

_Activity.class_
```
activityComponent = applicationComponent.add(new ActivityModule(this));
```

Finally in the class that needs the component:
```
activityComponent.inject(this);
```

