# Core Entities
### Event
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Event** | - Hold event info: id, name, desc, venue, schedule, capacity, price, registration window, organizerId, posterId, geoRequired<br>- Expose computed status (`REG_OPEN`, `REG_CLOSED`, `DRAWN`, `FINALIZED`) | - RegistrationWindow<br>- WaitingList<br>- OrganizerProfile<br>- ImageAsset |

### RegistrationWindow
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **RegistrationWindow** | - Store `openAt`, `closeAt`<br>- Validate if current date is within window | - Event |

### WaitingList
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingList** | - Join/leave entrants for one event<br>- Track all, selected, and cancelled entrants<br>- Provide entrant count for event | - EntrantProfile<br>- Event |

### Profile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Profile** | - Store user info (name, email, phone, deviceId, preferences, history, role)<br>- Update personal information or delete profile | - FirebaseProfileRepository<br>-  WaitingListController |

### Invitation
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Invitation** | - Represent entrant’s invitation to event (`PENDING`, `ACCEPTED`, `DECLINED`, etc.)<br> - Record timestamps and reasons | - EntrantProfile<br>- Event<br>- NotificationService |

### NotificationLog
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationLog** | - Store notifications sent (who, what, when, channel)<br>- Allow admin review | - NotificationService<br>- AdminController |

### ImageAsset
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageAsset** | - Store uploaded poster metadata (id, mimeType, storagePath)<br>- Retrieve or delete poster | - ImageStorage |

---

# Controllers & Services

### WaitingListController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingListController** | - Join/leave waiting list<br>- Enforce entrant limits<br>- Count entrants and show map view<br>- Handle geo restrictions | - Event<br>- GeoService<br>- EventRepository<br>- ProfileRepository |

### LotteryController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **LotteryController** | - Randomly draw N entrants<br>Create Invitations<br>- Redraw replacements<br>- Finalize and export results | - Event<br> -WaitingList<br> - Invitation<br>- EventRepository<br>- NotificationService |

### InvitationController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **InvitationController** | - Manage acceptance/decline<br>- Trigger replacement draws<br>Enforce deadlines | - LotteryController<br>- EventRepository<br>- NotificationService |

### NotificationService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationService** | - Send win/lose notifications<br>- Send messages to entrants<br>- Respect opt-outs<br>- Log notifications | - ProfileRepository<br>- NotificationLog<br>- OrganizerProfile<br>- AdminController |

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
| **DeviceIdentityService** | - Generate unique device identity<br>- Provide token for login-free sessions | - EntrantProfile<br>- ProfileRepository |

### AdminController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminController** | - Remove events/profiles/images<br>- Review logs and data<br>- Moderate violations | - EventRepository<br>- ProfileRepository<br>- ImageStorage<br>- NotificationLog |

---

# Persistence

### FirebaseEventRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FirebaseEventRepository** | - CRUD for events, waiting lists, invitations<br>- Query and export data (CSV) | - Event<br>- WaitingList<br>- Invitation |

### FirebaseProfileRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **FirebaseProfileRepository** | - CRUD for entrant and organizer profiles<br>- Search/browse for admin | - EntrantProfile<br>- OrganizerProfile |

### ImageStorage
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageStorage** | - Upload, retrieve, and delete event posters<br>- List and filter images for admin | - ImageAsset<br>- EventController<br>- AdminController |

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
| **ProfileEditFragment** | - Displays the fragment that allows users to edit their personal information | - Profile<br>- ProfileRepository<br>- RepositoryProvider |

### ProfileFragment
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileFragment** | - Displays the fragment of the profile home page | - Profile<br>- ProfileRepository<br>- RepositoryProvider|

### ProfileUiState
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileUiState** | - Value object backing the profile feed and the states of ui for the profile | - Profile |
