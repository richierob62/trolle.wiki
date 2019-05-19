## Frontend Routes

Components are organized as follows:

- `Root`
  - `App`
    - `Navbar`
    - `Main` (main contains Route components for the top level routes below)

* `/`
  - `SplashPage` (if not signed in)
  - `HomePage` (if signed in)
* `/login`
  - `LoginForm`
* `/signup`
  - `SignUpForm`
* `/boards`
  - `BoardsListContainer` (all boards for logged in user)
* `/boards/:id`
  - `BoardContainer` (specific board)
* `/cards/:id`
  - `CardContainer` (specific card)
* `/teams/:id`
  - `TeamMenu`
  - `/teams/:id/boards`
    - `BoardsListContainer` (all boards for selected team)
  - `/teams/:id/highlights`
    - `TeamHighlightsContainer` (activity by team members)
  - `/teams/:id/members`
    - `TeamMembersContainer` (team members)
  - `/teams/:id/settings`
    - `TeamMSettingsContainer` (team settings)
* `/teams/:id/tabbed`
  - `TeamTabbedContainer` (specific team page with tabs)
    - `TeamBoardsTab`
    - `TeamMembersTab`
    - `TeamSettingsTab`
* `/users/:id`
  - `UserTabbedContainer` (specific user page with tabs)
    - `UserProfileTab`
    - `UserCardsTab`
    - `UserSettingsTab`
