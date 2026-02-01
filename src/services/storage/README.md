# /src/services/storage

Local storage and caching services.

## Files (planned)

- `asyncStorage.ts` - Wrapper for React Native AsyncStorage
- `secureStorage.ts` - Secure storage for tokens (react-native-keychain)
- `imageCache.ts` - Caching for spider photos
- `offlineQueue.ts` - Queue for offline actions to sync later

## Storage Keys

- `auth_token` - JWT authentication token
- `user_profile` - Cached user data
- `current_league` - Active league ID
- `spider_roster` - Cached spider collection
- `pending_submissions` - Offline spider submissions
