# Project Folder & File Structures

## Android Frontend — `whatsapp-bulk-android`

whatsapp-bulk-android/
├── README.md
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/yourorg/whatsapp/
│       │   │   ├── App.kt
│       │   │   ├── di/
│       │   │   │   └── AppModule.kt             # Koin modules
│       │   │   ├── ui/
│       │   │   │   ├── theme/
│       │   │   │   ├── nav/
│       │   │   │   └── screens/
│       │   │   │       ├── AuthScreen.kt
│       │   │   │       ├── ContactsScreen.kt
│       │   │   │       ├── ImportPreviewScreen.kt
│       │   │   │       ├── JobCreateScreen.kt
│       │   │   │       ├── JobMonitorScreen.kt
│       │   │   │       └── DeviceStatusScreen.kt
│       │   │   ├── vm/
│       │   │   │   ├── AuthViewModel.kt
│       │   │   │   ├── ContactsViewModel.kt
│       │   │   │   └── JobViewModel.kt
│       │   │   ├── data/
│       │   │   │   ├── repository/
│       │   │   │   │   ├── ContactsRepositoryImpl.kt
│       │   │   │   │   └── JobRepositoryImpl.kt
│       │   │   │   ├── local/
│       │   │   │   │   ├── db/
│       │   │   │   │   │   ├── AppDatabase.kt
│       │   │   │   │   │   ├── ContactEntity.kt
│       │   │   │   │   │   └── JobItemEntity.kt
│       │   │   │   │   └── dao/
│       │   │   │   │       ├── ContactDao.kt
│       │   │   │   │       └── JobItemDao.kt
│       │   │   │   └── remote/
│       │   │   │       ├── ApiClient.kt            # Ktor client config
│       │   │   │       └── ApiService.kt           # typed endpoints
│       │   │   ├── domain/
│       │   │   │   ├── usecase/
│       │   │   │   │   ├── ImportContactsUseCase.kt
│       │   │   │   │   └── CreateJobUseCase.kt
│       │   │   │   └── model/
│       │   │   │       ├── Contact.kt
│       │   │   │       └── Job.kt
│       │   │   ├── service/
│       │   │   │   ├── AccessibilitySendController.kt
│       │   │   │   ├── SendForegroundService.kt
│       │   │   │   └── GroupScraperService.kt
│       │   │   └── util/
│       │   │       ├── CsvParser.kt
│       │   │       └── PhoneUtils.kt
│       │   └── res/
│       │       ├── values/
│       │       └── drawable/
│       └── androidTest/
└── docs/
└── android-architecture.md
