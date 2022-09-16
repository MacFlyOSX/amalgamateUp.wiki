`store = {`
  `session: {},`
  `groups: {`
    `allGroups: {`
      `[groupId]: {`
        `groupData,`
        `numMembers,`
        `previewImage`
      `},`
      `optionalOrderedList: [],`
    `},`
    `singleGroup: {`
      `groupData,`
      `GroupImages: [imagesData],`
      `Organizer: {`
        `organizerData,`
      `},`
      `Venues: [venuesData],`
    `},`
  `},`
  `events: {`
    `allEvents: {`
      `[eventId]: {`
        `eventData,`
        `numAttending,`
        `previewImage,`
        `Group: {`
          `groupData,`
        `},`
        `Venue: {`
          `venueData,`
        `},`
      `},`
    `},`
    `// In this slice we have much more info about the event than in the allEvents slice.`
    `singleEvent: {`
      `eventData,`
      `numAttending,`
      `Group: {`
        `groupData,`
      `},`
      `Venue: {`
        `venueData,`
      `},`
      `EventImages: [imagesData],`
    `},`
  `},`
`};`