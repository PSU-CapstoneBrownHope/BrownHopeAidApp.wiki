# CI - Continuous Integration

- What are the specific role of this unit? -> list of responsibilities
  - Automate frontend and backend testing
  - Gate merges to the development and production branches on successful testing

- How does this unit interact with the rest of the project
  - Frontend
  - Backend
  - GitHub project repo

- What technology are we using to implement this unit?
  - GitHub actions
  - GitHub workflow script
  - GitHub secrets
  - GitHub branch protection

- CI design:
  - The frontend and backend are built/installed in a VM using ubuntu-latest
  - Front and back tests are run
  - GitHub secrets are used to provide AirTable access

# CD - Continuous Deployment