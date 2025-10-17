# Core Entities
### Event
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Event** | Hold event info: id, name, desc, venue, schedule, capacity, price, registration window, organizerId, posterId, geoRequired<br>Expose computed status (`REG_OPEN`, `REG_CLOSED`, `DRAWN`, `FINALIZED`) | RegistrationWindow, WaitingList, OrganizerProfile, ImageAsset |

### RegistrationWindow
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **RegistrationWindow** | Store `openAt`, `closeAt`<br>Validate if current date is within window | Event |

### WaitingList
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingList** | Join/leave entrants for one event<br>Track all, selected, and cancelled entrants<br>Provide entrant count for event | EntrantProfile, Event |

### EntrantProfile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EntrantProfile** | Store entrant info (name, email, phone, deviceId, preferences, history)<br>Update or delete profile | DeviceIdentityService, ProfileRepository |

### OrganizerProfile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **OrganizerProfile** | Store organizer info and permissions<br>Manage owned events | EventRepository |

### Invitation
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Invitation** | Represent entrant’s invitation to event (`PENDING`, `ACCEPTED`, `DECLINED`, etc.)<br>Record timestamps and reasons | EntrantProfile, Event, NotificationService |

### NotificationLog
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationLog** | Store notifications sent (who, what, when, channel)<br>Allow admin review | NotificationService, AdminController |

### ImageAsset
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageAsset** | Store uploaded poster metadata (id, mimeType, storagePath)<br>Retrieve or delete poster | ImageStorage |

---

# Controllers & Services

### EventController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventController** | Create/update events<br>Generate event QR codes<br>Fetch and filter event lists<br>Assign poster images | EventRepository, QRCodeService, ImageStorage, OrganizerProfile |

### WaitingListController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingListController** | Join/leave waiting list<br>Enforce entrant limits<br>Count entrants and show map view<br>Handle geo restrictions | Event, WaitingList, GeoService, EventRepository, ProfileRepository |

### LotteryController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **LotteryController** | Randomly draw N entrants<br>Create Invitations<br>Redraw replacements<br>Finalize and export results | Event, WaitingList, Invitation, EventRepository, NotificationService |

### InvitationController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **InvitationController** | Manage acceptance/decline<br>Trigger replacement draws<br>Enforce deadlines | LotteryController, EventRepository, NotificationService |

### NotificationService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationService** | Send win/lose notifications<br>Send messages to entrants<br>Respect opt-outs<br>Log notifications | ProfileRepository, NotificationLog, OrganizerProfile, AdminController |

### QRCodeService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **QRCodeService** | Generate/parse QR codes for events<br>Handle scanned links | EventController, ImageStorage |

### GeoService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **GeoService** | Retrieve and verify entrant location<br>Enforce geolocation requirements | WaitingListController |

### DeviceIdentityService
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **DeviceIdentityService** | Generate unique device identity<br>Provide token for login-free sessions | EntrantProfile, ProfileRepository |

### AdminController
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **AdminController** | Remove events/profiles/images<br>Review logs and data<br>Moderate violations | EventRepository, ProfileRepository, ImageStorage, NotificationLog |

---

## Persistence

### EventRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EventRepository** | CRUD for events, waiting lists, invitations<br>Query and export data (CSV) | Event, WaitingList, Invitation |

### ProfileRepository
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ProfileRepository** | CRUD for entrant and organizer profiles<br>Search/browse for admin | EntrantProfile, OrganizerProfile |

### ImageStorage
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageStorage** | Upload, retrieve, and delete event posters<br>List and filter images for admin | ImageAsset, EventController, AdminController |

---
