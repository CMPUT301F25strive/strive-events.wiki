## Core Entities
### Event
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Event** | - Hold event info: id, name, desc, venue, schedule, capacity, price, registration window, organizerId, posterId, geoRequired<br>- Expose computed status (`REG_OPEN`, `REG_CLOSED`, `DRAWN`, `FINALIZED`) | RegistrationWindow, WaitingList, OrganizerProfile, ImageAsset |

### RegistrationWindow
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **RegistrationWindow** | - Store `openAt`, `closeAt`<br>- Validate if current date is within window | Event |

### WaitingList
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **WaitingList** | - Join/leave entrants for one event<br>- Track all, selected, and cancelled entrants<br>- Provide entrant count for event | EntrantProfile, Event |

### EntrantProfile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **EntrantProfile** | - Store entrant info (name, email, phone, deviceId, preferences, history)<br>- Update or delete profile | DeviceIdentityService, ProfileRepository |

### OrganizerProfile
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **OrganizerProfile** | - Store organizer info and permissions<br>- Manage owned events | EventRepository |

### Invitation
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **Invitation** | - Represent entrant’s invitation to event (`PENDING`, `ACCEPTED`, `DECLINED`, etc.)<br>- Record timestamps and reasons | EntrantProfile, Event, NotificationService |

### NotificationLog
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **NotificationLog** | - Store notifications sent (who, what, when, channel)<br>- Allow admin review | NotificationService, AdminController |

### ImageAsset
| **Class** | **Responsibilities** | **Collaborators** |
|------------|----------------------|-------------------|
| **ImageAsset** | - Store uploaded poster metadata (id, mimeType, storagePath)<br>- Retrieve or delete poster | ImageStorage |
