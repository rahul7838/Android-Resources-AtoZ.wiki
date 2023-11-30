* https://github.com/MindorksOpenSource/android-interview-questions
* https://github.com/derekargueta/Android-Interview-Questions
* https://android.jlelse.eu/android-interview-questions-cheat-sheet-96ea01c88def


* when activity onstart method is called
* data class Employee(name: String, id: Int)

u have function fun(employee: Employee, list: List<Employee>): Boolean {}
 how this function will find the given employee is therein given list of employee

* me 100 mb ki file thread se kyo download nai kar sakta
 why i need long running component like service for that
or any other component like work manager etc etc

* Service run on mainthread ...why can not we start context.StartAlertDialog on the main thread.

* [Android App Release Checklist For The Production Launch](https://medium.com/mindorks/android-app-release-checklist-for-the-production-launch-4095f46d04fa)

### Scenarios

* [How will you implement search fetching data from network](https://blog.mindorks.com/instant-search-using-kotlin-flow-operators)
* [chaining api call. Api1->api2 -> api&api2](https://enginebai.com/2018/12/30/rxjava-api-zip/)
* [If you have mutiple subscribeOn which one will take precedence](https://proandroiddev.com/understanding-rxjava-subscribeon-and-observeon-744b0c6a41ea)
* [RxJava VS. Coroutines](https://medium.com/swlh/rxjava-vs-coroutines-in-two-use-cases-71925479cb85)
* [How coroutine work internally...does it used java thread or anything else]
* [Volley vs Retofit]
* UI rendering performance check
* Glide vs picasso. How Glide works internally
* How recyclerview works internally
* How to reduce apk size
* Are you aware of strict mode in debugging
* How in app, app update works.
* [Things to check before releasing your code](https://medium.com/mindorks/android-app-release-checklist-for-the-production-launch-4095f46d04fa)


### myBillbook

* [Glide is used for image chaching ...how we can create our own caching system. FOr each url Glide make api call and cache it how we can do that]
* [Debounce. Implementing search functionality]
* [Why navigation component is used instead of traditional navigation]
* [Sending some data back from fragment B to fragment A using navigation fragment]
* [what is patch, get, put, post]
* [Retrofit give 2 callback on api call success or failure how it decide]
* [In which format you will upload the file? Due to internet switched of file upload is not completed how will will u resume from the same place.]
* 400 series and 500 series error code
* How will you make your app work offline

### Gojek

* UI rendering performance test
* Memory and CPU profiling
* what will check in your code before release
* Chaining API call in rxjava and merge 1st response and 2nd response


### Zee5

* Strict mode
* Noinline, crossinline, inline
* How will you render very high-resolution image
* what is CoroutineScope, write how will you emit and collect data using flow
* You have list of songs select random songs from that without repeating, using single variable.
* internal access specifier
* what is Decor view

### CondeNast
project assignment - LatestNews- show list of news from newsapi.org
* Service Locator vs Dependency injection
* Koin VS Dagger 2
* How flow can eliminate Custom class like SingleLiveEvent
* what if we can use the same instance of okhttp with multiple retrofit instance
* Is single of koin is implemented using Singleton pattern 

### Notes feom the talk app debudding 
[https://www.youtube.com/watch?v=qXVxuLvzKek](https://www.youtube.com/watch?v=qXVxuLvzKek)
* Cold app start in android application
* Systrace
* a/b testing

### Twin Health (Manager Round)
* How is your day look like?
* Tell me about a challenging project you worked on.
* Tell me the concept of fragment. Use cases of fragment. Tell me use case when u have to activity and not fragment.
* What are things you look after pushing the feature in production. To improve your app/feature further?
* What you look into when you review the PR?
* How would you keep security of your Android app?
* How would improve performance of your Android app?
* What are the measures you will take to improve battery consumption 
* How would you improve collaboration in the team?
* What is your flutter experience?

### TWin Health Round 2
* What is ANR, How to detect ANR happened.
* After knowing ANR happended how would you find the part of code using caused ANR. How would you fix ANR.
* Dagger VS Koin? which is more performant and why?
* Kotlin vs Java
* MVVM vs MVVM with clean Architecture
* How would you sync data?
* How would you trigger time critical notification?
* Have u used Jetpack compose?
* RxJava vs Coroutine? Is it comparable ?
* Which debugger who have used. 
* RxJava Observable counter part in coroutine?
* What is StateFlow?
* Have you used Crashlytics?
* In What scenario we can not use emulator. Like sensor?
*  what information Google play give from developer point of view?

### Twin Health (System design round)
* Design an health app
* Authentication using JWT token. Session token and refresh token (Authentication)
* How to determine push notification is sent to correct device.(Push Notification)
* Design API for the given scenario (Api design)
* How will you encrypt the data (security)
* Database design and database query (optimising monolithic database) database having 120 columns.

### Walmart Round 1 Data structure 
* Given an array nums and target. Find the subarray with min length whose sum is equal to or greater then target. If no such array is found return 0.

### Walmart Round 2
* What is difference between Coroutine and Thread. When should we use coroutine and when Thread
* View Lifecycle
* Elvis operator, optimise apk size, apk compilation process, fragment lifecycle, SOLID, design pattern, MVVM, data type nullable and non nullable.
* what is structure concurrency. And how can we achieve it using Thread.
