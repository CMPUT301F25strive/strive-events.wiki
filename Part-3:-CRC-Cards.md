# Core Entities
### Event
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Event** | - Hold event info: id, title, organizer name, description, venue, schedule, capacity, spots remaining, status, registration window<br>- Expose computed status (`REG_OPEN`, `REG_CLOSED`, `DRAWN`, `FINALIZED`)<br>- Stores waiting list & attendees list | - RegistrationWindow<br>- FirebaseEventRepository<br>- ImageAsset |

### RegistrationWindow
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **RegistrationWindow** | - Store `openAt`, `closeAt`<br>- Validate if current date is within window | - Event |

### Profile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Profile** | - Store user info (name, email, phone, deviceId, preferences, history, role)<br>- Manages the updating of the users information  | - FirebaseProfileRepository |

### LotterySystem
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **LotterySystem** | - Randomly draw N entrants from winning selection<br>- Redraw replacements |  |

### InvitationService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **InvitationService** | - Manage acceptance/decline<br>- Sends out notifications to the winning candidates | - PushNotificationService<br>- FirebaseEventRepository<br>- FirebaseProfileRepository |

### PushNotificationService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **PushNotificationService** | - Send win/lose notifications<br>- Send messages to entrants<br>- Respect opt-outs | - InvitationService |

### ImageAsset
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageAsset** | - Store uploaded poster metadata (id, mimeType, storagePath)<br>- Retrieve or delete poster | - ImageStorage |

---

# Controllers & Services

### WaitingListController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingListController** | - Join/leave waiting list<br>- Enforce entrant limits<br>- Count entrants and show map view<br>- Checks if users are in the waiting list | - Event<br>- GeoService<br>- FirebaseEventRepository<br>- FirebaseProfileRepository |

### QRCodeService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **QRCodeService** | - Generate/parse QR codes for events<br>- Handle scanned links | - EventController<br>- ImageStorage |

### GeoService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **GeoService** | - Retrieve and verify entrant location<br>- Enforce geolocation requirements | - WaitingListController |

### DeviceIdentityService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **DeviceIdentityService** | - Generate unique device identity<br>- Provide token for login-free sessions | - Profile<br>- FirebaseProfileRepository |

---

# Persistence

### FirebaseEventRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FirebaseEventRepository** | - CRUD for events, waiting lists, invitations<br>- Query and export data (CSV) | - Event |

### FirebaseProfileRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FirebaseProfileRepository** | - CRUD for entrant and organizer profiles<br>- Search/browse for admin | - Profile |

### ImageStorage
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageStorage** | - Upload, retrieve, and delete event posters<br>- List and filter images for admin | - ImageAsset<br>- Event |

### RepositoryProvider
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **RepositoryProvider** | - Enables swapping of both repositories | - FirebaseEventRepository<br>- FirebaseProfileRepository |

---

# Entrant Fragments & States

### EntrantEventListFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EntrantEventListFragment** | - Displays home feed that shows all the joinable events | - Event<br>- EventListAdapter |

### EventDetailFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventDetailFragment** | - Displays the details for the specific event clicked | - Event |

### EventListAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventListAdapter** | - Recycler adapter for the display of all the events list | - Event<br>- EntrantEventListFragment |

### EventListUiState
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventListUiState** | - Value object backing the entrant event feed and the states of ui for the list of events | - Event |

### ProfileEditFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileEditFragment** | - Displays the fragment that allows users to edit their personal information | - Profile<br>- FirebaseProfileRepository<br>- RepositoryProvider |

### ProfileFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileFragment** | - Displays the fragment of the profile home page | - Profile<br>- FirebaseProfileRepository<br>- RepositoryProvider|

### ProfileUiState
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileUiState** | - Value object backing the profile feed and the states of ui for the profile | - Profile |

# Admin Fragments & States

### AdminEditProfileFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEditProfileFragment** | - Allows administrators to edit another entrant's profile information<br>- Handles save/deletion of update on profile or deletion respectively | - Profile<br>- FirebaseProfileRepository<br>- FirebaseEventRepository |

### AdminEntrantAdapter
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEntrantAdapter** | - RecyclerView adapter that lists of all entrants for admin moderation | - Profile |

### AdminEntrantsFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminEntrantsFragment** | - Displays admin-only screen<br>- Lists all entrants profiles for moderation | - Profile<br>- FirebaseProfileRepository<br>- FirebaseEventRepository|

### AdminGate
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminGate** | - Utility to determine if the current device belongs to an admin | - Profile<br>- FirebaseProfileRepository<br>- RepositoryProvider|
