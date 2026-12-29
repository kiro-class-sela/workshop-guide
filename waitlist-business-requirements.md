# Waitlist for meeting rooms: business requirements

**Requested by:** Workplace Services
**Written by:** Tamar Shalev, systems analyst
**Status:** Draft 2, for review

## Background

Employees complain that the popular rooms are always taken. In many cases a room is cancelled at the last minute and stays empty, because nobody knows it became free. We want a waitlist: a person who wanted a room that was taken can wait for it, and gets the room if it becomes free.

## Requirements

1. When a room is already booked, a person can join the waitlist for that room and that time range.
2. A person can be on the waitlist for up to three rooms for the same time range.
3. When a booking is cancelled, the room is held for 15 minutes for the first person on the waitlist for that room and time range.
4. The first person on the waitlist is notified promptly that the room is being held for them.
5. If the first person confirms within the holding time, the room is booked in their name and they are removed from every waitlist for that time range.
6. If the first person does not confirm within the holding time, the room is offered to the next person on the waitlist, in the same way.
7. A room that becomes free after a cancellation can be booked immediately by any employee, so that rooms do not stay empty.
8. A person can leave a waitlist at any time.
9. A waitlist entry is removed when its time range starts.
10. The booking rules of RoomBook apply to a booking that is made from the waitlist.

## Out of scope

- Waitlists for recurring meetings.
- Changing the existing booking rules.

## Open questions

- Who can see the waitlist of a room?
