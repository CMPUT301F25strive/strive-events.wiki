### Core Entities
### Event
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Event** | - Hold event info: id, title, organizer id and name, description, venue, schedule, capacity, spots remaining, status, registration window<br>- Expose computed status (`REG_OPEN`, `REG_CLOSED`, `DRAWN`, `FINALIZED`)<br>- Stores waiting list & attendees list<br>- Expose computed tag(`ART`, `MUSIC`, `EDUCATION`, `SPORTS`, `PARTY`) | - EventRepository<br>- WaitingListController |

### Profile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Profile** | - Store user info (name, email, phone, deviceId, preferences, history, role)<br>- Manages the updating of the users information  | - ProfileRepository |

### LotterySystem
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **LotterySystem** | - Randomly draw N entrants from winning selection<br>- Redraw replacements | -EventRepository<br>- InvitationService |


---

# Controllers & Services
### MainActivity
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **MainActivity** | - Populates the event and profile repositories<br>- Initializes and sets up project | - WelcomeFragment<br>- ProfileFragment<br>- EntrantEventListFragment<br>- FProfileRepository<br>- PushNotificationService |

### WaitingListController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingListController** | - Join/leave waiting list<br>- Enforce entrant limits<br>- Count entrants and show map view<br>- Checks if users are in the waiting list | - Event<br>- EventRepository<br>- ProfileRepository |

### EventFilter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventFilter** | - Return if events match the applied filter | - Event<br>- EventFilterFragment|

### EventTimeValidator
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventTimeValidator** | - Checks if event's registarion period is valid | - Event<br>- CreateEventFragment|

### InvitationService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **InvitationService** | - Manage acceptance/decline<br>- Sends out notifications to the winning candidates | - PushNotificationService<br>- EventRepository<br>- ProfileRepository |

### PushNotificationService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **PushNotificationService** | - Send win/lose notifications<br>- Send messages to entrants<br>- Respect opt-outs | - InvitationService<br>- NotificationData |

### QRScanner
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **QRScanner** | - Scan QR codes and redirect to event | - EventRepository<br>- EntrantEventListFragment<br>- MyEventsFragment<br>- ProfileFragment |

---

# Persistence

### EventRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventRepository** | - CRUD for events<br>- Query and export data (CSV) | - Event |

### ProfileRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileRepository** | - CRUD for all profiles<br>- Handles login and role hierarchy separation | - Profile |

### FirebaseEventRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FirebaseEventRepository** | - CRUD for events in Firebase<br>- Query and export data (CSV) | - Event<br>- EventRepository |

### FirebaseProfileRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FirebaseProfileRepository** | - CRUD for all profiles in Firebase<br>- Handles login and role hierarchy separation | - Profile<br>- ProfileRepository |

### RepositoryProvider
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **RepositoryProvider** | - Enables swapping of both repositories for convenience | - FirebaseEventRepository<br>- FirebaseProfileRepository |

### NotificationData
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationData** | - Store notification data | - PushNotificationService|

### NotificationRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationRepository** | - Store notifications | - NotificationLogEntry |

### NotificationLogEntry
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationLogEntry** | - Store notification data | - NotificationRepository|

---

# Entrant Fragments & States

### CreateEventFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **CreateEventFragment** | - Creates new events | - Event<br>- FirebaseEventRepository<br>- EventTimeValidator |

### EntrantAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EntrantAdapter** | - RecyclerView adapter for entrant profiles | - Profile |

### EntrantEventListFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EntrantEventListFragment** | - Displays home feed that shows all the joinable events | - Event<br>- EventListAdapter<br>- MainActivity<br>- ProfileFragment<br>- EventDetailFragment<br>- QRScanner|

### EventDetailFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventDetailFragment** | - Displays the details for the specific event clicked<br>- Deletion of event and join/leave event | - Event<br>- EntrantEventListFragment<br>- FirebaseEventRepository<br>- FirebaseProfileRepository<br>- WaitingListController |

### EventFilterFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventFilterFragment** | - Filter events based on user specifications | - Event<br>- EntrantEventListFragment<br>- EventFilter |

### EventListAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventListAdapter** | - Recycler adapter for the display of all the events list | - Event<br>- EntrantEventListFragment<br>- ProfileRepository|

### EventListUiState
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventListUiState** | - Value object backing the entrant event feed and the states of ui for the list of events | - Event<br>- EntrantEventListFragment |

### MyEventsFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **MyEventsFragment** | - Displays the fragment that shows the events that the user has joined | - Event<br>- EventListAdapter<br>- EntrantEventListFragment<br>- EventDetailFragment<br>- QRScanner |

### ProfileEditFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileEditFragment** | - Displays the fragment that allows users to edit their personal information | - Profile<br>- FirebaseProfileRepository<br>- RepositoryProvider<br>- ProfileFragment |

### ProfileFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileFragment** | - Displays the fragment of the profile home page | - Profile<br>- FirebaseProfileRepository<br>- RepositoryProvider<br>- MainActivity<br>- QRScanner|

### ProfileGuidelinesFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileGuidelinesFragment** | - Displays the fragment of the guidelines and rules to the lottery events app| - ProfileFragment |

### ProfileUiState
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileUiState** | - Value object backing the profile feed and the states of ui for the profile | - Profile<br>- ProfileFragment |

### SendNotificationFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **SendNotificationFragment** | - Handles the sending of notifications | - Profile<br>- FirebaseProfileRepository<br>- EntrantAdapter<br>- Event |

### WaitingListAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingListAdapter** | - Recycler adapter for the display of users in a waiting list | - Profile<br>- WaitingListFragment|

### WaitingListFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingListFragment** | - Displays the fragment of the waiting list | - Profile<br>- ProfileRepository<br>- WaitingListAdapter<br>- Event<br>- EventRepository|

### WelcomeFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WelcomeFragment** | - Displays the fragment of the welcome page<br>- Handles auto login if user already register<br>- Registers new users | - ProfileRepository<br>- MainActivity<br>- EntrantEventListFragment<br>- ProfileFragment<br>- AdminEntrantFragment |

# Organizer 

### ChosenEntrantAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ChosenEntrantAdapter** | - Adapter that lists of all the chosen entrants | - ChosenEntrantsFragment<br>- FinalListFragment<br>- ProfileRepository |

### ChosenEntrantsFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ChosenEntrantsFragment** | - Fragment for all of the chosen entrants | - ChosenEntrantAdapter<br>- EventRepository<br>- ProfileRepository|

### FinalListFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FinalListFragment** | - Fragment for all of the finalist entrants | - ChosenEntrantAdapter<br>- EventRepository<br>- ProfileRepository|

### OrganizerAccessCache
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **OrganizerAccessCache** | - Utility to set organizer permissions| - Profile<br>- OrganizerGate<br>- EventDetailFragment |

### OrganizerGate
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **OrganizerGate** | - Utility to determine if the current device belongs to an organizer| - Profile<br>- ProfileRepository<br>- RepositoryProvider<br>- EventDetailFragment |

### OrganizerWaitingListFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **OrganizerWaitingListFragment** | - Fragment for organizers to view different waiting lists | - EventRepository<br>- ProfileRepository<br>- WaitingListAdapter |

# Admin Fragments & States

### AdminAllEventsFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminAllEventsFragment** | - Allows administrators to view all events | - EventListAdapter<br>- EventRepository<br>- AdminEntrantFragment |

### AdminEditProfileFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEditProfileFragment** | - Allows administrators to edit another entrant's profile information and role<br>- Handles save/deletion of update on profile or deletion respectively | - Profile<br>- ProfileRepository<br>- AdminEntrantFragment <br>- FragmentEditProfileFragment |

### AdminEntrantAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEntrantAdapter** | - RecyclerView adapter that lists of all entrants for admin moderation | - Profile<br>- AdminEntrantFragment |

### AdminEntrantsFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEntrantsFragment** | - Displays admin-only screen<br>- Lists all entrants profiles for moderation | - Profile<br>- ProfileRepository<br>- AdminEditProfileFragment<br>- ProfileFragment<br>- AdminEntrantAdapter<br>- AdminGate |

### AdminEventImagesAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEventImagesAdapter** | - Adapter for images | - AdminEventImagesFragment |

### AdminEventImagesFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEventImagesFragment** | - Fragment for admin to view all images | - AdminEventImagesAdapter<br>- EventRepository|

### AdminGate
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminGate** | - Utility to determine if the current device belongs to an admin | - Profile<br>- ProfileRepository<br>- RepositoryProvider<br>- AdminEntrantFragment<br>- EventDetailFragment |

### AdminNotificationAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminNotificationAdapter** | - Adapter for notifications for admin | - AdminNotificationsFragment |

### AdminNotificationsFragment 
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminNotificationsFragment** | - Fragment for admins to view all notifications | - AdminNotificationAdapter<br>- NotificationRepository |
