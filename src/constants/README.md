# /src/constants

App-wide constants and configuration values.

## Files (planned)

- `config.ts` - Environment config (API URLs, feature flags)
- `theme.ts` - Design system constants (colors, spacing, typography)
- `gameRules.ts` - Game constants (stat ranges, board size, etc.)
- `spiderSpecies.ts` - Spider species data and stat ranges
- `boardSpaces.ts` - Board space definitions and effects
- `punishments.ts` - Punishment types and durations

## Example Constants

```typescript
// gameRules.ts
export const GAME_RULES = {
  MAX_PLAYERS: 8,
  MIN_PLAYERS: 2,
  SUSPENSION_DURATION_DAYS: 14,
  STAT_MIN: 1,
  STAT_MAX: 10,
  BOARD_SIZE: 50,
  POINTS_TO_WIN_MIN: 10,
  POINTS_TO_WIN_MAX: 25,
};
```
