```mermaid
classDiagram
    %% UI Layer - Mobile App Screens
    class LoginScreen {
        <<UI>>
        +render() void
        +handleLogin() void
        +validateCredentials() boolean
        +showLoadingState() void
    }
    
    class HomeScreen {
        <<UI>>
        +render() void
        +displayWelcomeMessage() void
        +showQuickActions() void
        +navigateToChat() void
    }
    
    class AppointmentListScreen {
        <<UI>>
        +render() void
        +renderList() void
        +onAppointmentClick() void
        +refreshList() void
        +showEmptyState() void
    }
    
    class AppointmentDetailScreen {
        <<UI>>
        +render() void
        +renderDetails() void
        +onBookAppointment() void
        +showConfirmation() void
        +editAppointment() void
    }
    
    class LLMChatbotScreen {
        <<UI>>
        +render() void
        +sendInput(input: String) void
        +displayResponse(response: String) void
        +collectAppointmentData() AppointmentData
        +showTypingIndicator() void
        +handleVoiceInput() void
    }
    
    class NotificationBanner {
        <<UI>>
        +show(message: String) void
        +dismiss() void
        +setType(type: NotificationType) void
        +animate() void
    }
    
    class SettingsScreen {
        <<UI>>
        +render() void
        +toggleAutoAdvance() void
        +manageNotifications() void
        +updateProfile() void
    }

    %% Mobile App Navigation & Controller
    class Navigator {
        <<Service>>
        +navigateTo(screen: String) void
        +goBack() void
        +getCurrentScreen() String
        +resetToHome() void
        +handleDeepLink(url: String) void
    }
    
    class AppController {
        <<Service>>
        -navigator: Navigator
        -userRepository: UserRepository
        -appointmentRepository: AppointmentRepository
        +startApp() void
        +handleError(error: Error) void
        +authenticateUser() boolean
        +initializeApp() void
    }

    %% Mobile-specific Services
    class ChatService {
        <<Service>>
        -apiClient: APIClient
        +sendMessage(message: String) ChatResponse
        +processUserInput(input: String) AppointmentData
        +handleVoiceInput(audio: AudioData) String
        +getChatHistory() List~ChatMessage~
    }
    
    class NativeCalendarService {
        <<Service>>
        +syncWithNativeCalendar(appointment: Appointment) boolean
        +createCalendarEvent(appointment: Appointment) void
        +updateCalendarEvent(appointment: Appointment) void
        +deleteCalendarEvent(appointmentId: String) void
        +requestCalendarPermission() boolean
    }
    
    class NativeContactService {
        <<Service>>
        +accessAddressBook() List~Contact~
        +findContactByName(name: String) Contact
        +requestContactPermission() boolean
        +searchContacts(query: String) List~Contact~
    }
    
    class PushNotificationService {
        <<Service>>
        +scheduleReminder(appointment: Appointment) void
        +sendLocalNotification(message: String) void
        +cancelReminder(appointmentId: String) void
        +requestNotificationPermission() boolean
        +handleNotificationTap(notification: Notification) void
    }
    
    class MessagingService {
        <<Service>>
        -contactService: NativeContactService
        +sendWhatsAppMessage(contact: Contact, message: String) void
        +sendSMSMessage(contact: Contact, message: String) void
        +generateAppointmentMessage(appointment: Appointment) String
    }

    %% Client-side Data Layer
    class UserRepository {
        <<Repository>>
        -localDB: LocalDB
        -apiClient: APIClient
        +getUser() User
        +saveUser(user: User) void
        +updateUserPreferences(preferences: UserPreferences) void
        +syncUserData() void
    }
    
    class AppointmentRepository {
        <<Repository>>
        -localDB: LocalDB
        -apiClient: APIClient
        +getAppointments() List~Appointment~
        +saveAppointment(appointment: Appointment) void
        +updateAppointment(appointment: Appointment) void
        +deleteAppointment(id: String) void
        +syncAppointments() void
        +getAppointmentById(id: String) Appointment
    }
    
    class ChatRepository {
        <<Repository>>
        -localDB: LocalDB
        +saveChatMessage(message: ChatMessage) void
        +getChatHistory() List~ChatMessage~
        +clearChatHistory() void
    }

    %% API Client for Backend Communication
    class APIClient {
        <<Service>>
        +makeAPICall(endpoint: String, data: Object) Response
        +authenticateWithBackend() AuthToken
        +sendAppointmentRequest(data: AppointmentData) AppointmentResponse
        +getChatResponse(message: String) ChatResponse
        +checkServerStatus() boolean
        +handleOfflineMode() void
    }

    %% Local Storage
    class LocalDB {
        <<Database>>
        +query(sql: String) Result
        +insert(table: String, data: Object) void
        +update(table: String, data: Object) void
        +delete(table: String, id: String) void
        +createTable(schema: String) void
    }

    %% Mobile App Models
    class User {
        <<Model>>
        +id: String
        +email: String
        +name: String
        +preferences: UserPreferences
        +authToken: String
        +isLoggedIn: boolean
    }
    
    class Appointment {
        <<Model>>
        +id: String
        +title: String
        +description: String
        +dateTime: DateTime
        +location: String
        +status: AppointmentStatus
        +participants: List~String~
        +isLocal: boolean
        +isSynced: boolean
    }
    
    class Contact {
        <<Model>>
        +name: String
        +phoneNumber: String
        +email: String
        +whatsappAvailable: boolean
        +isNativeContact: boolean
    }
    
    class ChatMessage {
        <<Model>>
        +id: String
        +message: String
        +isFromUser: boolean
        +timestamp: DateTime
        +appointmentData: AppointmentData
    }
    
    class AppointmentData {
        <<Model>>
        +businessName: String
        +phoneNumber: String
        +preferredDateTime: DateTime
        +alternativeTimes: List~DateTime~
        +participants: List~String~
        +specialRequests: String
        +autoAdvance: boolean
    }

    %% UI to Navigation Relationships (1:1)
    LoginScreen "1" --> "1" Navigator : uses
    HomeScreen "1" --> "1" Navigator : uses
    AppointmentListScreen "1" --> "1" Navigator : uses
    AppointmentDetailScreen "1" --> "1" Navigator : uses
    LLMChatbotScreen "1" --> "1" Navigator : uses
    SettingsScreen "1" --> "1" Navigator : uses
    
    %% UI to Services
    AppointmentListScreen "1" --> "1" AppointmentRepository : displays
    AppointmentDetailScreen "1" --> "1" AppointmentRepository : manages
    LLMChatbotScreen "1" --> "1" ChatService : communicates
    LLMChatbotScreen "1" --> "1" ChatRepository : stores
    NotificationBanner "1" --> "1" PushNotificationService : displays
    
    %% App Controller Relationships (1:1)
    AppController "1" --> "1" Navigator : controls
    AppController "1" --> "1" UserRepository : manages
    AppController "1" --> "1" AppointmentRepository : manages
    AppController "1" --> "1" PushNotificationService : schedules
    
    %% Service Dependencies
    ChatService "1" --> "1" APIClient : communicates
    NativeCalendarService "1" --> "1" AppointmentRepository : syncs
    MessagingService "1" --> "1" NativeContactService : accesses
    MessagingService "0..1" --> "0..*" AppointmentRepository : notifies
    
    %% Repository to Storage (1:1)
    UserRepository "1" --> "1" LocalDB : persists
    UserRepository "1" --> "1" APIClient : syncs
    AppointmentRepository "1" --> "1" LocalDB : persists
    AppointmentRepository "1" --> "1" APIClient : syncs
    ChatRepository "1" --> "1" LocalDB : persists
    
    %% Repository to Model Relationships (1:many)
    UserRepository "1" --> "1" User : manages
    AppointmentRepository "1" --> "0..*" Appointment : manages
    ChatRepository "1" --> "0..*" ChatMessage : stores
    NativeContactService "1" --> "0..*" Contact : accesses
    ChatService "1" --> "0..*" AppointmentData : processes
    
    %% Domain Model Relationships
    User "1" --> "0..*" Appointment : creates
    Appointment "1" --> "0..*" Contact : involves
    ChatMessage "0..1" --> "0..1" AppointmentData : contains
    PushNotificationService "1" --> "0..*" Appointment : reminds
    NativeCalendarService "1" --> "0..*" Appointment : syncs
    ```