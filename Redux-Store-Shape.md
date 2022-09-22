 ```JS
store = {
  session: {},
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
        numMembers,
        previewImage
      },
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      }
    },
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        numAttending,
        previewImage,
        Group: {
          groupData,
        }
      }
    },
    singleEvent: {
      eventData,
      numAttending,
      Group: {
        groupData
      }
    },
  },
};
 ```