# **3.1 External interfaces**
· **External Interface: Google Maps Integratio**n

· **a) Name:** Google Maps Integration **b) Description:** This interface integrates the Google Maps API to provide users with event locations displayed on an interactive map. **c) Source/Destination:** App interfaces with Google Maps API for event location data. **d) Valid Range/Accuracy/Tolerance:** Latitude and longitude coordinates are accurate to within a few meters. **e) Units of Measure:** Degrees (latitude and longitude). **f) Timing:** Data is retrieved and displayed in real-time when users access event details. **g) Relationships:** Works in conjunction with event location data stored in the app's database. **h) Screen Formats/Organization:** Event detail screen displays the interactive map with event location markers. **i) Window Formats/Organization:** The map is displayed in a dedicated section of the event detail screen. **j) Data Formats:** Coordinates are provided in decimal format (e.g., 37.7749, -122.4194).**k) Command Formats:** The app sends requests to the Google Maps API to retrieve location data. **l) End Messages:** Upon successful integration, the map displays event locations; errors prompt error messages.

· **External Interface: Search Bar with Event Categories**

· **a) Name:** Search Bar with Event Categories **b) Description:** This interface offers users a search bar to find events using keywords and filters by event category. **c) Source/Destination:** User input is the source; app's event database is the destination for search results. **d) Valid Range/Accuracy/Tolerance:** User-provided keywords are within the limits of the language and event data available. **e) Units of Measure:** Characters for keywords and predefined categories. f) Timing: Search results are generated in real-time as users type and submit their search. g) Relationships: Connects user input to the event database for filtering and retrieving relevant events. h) Screen Formats/Organization: The search bar is typically positioned at the top of the app interface. i) Window Formats/Organization: Search results are displayed on a separate screen, organized by event information. j) Data Formats: User-provided keywords and selected event categories are used for filtering. k) Command Formats: User enters keywords or selects a category; app processes the request and displays results. l) End Messages: Search results are displayed based on user input; error messages for invalid inputs.

·

· These defined external interfaces outline the inputs and outputs of the software system and provide a clear understanding of how data flows in and out of the app, how it's processed, and its presentation to users.
# **3.2 Function**
1. **Browse Events:**

· Allow users to browse through a curated list of upcoming events based on categories, dates, and locations.

2. **Search Events:**

· Provide a search bar where users can search for specific events using keywords, categories, or dates.

3. **View Event Details:**

· Display detailed information about each event, including event name, date, time, location, description, images, and relevant links.

4. **Map Integration:**

· Integrate Google Maps to display event locations, helping users visualize where the events will take place.

5.** Event Filtering:**

· Enable users to filter events based on preferences such as event type, date range, and location.

6. **Event Recommendations:**

· Provide personalized event recommendations based on users' past interactions and preferences.

7. **Event Attendance:**

· Allow users to mark their attendance for events they plan to attend, creating a personalized schedule.

8. **Save Favorites:**

· Allow users to bookmark or save their favorite events for quick access later.

9. **Share Events:**

· Enable users to share event details with friends and contacts through social media, email, or messaging apps.

10. **User Profiles:**

· Allow users to create profiles with personal information, interests, and event preferences.

11. **Event Comments and Ratings:**

· Provide a platform for users to leave comments, reviews, and ratings for events they attended.

12. **Notifications:**

· Send push notifications to users about upcoming events, reminders, and important updates.

13. **User Authentication:**

· Implement user authentication and registration using email, social media accounts, or other methods.

14. **Event Creation (Optional):**

· Provide event organizers with the ability to submit and manage their events through the app.

15. **Admin Moderation (Optional):**

· Allow administrators to review and moderate event submissions to ensure quality and accuracy.

16. **Feedback and Support:**

· Provide a way for users to provide feedback, report issues, and seek support from the app's developers.

17. **Localization:**

· Localize the app's interface and content to different languages and regions for a global user base.

18. **User Settings:**

· Offer settings to customize notifications, privacy preferences, and other app-related options.

19. **Analytics and Insights:**

· Implement analytics tools to gather data on user behavior, app usage, and event engagement.

20. **Offline Mode (Optional):**

· Allow users to access previously viewed events and basic functionalities even when they are offline.
# **3.3 Usability Requirements**
1. **Effectiveness:**

· Objective: Users should be able to easily find and engage with events that match their interests.

· Criteria: The app's search functionality should accurately return relevant events based on keywords and filters.

· Measurement: Success rate of finding events matching user preferences: 90% or higher.

2. **Efficiency:**

· Objective: Users should be able to accomplish tasks quickly and with minimal effort.

· Criteria: Users should be able to search for an event and mark their attendance within 2 minutes.

· Measurement: Average time taken to search for an event and mark attendance: 2 minutes or less.

3. **Satisfaction:**

· Objective: Users should find the app enjoyable and user-friendly, leading to high user satisfaction.

· Criteria: Users should rate their overall satisfaction with the app as 4 out of 5 or higher in user surveys.

· Measurement: Average user satisfaction rating: 4 or higher on a 5-point scale.

4. **Learnability:**

· Objective: New users should be able to understand and use the app without extensive training.

· Criteria: Users should be able to perform a basic search and attend an event without assistance within their first 5 minutes of using the app.

· Measurement: Percentage of new users who complete a search and attend an event within 5 minutes: 80% or higher.

5. **Error Tolerance:**

· Objective: Users should be able to recover from errors easily and continue using the app.

· Criteria: Users should receive clear error messages with suggestions for corrective actions in case of input errors.

· Measurement: Percentage of users who successfully recover from input errors without abandoning the task: 90% or higher.