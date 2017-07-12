# Brief summary

## 1 - Dependant Components

![](https://github.com/cacato86/DaggerPlayground/blob/1-dependency_components/diagram/DependenciesComponents.png)

### How to use:

_Application.class_
```
applicationComponent = DaggerApplicationComponent.builder()
                       .applicationModule(new ApplicationModule(this))
                       .build();
```

_Activity.class_
```
activityComponent = DaggerActivityComponent.builder()
                    .applicationComponent(getApplicationComponent())
                    .activityModule(new ActivityModule(this))
                    .build();
```

Finally in the class that needs the component:
```
activityComponent.inject(this);
```

