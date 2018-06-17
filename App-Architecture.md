# General Architecture
![The various elements of an app’s architecture](https://11m5ki43y82budjol1gjvv5s-wpengine.netdna-ssl.com/wp-content/uploads/2018/04/mobile-app-architectures.jpg)


# Model-View-Presenter
[Good MVP app example](https://github.com/MindorksOpenSource/android-mvp-architecture)
## Full project structure
![](https://camo.githubusercontent.com/141194a891f1fcd6e0389f02bb543fa5dceee151/68747470733a2f2f6a616e69736861722e6769746875622e696f2f696d616765732f6d76702d6170702d706963732f6d76702d70726f6a6563742d7374727563747572652d6469616772616d2e706e67)
## Architecture Blueprint

**Model–view–presenter (MVP) is a derivation of the model–view–controller (MVC) architectural pattern, and is used mostly for building user interfaces.**

![](https://camo.githubusercontent.com/b6d28b8dca9127b5cf6cc5ebba7f0099c53946ab/68747470733a2f2f6a616e69736861722e6769746875622e696f2f696d616765732f6d76702d6170702d706963732f6d76702d617263682e706e67)
Model-View-Presenter Blueprint

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/dc/Model_View_Presenter_GUI_Design_Pattern.png/220px-Model_View_Presenter_GUI_Design_Pattern.png)

Model-View-Controller Blueprint

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/200px-MVC-Process.svg.png)

1. **Model: It is responsible for handling the data part of the application.**
1. **View: It is responsible for laying out the views with specific data on the screen.**
1. **Presenter: It is a bridge that connects a Model and a View. It also acts as an instructor for the View.**

## MVP implementation variations:

1. Passive View: The View is as dumb as possible and contains almost zero logic. The Presenter is a middleman that talks to the View and the Model. The View and Model are completely shielded from one another. The Model may raise events, but the Presenter subscribes to them for updating the View. In Passive View there is no direct data binding, instead, the View exposes setter properties which the Presenter uses to set the data. All state is managed in the Presenter and not the View.

     * Pro: maximum testability surface; clean separation of the View and Model
     * Con: more work (for example all the setter properties) as you are doing all the data binding yourself.

1. Supervising Controller: The Presenter handles user gestures. The View binds to the Model directly through data binding. In this case, it's the Presenter's job to pass off the Model to the View so that it can bind to it. The Presenter will also contain logic for gestures like pressing a button, navigation, etc.

     * Pro: by leveraging data binding the amount of code is reduced.
     * Con: there's less testable surface (because of data binding), and there's less encapsulation in the View since it talks directly to the Model.



#
_[Full MVP description](https://blog.mindorks.com/essential-guide-for-designing-your-android-app-architecture-mvp-part-1-74efaf1cda40#.lkml1yggq)_

_[Problems that may appear](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ee658108(v=pandp.10))_