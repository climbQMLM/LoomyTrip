# LoomyTrip: Xie Maonan's contributions

LoomyTrip is a travel-planning app built by a team of seven at NUS-ISS.
This branch is an excerpt: it keeps only the files I wrote or contributed to, mainly the **admin console**.
The complete project, with everyone's work and the full history, is at
[ArTNeby1/LoomyTrip](https://github.com/ArTNeby1/LoomyTrip).

Because the other modules are removed here, this excerpt does not build or run as a full application.

## What to look at

| Area | Location |
|---|---|
| Admin frontend (login, route guard, dashboard, user list, extraction evaluation) | `Frontend_Web/src/admin/` |
| Admin API (login, paginated user list) | `backend/.../controller/Admin*Controller.java`, `backend/.../service/Admin*Service.java` |
| Authorization (user/admin token type, admin role loaded per request) | `backend/.../security/` |
| Backend tests | `AdminConsoleIntegrationTest.java`, `AdminUserServiceTest.java` |
| Frontend tests | `Frontend_Web/src/admin/pages/*.test.jsx` |
| Offline extraction evaluation script | `ML/eval/evaluate_extraction.py` |

AI coding tools were used during development, including for tests.

## Files shared with teammates

These files also contain teammates' code and are kept because my changes are inside them:

- `backend/.../config/SecurityConfig.java`
- `backend/.../security/JwtAuthenticationFilter.java`, `JwtService.java`
- `backend/.../repository/UserRepository.java`
- `backend/pom.xml`
- `Frontend_Web/src/App.jsx`, `TravelerApp.jsx` (traveller routes moved out of `App.jsx`)
- `Frontend_Web/package.json`, `package-lock.json`, `vite.config.js`
- `.gitignore`

A few other files contain small edits by teammates. `git blame` shows the author of each line.
