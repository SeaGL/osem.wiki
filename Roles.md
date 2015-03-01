OSEM comes with role-based administration for the conferences.
The roles can be actionable or not. The capabilities of each actionable role are defined in models/ability.rb

**Actionable Roles** offer extra capabilities to the users (customized access to the admin panel, due to different permissions in https://github.com/openSUSE/osem/blob/master/app/models/ability.rb)

**Labels** are merely informative and will produce a label next to the user in the 'registrations' page.

The available roles are:

LABELS = ['Attendee', 'Volunteer', 'Speaker', 'Sponsor', 'Press', 'Keynote Speaker']

ACTIONABLES = ['Organizer', 'CfP', 'Info Desk', 'Volunteers Coordinator']

And there is also the flag **is_admin** in _users_ table, which will make a user an _Admin_.

1. **Admin**: is set automatically for the first user

   An admin can **create a new conference** and **manage users**

2. **Organizer**: is set automatically for the creator of a conference

   An organizer of a conference can:
   * **manage** everything and anything related to that particular conference
   * **modify the roles** for that conference, eg remove or add organizers / CfP members / etc.
   * **create** a **new** conference

3. **CfP**: (must be added manually by an organizer)

   A CfP committee member can **manage** everything about:
     * Proposals
     * Call for Papers
     * Event Types (that's the available types for a proposal, eg. long talk or workshop)
     * Trakcs
     * Difficulty Levels
     * Email Settings
     * Rooms
     * Commercials for proposals

4. **Info Desk**: (must be added manually by an organizer)

   An Info Desk team member can **manage** everything about: 
     * Registrations
     * Questions
5. **Volunteers Coordinator**: (must be added manually by an organizer)

   A volunteers coordinator can **manage** everything about:
     * Vposition
     * Vday
     
     ( That's the information for volunteering. )
  