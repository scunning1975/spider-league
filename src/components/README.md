# /src/components

Reusable UI components organized by feature domain.

## Structure

```
components/
├── chat/      # Chat-related components (messages, input, emoji picker)
├── battle/    # Battle UI (battle screen, animations, results)
├── board/     # Game board components (spaces, pieces, hazards)
├── spider/    # Spider display components (cards, stats, identification)
└── ui/        # Generic UI components (buttons, modals, inputs)
```

## Guidelines

- Each component should be self-contained
- Use TypeScript for all components
- Include prop types/interfaces
- Keep components focused on presentation; logic goes in hooks/services
