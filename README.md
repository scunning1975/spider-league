# Spider League

**A mobile app based on Tim Robinson and Zach Kanin's legendary Spider League groupchat**

---

## What is Spider League?

Spider League is a competitive league of totally normal people who photograph spiders in the wild and battle them against each other. As Tim Robinson has made abundantly clear: **"Spider League is NOT a joke."**

The concept originates from a groupchat run by comedians Tim Robinson (*I Think You Should Leave*) and Zach Kanin (SNL writer), where members photograph spiders they encounter in the wild, share them in the chat, and compete based on their spiders' power and lethality. Tim Robinson runs "a tight ship" and will not hesitate to enforce the rules.

This app brings Spider League to the masses as a mobile game for iPhone and Android, supporting up to 8 players per league.

---

## Core Concept

> "This is a lifelong game. It requires a life commitment."

Spider League isn't something you play for a weekend. It's a lifestyle. The chat must be fun, engaging, and worth coming back to day after day, year after year.

---

## Game Features

### 1. The Groupchat
- Real-time messaging between up to 8 players
- Full emoji support
- Photo uploads directly from your phone's camera or gallery
- Push notifications for spider submissions and battles
- The social experience IS the game

### 2. Spider Photography & AI Identification
When a player spots a spider in the wild, they:
1. **Photograph it** (from a safe distance using zoom - we encourage safety!)
2. **Upload to the chat**
3. **AI Analysis** - Machine learning identifies:
   - Most likely species
   - Geographic distribution
   - Known behaviors and hunting style
   - Venom potency (if applicable)
   - Size estimates

### 3. Spider Stats & Attributes
After AI identification, players assign stats from a set of attributes. The AI provides realistic ranges based on the actual spider species, but players choose how to distribute within those ranges.

**Proposed Stat Categories:**
| Stat | Description |
|------|-------------|
| **Venom** | Toxicity and delivery efficiency |
| **Speed** | Movement and strike quickness |
| **Web Craft** | Trap-building and silk manipulation |
| **Ambush** | Stealth and surprise attack capability |
| **Durability** | Toughness and survival instinct |
| **Size** | Physical mass and reach |
| **Aggression** | Willingness to engage in combat |
| **Intelligence** | Problem-solving and adaptability |

The key design principle: **Every spider can beat every other spider.** Like Magic: The Gathering, strategy and matchups matter. A tiny but highly venomous spider might defeat a large but slow huntsman. A master web-builder might trap an aggressive jumper.

### 4. Battle System
Battles are **not purely deterministic**. The system incorporates:
- Base stats from spider identification
- Player-assigned attribute distribution
- Randomized environmental factors
- Rock-paper-scissors style type advantages
- Critical hit chances based on species traits

**Battle Resolution:**
- Winners advance on the board
- Losers stay in place (or potentially slide back)

### 5. The Board: Chutes & Ladders Meets Candyland

The game board represents a spider's treacherous journey through a dangerous world.

**Board Elements:**
- **Ladders/Webs Up**: Bonus spaces that boost you forward
- **Chutes/Drains Down**: Hazards that knock you back
- **Special Spaces**: Trigger events, battles, or punishments

**Spider-Themed Hazards:**
- *The Broom*: Knocked back 3 spaces
- *The Shoe*: Return to previous checkpoint
- *The Vacuum*: Slide down to the nearest safe corner
- *Pest Control*: Skip next battle
- *Rain Storm*: All players on outdoor spaces slide back
- *The Glass and Paper*: Relocated to a random space

**Spider-Themed Bonuses:**
- *Found a Fly*: Advance 2 spaces
- *Perfect Web*: Climb to next tier
- *Egg Sac Hatches*: Take an extra turn
- *Warm Corner*: Safe space, immune to next hazard

### 6. Winning the Round
- Victory points are earned through successful battles
- A randomly determined point threshold is set each round
- First player to reach the threshold AND land on the final space wins
- But beware: you can be knocked back even when you're close!

**After a round ends:**
- Stats are recorded to lifetime leaderboards
- New round begins
- The league continues... forever

### 7. The Punishment System (Conduct Violations)

Inspired by Brooks Wheelan being suspended for "calling a spider Jewish" and being forced to take a diversity training class:

**Violations are determined by player vote:**
- Any player can call for a vote against another
- Majority rules (or commissioner decides ties)
- Punishments are comedic but impactful

**Punishment Types:**
| Violation | Consequence |
|-----------|-------------|
| **Submitting a non-spider** | 2-week suspension (per Tim Robinson's rules) |
| **Submitting during suspension** | Additional 2-week suspension |
| **Unsportsmanlike conduct** | Mandatory "Diversity Training" - answer trivia questions about spider species to return |
| **Excessive complaining** | Slide back 5 spaces on the board |
| **Abandoning the chat** | Spider stats decay over time |
| **Disrespecting the Commissioner** | Random board hazard applied immediately |

**The Diversity Class:**
When sentenced to "take a class," players must complete a series of spider identification challenges before they can submit spiders again. It's educational AND punitive.

---

## Technical Architecture

### Platforms
- iOS (iPhone)
- Android

### Tech Stack (TBD)
- **Frontend**: React Native or Flutter for cross-platform
- **Backend**: Node.js/Express or similar
- **Database**: PostgreSQL for user data, MongoDB for chat history
- **AI/ML**:
  - Spider identification model (trained on iNaturalist data or similar)
  - Species attribute lookup database
- **Real-time**: WebSockets for chat functionality
- **Push Notifications**: Firebase Cloud Messaging
- **Image Storage**: AWS S3 or similar

### Key Technical Features
- Real-time chat synchronization
- Image upload and processing pipeline
- ML model inference for spider identification
- Battle calculation engine
- Board state management
- Voting/moderation system

---

## League Structure

### Commissioner
- One player is designated Commissioner (league creator by default)
- Can break tie votes
- Enforces rules
- Runs a tight ship (mandatory)

### Players
- 2-8 players per league
- Each player maintains a roster of photographed spiders
- Lifetime stats tracked across all rounds

### Seasons/Rounds
- Each round has a randomly determined victory threshold
- Rounds can last days, weeks, or months depending on activity
- Lifetime leaderboards persist forever

---

## The Rules (Per Tim Robinson)

1. **You must photograph real spiders** - No internet images, no drawings, no "spider-like" things
2. **It must actually be a spider** - Anthony Kiedis is not a spider. Submitting non-spiders = suspension
3. **No submitting during suspension** - This extends your suspension by 2 weeks
4. **Spider League is NOT a joke** - Take it seriously or face consequences
5. **This is a lifelong commitment** - There is no quitting Spider League

---

## Monetization Strategy (TBD)

Options to explore:
- Free to play with cosmetic purchases (spider accessories, chat themes)
- Premium leagues with enhanced features
- No pay-to-win mechanics (spiders should be earned in the wild)

---

## Development Roadmap

### Phase 1: Foundation
- [ ] Basic chat functionality with emoji support
- [ ] Photo upload from camera/gallery
- [ ] User authentication and league creation
- [ ] Basic database schema

### Phase 2: Spider AI
- [ ] Spider identification ML model integration
- [ ] Species database with attribute ranges
- [ ] Stat assignment interface

### Phase 3: Battle System
- [ ] Battle calculation engine
- [ ] Battle animations/presentation
- [ ] Win/loss tracking

### Phase 4: The Board
- [ ] Board generation and visualization
- [ ] Space effects (hazards and bonuses)
- [ ] Movement and turn system

### Phase 5: Governance
- [ ] Voting system for punishments
- [ ] Suspension tracking
- [ ] "Diversity Training" minigame

### Phase 6: Polish
- [ ] Push notifications
- [ ] Lifetime leaderboards
- [ ] Achievement system
- [ ] App store preparation

---

## References

- [Tim Robinson and Zach Kanin on Late Night with Seth Meyers](https://www.yahoo.com/entertainment/videos/tim-robinson-zach-kanin-share-093500753.html)
- [Brooks Wheelan's Suspension](https://www.yahoo.com/entertainment/videos/brooks-wheelan-got-suspended-spider-093500524.html)
- [Spider League is NOT a joke - Late Night with Seth Meyers](https://x.com/LateNightSeth/status/1910426792139043176)
- [The Spider League (Fan Site)](https://thespiderleague.com/)

---

## Contributing

This project is in active development. Details on contributing will be added as the architecture solidifies.

---

## License

TBD

---

*"Spider League is NOT a joke, and Tim Robinson will not hesitate to enforce the rules."*
