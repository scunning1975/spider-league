# /src/components/spider

Spider display and management components.

## Components (planned)

- `SpiderCard.tsx` - Card display showing spider photo and stats
- `SpiderStats.tsx` - Stat bars/values display
- `SpiderIdentification.tsx` - AI identification result display
- `StatAssignment.tsx` - UI for player to assign stats within AI ranges
- `SpiderRoster.tsx` - Grid/list of player's collected spiders
- `SpiderDetail.tsx` - Full detail view of a single spider

## Spider Data Structure

```typescript
interface Spider {
  id: string;
  photoUrl: string;
  species: string;
  commonName: string;
  stats: SpiderStats;
  capturedAt: Date;
  capturedLocation?: GeoLocation;
  ownerId: string;
}
```
