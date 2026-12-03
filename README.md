# CollabFlow

**Coordinate. Collaborate. Deliver.**

CollabFlow is a team workspace app for assigning work, organising people, controlling access and keeping everyone informed. It is built with Expo / React Native and runs on iOS, Android and the web, with Supabase handling authentication.

> **Status: development preview (MVP).** Authentication is live through Supabase. Tasks, comments and escalations are saved on the device. Organisation, roles, channels, notifications and the activity log use local sample data and are not yet saved to a server. See [Current status](#current-status).

## Features

| Area                       | What you can do |
| -------------------------- | --------------- |
| **Authentication**         | Sign in, create an account, request a password-reset email and set a new password from the recovery link. Sessions persist between visits. |
| **Dashboard**              | See a workspace overview (sample figures), recent tasks and a shortcut to the AI Assistant. Sign out from here. |
| **AI Assistant (preview)** | Pick a suggestion or type a message and see it added to a conversation preview. Nothing is sent to an AI service yet (Stage 1). |
| **Tasks**                  | Create, edit, assign (to approved members only), search and filter tasks. Each task has a priority, category, dates and a status that moves Pending → In Progress → Under Review → Completed. Add comments, report a task as blocked, escalate it to the manager and mark the escalation resolved. Overdue tasks are flagged. |
| **Organisation**           | View team totals, approve pending members, search and filter members, and assign reporting managers (approved owners or project managers only). |
| **Roles**                  | Review the Owner, Admin, Manager and Member roles, toggle permissions per role and create custom roles. Owner permissions are protected. |
| **Channels**               | Create and edit public or private channels, choose which roles can access them, and search or filter the list. |
| **Updates**                | Notifications (filter by All, Unread or Read, mark as read, clear read) and a workspace activity log. Task notifications open the related task. |

### Notifications

Notifications are generated automatically when you:

- create a task, change its status or reassign it;
- report a blocker, escalate a task or resolve an escalation;
- have a task due today, tomorrow or within two days, or past its due date.

## Tech stack

- [Expo](https://expo.dev) SDK 58 and [Expo Router](https://docs.expo.dev/router/introduction/) (file-based routing, tab navigation)
- React Native 0.88, React 19, React Native Web
- [Supabase](https://supabase.com) (`@supabase/supabase-js`) for authentication
- `@react-native-async-storage/async-storage` for on-device persistence of tasks, comments and escalations
- TypeScript

## Getting started

### Prerequisites

- Node.js 20 or later and npm
- A Supabase project (for authentication)
- Optional: Expo Go or a simulator/emulator to run on a device

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```bash
EXPO_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
```

Use only the **publishable (anon)** key here. Never put a service-role key in an `EXPO_PUBLIC_` variable.

### 3. Configure Supabase Auth

In your Supabase project, open **Authentication → URL Configuration** and add the URLs the app uses for password recovery:

- Web: `https://<your-domain>/reset-password` (and `http://localhost:8081/reset-password` for local development)
- Native: the deep link for the `collabflow` scheme, for example `collabflow://reset-password`

Email confirmation is supported; if it is enabled, new users receive a confirmation email after signing up.

### 4. Run the app

```bash
npm start          # start the Expo dev server
npm run web        # run in the browser
npm run ios        # run on an iOS simulator
npm run android    # run on an Android emulator
```

## Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run web` / `ios` / `android` | Start for a specific platform |
| `npm run build` | Export a static web build to `dist/` |
| `npm run lint` | Lint the project (`expo lint`) |
| `npx tsc --noEmit` | Type-check |

## Project structure

```
app/
  _layout.tsx            Root layout: providers, fonts, splash screen
  index.tsx              Redirects to the workspace or sign-in
  (auth)/                login, signup, forgot-password
  reset-password.tsx     Password recovery from the emailed link
  (tabs)/
    _layout.tsx          Protected tab bar (redirects to login if signed out)
    index.tsx            Dashboard
    tasks.tsx            Tasks
    two.tsx              Organisation
    roles.tsx            Roles & permissions
    channels.tsx         Channels
    updates.tsx          Notifications & activity log
    assistant.tsx        AI Assistant preview (reached from the Dashboard)
components/
  TaskFormModal.tsx      Create / edit task form
  TaskDetailsModal.tsx   Details, escalation and discussion
context/
  AuthContext.tsx        Supabase session and auth actions
  NotificationContext.tsx In-memory notifications
lib/supabase.ts          Supabase client
utils/storage.ts         AsyncStorage helpers and storage keys
```

## Using the app

1. **Sign in** or create an account.
2. Open the **Dashboard** and try the AI Assistant preview.
3. In **Organisation**, approve members and assign reporting managers.
4. In **Roles**, review permissions or create a custom role.
5. In **Tasks**, create a task and assign it to an approved member. Use the card button to move it through its statuses, comment on it, or report it as blocked and escalate it.
6. Follow progress in **Updates**.

Task dates use the `YYYY-MM-DD` format and the due date cannot be earlier than the start date.

## Deployment (web)

The web build is a static export deployed on Vercel.

```bash
npm run build      # outputs to dist/
```

`vercel.json` already sets the build command, the `dist` output directory, clean URLs and a fallback to `index.html`. Add the two `EXPO_PUBLIC_SUPABASE_*` variables in your Vercel project settings, then deploy.

For native builds and store submission, use [EAS](https://docs.expo.dev/eas/) (`npx eas-cli@latest build`).

## Current status

**Working now**

- Supabase sign-in, sign-up and password recovery
- Tasks, comments and escalations saved on the device
- Full task workflow, search, filters, overdue flags and reminders
- Organisation, roles and channels interactions
- Notifications and activity log inside the app

**Planned** (from the in-app development notices)

- Save organisation, role and channel data to Supabase and enforce access on the server
- Connect the AI Assistant to an AI service
- Persistent notifications and a server-backed activity log
- Member invitations and channel messaging

### Known limitations

- Dashboard figures are sample data; live counts are on the Tasks screen.
- Notifications are held in memory and reset on restart.
- Task data saved on the device is not synced between devices or users.
- On the web, a task opened from a notification can't be dismissed with **Close details**, because the `taskId` URL parameter keeps the dialog open.

## Contributing

Run `npm run lint` and `npx tsc --noEmit` before opening a pull request. This is an Expo project, so add packages with `npx expo install <package>` to get SDK-compatible versions, and check the [Expo docs](https://docs.expo.dev/versions/latest/) for the installed SDK before using an API from memory. See `AGENTS.md` for the full project guidelines.

## License

Released under the MIT License. See [LICENSE](LICENSE).
