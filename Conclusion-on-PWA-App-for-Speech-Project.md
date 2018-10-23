# Conclusion/Suggestions

As per the spike I did to understand more about PWA and different features of it I would suggest that it is a high risk to have only PWA app as a primary solution for Speech due to:
* Maintaining Code and Testing across all devices as many features are not supported in iOS such as background sync, push notifications
For detailed article [Check Here](https://medium.com/@firt/progressive-web-apps-on-ios-are-here-d00430dee3a7)

Due to limited feature, there is a high risk of
* Data loss in case the data is not being uploaded to the server properly 
* User Experience on Mobile devices 
* Limitation on data size we can store offline 


I would suggest having a native Android/iOS app as the primary solution for the Speech project and building a website with PWA features which will improve the user experience of the website on browsers and Mobile devices. It will also help us in analyzing the different challenges/advantages of PWA when used in the production environment.

I also discussed the Speech project requirements with community developers friends who have been working with PWA and they suggested the same to not rely only on PWA and build native apps as well.

## Additional resources:
* [ Best Practices for Using IndexedDB](https://developers.google.com/web/fundamentals/instant-and-offline/web-storage/indexeddb-best-practices)