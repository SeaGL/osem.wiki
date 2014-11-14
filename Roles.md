OSEM comes with role-based administration for the conferences.
The roles can be actionable or not. Meaning that some of the roles offer extra capabilities for the user, whereas other roles are just labels.
The capabilities of each role are defined in models/ability.rb

The available roles are:
LABELS = ['Attendee', 'Volunteer', 'Speaker', 'Sponsor', 'Press', 'Keynote Speaker']
ACTIONABLES = ['Organizer', 'CfP', 'Info Desk', 'Volunteers Coordinator']

1. Admin: is set automatically for first user (it is the attribute 'is_admin' in 'users' table)

   An admin can **create a new conference** and **manage users**

2. Organizer: is set automatically for the creator of the conference

   An organizer of a conference can:
   * **manage** everything and anything related to that particular conference
   * **modify the roles** for that conference, eg remove or add organizers.
   * **create** a **new** conference

3. CfP: must be added manually by an organizer

   A CfP committee member can manage everything about:
     * proposals
     * call for papers
     * event types (that's the available types for a proposal, eg long talk or workshop)
     * trakcs
     * difficulty levels
     * email settings
     * rooms
     * commercials for proposals
  