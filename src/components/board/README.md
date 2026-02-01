# /src/components/board

Game board components (Chutes & Ladders / Candyland style).

## Components (planned)

- `GameBoard.tsx` - Full board visualization
- `BoardSpace.tsx` - Individual space on the board
- `PlayerPiece.tsx` - Spider token representing each player
- `Hazard.tsx` - Danger spaces (The Broom, The Shoe, etc.)
- `Bonus.tsx` - Reward spaces (Found a Fly, Perfect Web, etc.)
- `MovementAnimation.tsx` - Piece movement between spaces

## Board Mechanics

- Spaces numbered sequentially
- Special spaces trigger effects
- Hazards knock players back
- Bonuses advance players forward
- First to reach the end (with required points) wins the round
