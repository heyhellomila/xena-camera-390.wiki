# Architecture overview
This page depicts the architecture recovered from the SimpleCamera application. 


At the core of the application, the architecture is based upon the simple principle of separation of concerns. It separates the functionality into specific components, where each component is responsible for a task. Inevitably though, the components must interact with each other to function, which leads to dependencies between them. At the basis, the architecture is comprised of activities, interfaces, models, helpers, implementations, receivers, dialogs, extensions and views. However, the main functionality lies within the interactions between activities and views. Through the use of interfaces, the views component is able to display and respond to events created by the activities component. The other components are either used for configuration, user interface design or to drive the information from the activities component to the views component.  See the figures below for the architecture of the application and the corresponding packages.

To view the most updated architecture with added features, refer to this
[Lucidchart link](https://www.lucidchart.com/documents/edit/5caccc03-78ee-4a17-965b-22ee2b7a910b?shared=true&).


## Initial Architecture Recovery
![class diagram](https://user-images.githubusercontent.com/35748873/52868259-ccfed000-3110-11e9-8c15-bbccad143ac3.png)

***

## Architecture at the end of Sprint 2

The main changes include the addition of FilterActivity in the Activity package, and the addition of the Utils, Filter and Adapter packages.
![Filter Activity](https://i.gyazo.com/99387ce74c940d1c46c89da6645cbb5a.png)
![Filter Package](https://i.gyazo.com/fe67c4bfdde01e94542175b93abce47b.png)
![Adapter Package](https://i.gyazo.com/b9be3d9f8dd85d6d736c7eabeea0364d.png)
![Utils Package](https://i.gyazo.com/0859a46babe2f1bd1bb9cdf9a86384e2.png)

***

## Architecture at the end of Sprint 3

The entirety of the changes are contained within MainActivity. The changes are highlighted below in red.
![MainActivity-VoiceActivationUpdates](https://user-images.githubusercontent.com/14866536/54163829-af333b00-4430-11e9-9999-268a029b75f4.jpeg)

***

## Architecture at the end of Sprint 4

Following major refactoring for filters, the entire previously built architecture was deleted. The new architecture includes the following three classes.

![activities/EffectsFilterActivity](https://user-images.githubusercontent.com/14866536/54622790-97ffd900-4a40-11e9-861d-5faa635f0724.jpeg)

![Helpers/GLToolbox](https://i.gyazo.com/b136b623ce90fcd03e4d4a1298d0f102.png)

![Helpers/TextureRenderer](https://i.gyazo.com/17791505125144a2282a23e324058428.png)
