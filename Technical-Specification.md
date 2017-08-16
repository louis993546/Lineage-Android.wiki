## Structure of the system
(Insert flow chart sketch)

## Structure of the app
(Insert flow chart sketch)
Basically it is just standard MVC:
Model: 1 place that holds all data retrieval, storage, caching, etc
View: Most of them should be just xml + a small amount of Java/Kotlin code
Controller: All the activities + fragments + adapters + etc

## Development Environment
- Android Studio 3.0
- Kotlin + Java
- GitHub
- (Check out Travis CI)
- (Check out GitLocalize)

## UX design
- Material Design
- (Insert sketches here)

## Third-party SDKs and Libraries
- Google Drive (where videos will be stored)
- Retrofit
- Android Support Libraries
    - Design
    - AppCompat
    - Testing
    - RecyclerView
    - etc
- Fabric (in a private fork of this repository)
    - Events
    - Crashlytics

## App specific requirement
- Andorid 4.0.3 (API 15) or higher
    - Try not to raise this minimal API unless it is really necessary
- Test and run on low spec devices