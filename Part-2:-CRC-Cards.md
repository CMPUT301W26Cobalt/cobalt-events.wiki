## Entrant

### EntrantActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display entrant's profile information | EntrantController |
| Allow entrant to edit their profile | EntrantEditActivity |
| Display list of events entrant has registered for | EventListActivity |
| Allow entrant to navigate to event details | EventDetailActivity |

### EntrantEditActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display current profile values (name, email, phone) | EntrantController |
| Allow editing of name, email, and optional phone number | Entrant |
| Validate edited fields before submission | |
| Send confirmed changes to EntrantController | |
| Allow entrant to delete their profile | |

### EventListActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display all available events an entrant can join | EntrantController |
| Allow entrant to filter events by interest and availability | Event |
| Allow entrant to select an event and go to EventDetailActivity | EventDetailActivity |

### EventDetailActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display event details (name, description, time, place, poster) | EntrantController |
| Allow entrant to join the waiting list for the event | WaitingList |
| Allow entrant to leave the waiting list for the event | |
| Display total number of entrants on the waiting list | |
| Display lottery selection criteria and guidelines | |
| Allow entrant to accept or decline an invitation | |
| Allow entrant to scan QR code to reach this activity | QRCodeController |

### EntrantController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Get and update entrant profile from EntrantDB | EntrantDB |
| Delete an entrant profile from EntrantDB | EntrantActivity |
| Provide EntrantActivity with current profile data | EntrantEditActivity |
| Provide EventListActivity with list of joinable events | EventListActivity |
| Tell EntrantDB to add entrant to a waiting list | EventDetailActivity |
| Tell EntrantDB to remove entrant from a waiting list | WaitingList |
| Receive and forward lottery result to entrant | NotificationController |
| Forward accept/decline response to WaitingList | |

### EntrantDB
| Responsibilities | Collaborators |
|-----------------|---------------|
| Create a new entrant profile in Firebase Firestore | EntrantDBConnector |
| Read entrant profile data from Firebase Firestore | Entrant |
| Update entrant profile data in Firebase Firestore | |
| Delete entrant profile from Firebase Firestore | |
| Add entrant to a waiting list in Firebase Firestore | |
| Remove entrant from a waiting list in Firebase Firestore | |

### EntrantDBConnector
| Responsibilities | Collaborators |
|-----------------|---------------|
| Connects to the Firebase Firestore database | EntrantDB |

### Entrant
| Responsibilities | Collaborators |
|-----------------|---------------|
| Keeps entrant name | |
| Keeps entrant email | |
| Keeps optional phone number | |
| Keeps device ID for login | |
| Keeps history of events registered for | Event |
| Keeps notification preference (opted in/out) | |

---

## Event

### EventController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Create a new event and store it in EventDB | EventDB |
| Update event details in EventDB | EventActivity |
| Delete an event from EventDB | Event |
| Provide EventListActivity with list of all events | EventListActivity |
| Provide EventDetailActivity with one event's details | EventDetailActivity |
| Generate a unique QR code for a new event | QRCodeController |
| Tell EventDB to update the event poster image | ImageController |

### EventDB
| Responsibilities | Collaborators |
|-----------------|---------------|
| Store a new event in Firebase Firestore | EventDBConnector |
| Read event data from Firebase Firestore | Event |
| Update event data in Firebase Firestore | |
| Delete an event from Firebase Firestore | |

### EventDBConnector
| Responsibilities | Collaborators |
|-----------------|---------------|
| Connects to the Firebase Firestore database | EventDB |

### Event
| Responsibilities | Collaborators |
|-----------------|---------------|
| Keeps event name | |
| Keeps event description | |
| Keeps event date, time, and location | |
| Keeps registration open and close dates | |
| Keeps optional event poster image | |
| Keeps reference to organizer | Organizer |
| Keeps reference to WaitingList | WaitingList |
| Keeps list of confirmed attendees | Entrant |
| Keeps optional geolocation requirement flag | |
| Keeps optional waiting list capacity limit | |

---

## Organizer

### OrganizerActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display organizer's events | OrganizerController |
| Allow organizer to create a new event | EventCreateActivity |
| Allow organizer to select an existing event to manage | EventManageActivity |

### EventCreateActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display form for creating a new event | OrganizerController |
| Accept input for event name, description, date, time, location, registration period | Event |
| Accept optional input for waiting list capacity | |
| Accept optional event poster image upload | ImageController |
| Accept optional geolocation requirement toggle | |
| Validate all inputs before submission | |
| Send confirmed event data to OrganizerController | |

### EventManageActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display full details of a selected event | OrganizerController |
| Display waiting list of entrants | WaitingList |
| Display map of where entrants joined from (if geolocation enabled) | GeolocationController |
| Allow organizer to draw lottery sample | LotteryController |
| Allow organizer to draw replacement applicant | LotteryController |
| Allow organizer to send notifications to entrants | NotificationController |
| Display list of chosen entrants | |
| Display list of cancelled entrants | |
| Display final list of enrolled entrants | |
| Allow organizer to cancel entrants who did not sign up | |
| Allow organizer to update event poster | ImageController |
| Allow organizer to enable or disable geolocation requirement | GeolocationController |

### OrganizerController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Tell EventController to create a new event | EventController |
| Tell EventController to update an event | EventDB |
| Provide OrganizerActivity with list of organizer's events | OrganizerActivity |
| Provide EventManageActivity with event details and lists | EventManageActivity |
| Tell LotteryController to run a draw | LotteryController |
| Tell NotificationController to send notifications | NotificationController |
| Tell EntrantDB to cancel an entrant | EntrantDB |

### Organizer
| Responsibilities | Collaborators |
|-----------------|---------------|
| Keeps organizer name | |
| Keeps organizer's list of events | Event |
| Keeps device ID for identification | |

---

## Waiting List

### WaitingList
| Responsibilities | Collaborators |
|-----------------|---------------|
| Keeps list of entrants interested in a specific event | Entrant |
| Tracks status of each entrant (pending, selected, accepted, declined, cancelled) | Event |
| Allows a new entrant to be drawn if a selected entrant declines | LotteryController |
| Enforces optional capacity limit on the waiting list | |
| Records geolocation of entrant at time of joining (if required) | GeolocationController |

### WaitingListDB
| Responsibilities | Collaborators |
|-----------------|---------------|
| Store waiting list entries in Firebase Firestore | WaitingListDBConnector |
| Update entrant status in Firebase Firestore | WaitingList |
| Delete waiting list entries from Firebase Firestore | |
| Read waiting list data from Firebase Firestore | |

### WaitingListDBConnector
| Responsibilities | Collaborators |
|-----------------|---------------|
| Connects to the Firebase Firestore database | WaitingListDB |

---

## Lottery

### LotteryController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Randomly select a specified number of entrants from WaitingList | WaitingList |
| Mark selected entrants as chosen in WaitingListDB | WaitingListDB |
| Draw a replacement entrant when a selected entrant declines | WaitingList |
| Notify NotificationController of results to send to entrants | NotificationController |

---

## Notifications

### NotificationController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Send notification to entrant when selected in lottery | Entrant |
| Send notification to entrant when not selected in lottery | EntrantDB |
| Send notification to all entrants on waiting list | WaitingList |
| Send notification to all selected entrants | LotteryController |
| Send notification to all cancelled entrants | |
| Respect each entrant's notification opt-out preference | |
| Log all notifications sent for admin review | NotificationDB |

### NotificationDB
| Responsibilities | Collaborators |
|-----------------|---------------|
| Store notification logs in Firebase Firestore | NotificationDBConnector |
| Read notification logs from Firebase Firestore | |

### NotificationDBConnector
| Responsibilities | Collaborators |
|-----------------|---------------|
| Connects to the Firebase Firestore database | NotificationDB |

---

## QR Code

### QRCodeController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Generate a unique QR code for a new event | Event |
| Link QR code to event detail page | EventDetailActivity |
| Decode a scanned QR code and navigate to the correct event | EventController |

---

## Image

### ImageController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Upload an event poster image to Firebase Storage | ImageDB |
| Update an existing event poster image | Event |
| Delete an image from Firebase Storage | |
| Provide image URL to EventDetailActivity for display | EventDetailActivity |

### ImageDB
| Responsibilities | Collaborators |
|-----------------|---------------|
| Store image files in Firebase Storage | ImageDBConnector |
| Retrieve image URLs from Firebase Storage | |
| Delete images from Firebase Storage | |

### ImageDBConnector
| Responsibilities | Collaborators |
|-----------------|---------------|
| Connects to Firebase Storage | ImageDB |

---

## Geolocation

### GeolocationController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Retrieve device location when entrant joins a waiting list | WaitingList |
| Store entrant location data with their waiting list entry | WaitingListDB |
| Provide EventManageActivity with map data of entrant locations | EventManageActivity |

---

## Admin

### AdminActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display admin dashboard with browse options | AdminController |
| Allow admin to browse all events | AdminEventBrowseActivity |
| Allow admin to browse all profiles | AdminProfileBrowseActivity |
| Allow admin to browse all uploaded images | AdminImageBrowseActivity |
| Allow admin to review notification logs | AdminController |

### AdminEventBrowseActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display list of all events in the system | AdminController |
| Allow admin to select and remove an event | |

### AdminProfileBrowseActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display list of all entrant and organizer profiles | AdminController |
| Allow admin to select and remove a profile | |
| Allow admin to remove an organizer that violates policy | |

### AdminImageBrowseActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Display all uploaded images in the system | AdminController |
| Allow admin to select and remove an image | ImageController |

### AdminController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Provide AdminEventBrowseActivity with list of all events | EventDB |
| Tell EventDB to delete a selected event | AdminEventBrowseActivity |
| Provide AdminProfileBrowseActivity with list of all profiles | EntrantDB |
| Tell EntrantDB to delete a selected profile | AdminProfileBrowseActivity |
| Tell ImageDB to delete a selected image | ImageDB |
| Retrieve notification logs from NotificationDB | NotificationDB |
| Provide AdminActivity with notification log data | AdminActivity |