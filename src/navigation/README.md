# /src/navigation

React Navigation configuration and route definitions.

## Files (planned)

- `index.tsx` - Navigation container and root navigator
- `AuthNavigator.tsx` - Login/register flow
- `MainNavigator.tsx` - Main app tab navigator
- `ChatNavigator.tsx` - Chat stack (chat, spider submission, etc.)
- `BoardNavigator.tsx` - Board and battle stack
- `ProfileNavigator.tsx` - Profile and settings stack
- `types.ts` - Navigation TypeScript types

## Navigation Structure

```
Root
├── Auth Stack (unauthenticated)
│   ├── Login
│   ├── Register
│   └── Onboarding
└── Main Tabs (authenticated)
    ├── Home
    ├── Chat Stack
    │   ├── Chat
    │   ├── Camera
    │   └── Spider Identification
    ├── Board Stack
    │   ├── Board
    │   └── Battle
    └── Profile Stack
        ├── Roster
        ├── Leaderboard
        └── Settings
```
