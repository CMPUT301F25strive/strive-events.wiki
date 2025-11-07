[Figma link to project](https://www.figma.com/design/mUWnxNTEm7lHWPwP0zyvfE/Strive-Events?node-id=0-1&p=f&t=XAhGkGFA6iu8aHIi-0)

# How we addressed the feedbacks
**1. Instead of clustering user stories with (01.01.01, 01.01.02 and 01.06.01 and more), separate it out. I assume you will not have your button be labelled as “Leave / Join Waiting List / Sign Up / decline, so create separate UI storyboards showcasing each button separately.**

We separate the merged UI into different pages.

**2. Given one of your user stories is to filter events based on my interests (which you have dealt with by having categories), why don’t you create a few tags for some of the events which you can sort by? While also displaying them on the event Home Screen such as “Sports”,”Art” or whatever categories you have. Categories don’t need a mandatory inclusion but you can show some events to have categories label**

Not addressed yet, because creating events is not in our part 3 checkpoint. Our plan is to ask organizers choose tag when creating the events

**3. I’ve noticed how you have some tabs for waiting list, pending and history. Show individual UI for each of them or you have mentioned in your acceptance criteria that if you don’t have any history, then you’ll show the “No history events available” page. Include that in your UI.**

We separate individual UI for each term.

**4. You have all your events listed in “My Events” with tabs for “waiting list”, “sign up” and “past”. How are you differentiating events which you are organizing compared to the ones you have signed up / attending for?**

Organizers are not allowed to join their own events. Organizer will see their own events in the Home page (event list), but it will show edit rather than "join waiting list". Event page will show different UI for entrants, organizers and admin. Organizers' own events hence will not be shown in the "My events" page. They will show up in "Manage my events"

**5. How do you handle organizers optionally limiting the number of entrants who can join the waiting list? (US 02.03.01)**

In the Create event page, number of waiting list is optional.

**6. How are you updating the event poster? (US 02.04.02)**

In the event page, organizers can long press the poster to change only the poster, without going to create events page.

**7. When you click the delete icon, it says “poster has been deleted”? I assume you meant to say “Event has been deleted” because you have two delete poster messages, and none for delete event.**

Typo has been fixed.

**8. How are you browsing images? And removing them? Images include event posters and user profile pictures collectively**

A new activity has been added. It's alike the album in the phone, where admin can browser all the images that user uploaded. Clicking will enlarge the image, and admin can choose to delete the images.

**9. How do you send notifications to all  selected entrants/ waiting list/ cancelled entrants (US 02.07.01/02/03) ? From your UI, I can only assume you are sending it to people you are selecting.**

On the sending notification page, we will have buttons of 2 pre-selected groups, where organizers can click on that, and it automatically selects all the people in that group. Otherwise, organizers can choose to send notifications to individuals he/she wish to sends.

**10. You can consider having separate options for notifications setting, where you treat every type of notification as an option. (US 01.04.01, US 01.04.02, US 01.04.03)**
We added different notifications setting, user can choose to receive notifications from (Organizers/Admins, winning the lottery, losing the lottery). To be implemented in part 4.


# UI mockups
New pages are added at the bottom.

<img width="100%" alt="UI mockup-6" src="https://github.com/user-attachments/assets/c3ca415a-3ab1-4360-b442-8316120162f5" />


# StoryBoard Sequence for entrants
<img width="100%" alt="User flow for entrant-5" src="https://github.com/user-attachments/assets/262fc8ef-4231-4aa5-aca1-cb2357671f46" />

# StoryBoard Sequence for organizers
<img width="100%" alt="Organizer workflow-2" src="https://github.com/user-attachments/assets/60fe4e19-f186-4338-9dc1-d06aa8a248ed" />


# StoryBoard Sequence for Admins
<img width="100%" alt="Admin flow-3" src="https://github.com/user-attachments/assets/f96f16e2-106d-466f-ba20-81911b050def" />

