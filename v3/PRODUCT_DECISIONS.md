# Tower Defense Game - Product Decisions Log

## Game Overview
A multiplayer tower defense game built with Phaser.js featuring two opposing players on the same screen.

## Core Mechanics

### Basic Game Structure
- **Two-player local multiplayer** on single screen
- **Mirrored lanes** - top and bottom with symmetric paths
- **Real-time gameplay** with shared timers and resources

### Player Layout
- **Player 1**: Controls bottom lane, UI at bottom
- **Player 2**: Controls top lane, UI at top (upside down for tabletop play)
- **Neutral center**: Income timer and game duration timer

### Economic System
- **Starting bank**: 50 (reduced from initial 100 for tighter early game)
- **Income system**: Passive income every 10 seconds based on income stat
- **Income growth**: Sending enemies increases income (+2 for light, +5 for heavy, +25 for tank)

### Tower System
- **Tower cost**: 20 bank (reduced from 50 for more accessible defense)
- **Tower appearance**: Red squares with black borders (unified design)
- **Tower behavior**: Lock onto targets until out of range, then find new target
- **Placement**: Click in respective half of screen (no special keys needed)

### Enemy Types & Balance

#### Light Blue Enemies (Swarm Units)
- **Cost**: 5 bank
- **Health**: 2 (dies in 2 tower hits)
- **Stock**: 15 max, starts at 0
- **Regeneration**: Every 2 seconds
- **Kill reward**: 5 bank
- **Income bonus**: +2

#### Red Enemies (Balanced Units)
- **Cost**: 25 bank
- **Health**: 10 (dies in 10 tower hits)
- **Stock**: 5 max, starts at 0
- **Regeneration**: Every 10 seconds
- **Kill reward**: 10 bank
- **Income bonus**: +5

#### Black Enemies (Tank Units)
- **Cost**: 100 bank
- **Health**: 50 (dies in 50 tower hits)
- **Stock**: 2 max, starts at 0
- **Regeneration**: Every 20 seconds
- **Kill reward**: 30 bank
- **Income bonus**: +25

### User Interface Decisions

#### Visual Design
- **Retro pixel art style** with blocky, simple sprites
- **Color coding**: Enemies match button colors for intuitive association
- **Health bars**: Red background with colored fill, positioned at corners
- **Path design**: White tiles for clear enemy movement visibility

#### Button Design & Feedback
- **Button cooldown**: 0.3 seconds with visual loading bar effect
- **Stock display**: "Stock: X/Y (Zs)" format showing current/max and regeneration time
- **Button states**: Disabled during cooldown with gradient progress indicator

#### Information Architecture
- **Minimal text**: Removed player numbers, lane labels for cleaner design
- **Essential stats only**: Bank, Income, Stock clearly displayed
- **Visual feedback**: Floating "+X" text when enemies die
- **Real-time updates**: All counters update dynamically

### Game Balance Philosophy

#### Early Game Design
- **Limited starting resources** (50 bank) forces strategic choices
- **No immediate rushing** - all enemy stocks start at 0
- **Tower accessibility** - cheaper towers (20) allow early defense

#### Resource Management
- **Stock system** creates natural pacing and prevents spam
- **Income investment** - sending enemies builds long-term economic advantage
- **Risk/reward scaling** - expensive enemies give proportionally higher rewards

#### Strategic Depth
- **Enemy type choices** create tactical decisions based on situation
- **Timing considerations** due to stock regeneration rates
- **Economic vs military** balance between towers and enemy sending

### Technical Decisions

#### Performance & UX
- **Single HTML file** for easy deployment and sharing
- **No external dependencies** except Phaser CDN
- **Smooth animations** for all UI elements and game objects
- **Zoom disabled** for consistent experience across devices

#### Game State Management
- **Real-time timers** for income, enemy stock, game duration
- **Persistent targeting** for towers until targets leave range
- **Dynamic UI updates** with proper state synchronization

#### Input Handling
- **Simple click controls** - no complex key combinations
- **Spatial interaction** - click location determines player action
- **Button cooldowns** prevent accidental spam clicking

### Future Considerations
- **Expandability**: System designed to easily add new enemy types
- **Balance tweaking**: All values centralized for easy adjustment
- **Visual polish**: Consistent design language throughout
- **Competitive play**: Timer and balanced mechanics support fair matches

---

*Document created: December 24, 2025*
*Game Version: v3*