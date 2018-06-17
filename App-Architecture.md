# General Architecture
![The various elements of an app’s architecture](https://11m5ki43y82budjol1gjvv5s-wpengine.netdna-ssl.com/wp-content/uploads/2018/04/mobile-app-architectures.jpg)


# Model-View-Presenter
[Good MVP app example](https://github.com/MindorksOpenSource/android-mvp-architecture)
## Full project structure
![](https://camo.githubusercontent.com/141194a891f1fcd6e0389f02bb543fa5dceee151/68747470733a2f2f6a616e69736861722e6769746875622e696f2f696d616765732f6d76702d6170702d706963732f6d76702d70726f6a6563742d7374727563747572652d6469616772616d2e706e67)
## Architecture Blueprint
![](https://camo.githubusercontent.com/b6d28b8dca9127b5cf6cc5ebba7f0099c53946ab/68747470733a2f2f6a616e69736861722e6769746875622e696f2f696d616765732f6d76702d6170702d706963732f6d76702d617263682e706e67)

1. **Model: It is responsible for handling the data part of the application.**
1. **View: It is responsible for laying out the views with specific data on the screen.**
1. **Presenter: It is a bridge that connects a Model and a View. It also acts as an instructor to the View.**

_[Full MVP description](https://blog.mindorks.com/essential-guide-for-designing-your-android-app-architecture-mvp-part-1-74efaf1cda40#.lkml1yggq)_

_[Problems that may appear](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ee658108(v=pandp.10))_