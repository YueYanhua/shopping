# Repository Guidelines

## Project Structure & Module Organization
- `ruoyi-admin`: Spring Boot entry module with controllers, resources, and app config.
- `ruoyi-framework`, `ruoyi-system`, `ruoyi-quartz`, `ruoyi-generator`, `ruoyi-common`: backend modules; MyBatis mappers live under `ruoyi-*/src/main/resources/mapper`.
- `ruoyi-ui`: Vue 2 + Element UI frontend (`src`, `public`, `build`, `vue.config.js`).
- `sql`: database initialization/upgrade scripts.
- `doc` and `logs`: docs and runtime logs.

## Build, Test, and Development Commands
Backend (from repo root):
- `mvn -pl ruoyi-admin -am clean package` builds the backend jar with dependencies.
- `mvn -pl ruoyi-admin -am spring-boot:run` runs the backend locally.
- `ry.bat` or `ry.sh` starts/stops `ruoyi-admin.jar` after packaging.

Frontend (from `ruoyi-ui`):
- `npm install` installs dependencies (use `npm install --registry=https://registry.npmmirror.com` if npm is slow).
- `npm run dev` starts the dev server (default port 80 from `ruoyi-ui/vue.config.js`).
- `npm run build:stage` / `npm run build:prod` builds stage or production bundles.
- `npm run preview` serves a local preview of the built assets.

## Coding Style & Naming Conventions
- Frontend formatting follows `ruoyi-ui/.editorconfig`: 2-space indentation, LF, trim trailing whitespace.
- Keep Vue components in `PascalCase` under `ruoyi-ui/src/components` and API modules under `ruoyi-ui/src/api`.
- Backend packages use `com.ruoyi.*`; align Java changes with mapper XML and SQL updates.

## Testing Guidelines
- No test frameworks or scripts are defined in this repo. If you add critical logic, introduce tests using standard Spring Boot tooling and document how to run them.
- For UI changes, manually verify key flows and run a production build.

## Commit & Pull Request Guidelines
- Commit messages are short and descriptive (often Chinese); some use prefixes like `fix:`. Keep a one-line summary and avoid noise.
- PRs should include a clear description, verification steps, and links to issues or merge request IDs. Add screenshots/GIFs for UI changes and call out SQL or config changes (e.g., `sql/`, `ruoyi-admin/src/main/resources/application*.yml`).

## Security & Configuration Tips
- Update backend configuration in `ruoyi-admin/src/main/resources/application.yml` and `application-druid.yml` and keep secrets out of git.
- When changing database schema, include a matching script in `sql/` and note required migration steps.
