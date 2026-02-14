# Debtris — Tier-2 Spec

> Tetris meets DeFi: Clear lines, forgive debt, stack rewards.

## Overview

Debtris is a blockchain-powered falling-block puzzle game where classic Tetris mechanics intersect with DeFi concepts. Line clears trigger "debt forgiveness" events that redistribute tokens from the pool. Players compete for $DEBT rewards while managing their own financial survival.

## Core Mechanics

### Gameplay Loop

1. **Block Types**: Crypto-themed pieces replace standard Tetrominoes
   - Debt Blocks (red) — Standard pieces, fill your board
   - Yield Fragments (green) — Worth bonus points when cleared
   - Liquidation Bombs (orange) — Clear adjacent rows when matched
   - Collateral Cubes (blue) — Cannot be cleared alone, need neighbors
   - Flash Loan Pieces (purple) — Disappear after 10 seconds if not placed

2. **Line Clears = Debt Forgiveness**
   - Single line: 1x multiplier, 5% pool redistribution
   - Double: 2.5x multiplier, 10% redistribution
   - Triple: 5x multiplier, 20% redistribution  
   - Tetris (4 lines): 10x multiplier, 40% redistribution + "Bailout" event

3. **Cascade Liquidations**
   - Chain clears within 2 seconds trigger cascade bonus
   - Each cascade level: +50% rewards
   - 5+ cascades: "Systemic Risk" mode — entire row auto-clears

### Speed & Difficulty

- Level 1-10: Standard gravity, learning curve
- Level 11-20: "Bear Market" — pieces fall 2x faster
- Level 21-30: "Capitulation" — random pieces turn into Debt Blocks mid-fall
- Level 31+: "Hyperinflation" — board shrinks by 1 row every 30 seconds

## Token Economics

### $DEBT Token

- **Supply**: 1,000,000,000 (1B)
- **Distribution**:
  - 40% — Play-to-earn rewards pool
  - 25% — Treasury (DAO-controlled)
  - 20% — Team & advisors (2-year vest, 6-month cliff)
  - 10% — Liquidity provision
  - 5% — Community airdrops

### Token Utility

1. **Entry Fees**: Stake $DEBT to enter competitive matches
2. **Power-Ups**: Purchase in-game boosts
3. **Governance**: Vote on game parameters, new piece types, reward rates
4. **Staking**: Stake to earn share of platform fees
5. **Customization**: Unlock skins, effects, board themes

### Fee Structure

- Casual mode: Free (ad-supported)
- Ranked mode: 10 $DEBT entry, 90% to prize pool, 10% protocol fee
- High Roller: 1,000 $DEBT entry, winner-take-all minus 5% fee
- Tournament: Variable entry, tiered prize distribution

## Power-Ups

| Power-Up | Cost | Effect |
|----------|------|--------|
| Bailout | 50 $DEBT | Clear 1 random row instantly |
| Refinance | 30 $DEBT | Swap current piece for random new one |
| Flash Loan | 100 $DEBT | 10 seconds of immunity (pieces pass through) |
| Debt Ceiling | 75 $DEBT | Add 2 rows to top of playable area |
| Restructure | 40 $DEBT | Rearrange bottom 3 rows optimally |
| Quantitative Easing | 200 $DEBT | Slow gravity by 50% for 30 seconds |

## Game Modes

### Solo
- **Endless**: Classic survival, personal high scores
- **Sprint**: Clear 40 lines fastest
- **Ultra**: Highest score in 3 minutes

### Competitive
- **1v1 Debt Duels**: Head-to-head, cleared lines send garbage to opponent
- **Battle Royale**: 100 players, last board standing wins pool
- **Team Debt**: 4v4, shared garbage meter, coordinated clearing

### Seasonal
- **Weekly Tournaments**: Bracketed competition, top 8 split 10,000 $DEBT
- **Monthly Championships**: Qualify through ranked, 100,000 $DEBT prize pool
- **Seasonal Leagues**: Bronze → Silver → Gold → Diamond → Degen

## Tier System

| Tier | Name | Requirement | Perks |
|------|------|-------------|-------|
| 1 | Debtor | 0 games | Basic pieces, casual mode |
| 2 | Creditor | 100 games + 50 wins | Ranked access, 1 free power-up/day |
| 3 | Liquidator | 500 games + 60% win rate | Custom board colors, 10% fee discount |
| 4 | Whale | 2,000 games + Top 500 ranking | Exclusive skins, 25% fee discount, governance weight 2x |
| 5 | Central Banker | Top 100 all-time + 10,000 $DEBT staked | All cosmetics, 50% fee discount, governance weight 5x, creator revenue share |

## NFT Integration

### Collectible Pieces
- 5 rarity tiers: Common, Uncommon, Rare, Epic, Legendary
- Special animated effects on legendary pieces
- Seasonal limited editions (holiday themes, collab drops)

### Board Skins
- Background themes: Retro arcade, Neon DeFi, Corporate Meltdown, Bull Run
- Frame styles: Minimalist, Baroque, Cyberpunk, 8-bit
- Victory animations: Confetti, Fireworks, Laser show, Rug pull (ironic)

### Avatar Customization
- Profile pictures that level up with play
- Achievement badges displayed on profile
- Title unlocks ("The Liquidator", "Diamond Hands", "Exit Liquidity")

## Technical Architecture

### Smart Contracts (Base L2)
- `DebtrisCore.sol` — Game state, scoring, prize distribution
- `DebtToken.sol` — ERC-20 with governance extensions
- `DebtrisNFT.sol` — ERC-721 for pieces, boards, cosmetics
- `TournamentManager.sol` — Bracket logic, prize pools, entry handling

### Anti-Cheat
- Commit-reveal for competitive matches
- Server-side validation of move sequences
- Replay system for dispute resolution
- Stake slashing for proven cheaters

### Infrastructure
- Game client: React + Canvas/WebGL
- Real-time sync: WebSocket for multiplayer
- Indexer: TheGraph for leaderboards, history
- IPFS: NFT metadata, replay storage

## Roadmap

### Phase 1: Foundation (Months 1-3)
- Core gameplay implementation
- $DEBT token deployment
- Solo modes launch
- Basic NFT integration

### Phase 2: Competition (Months 4-6)
- 1v1 multiplayer
- Ranked system
- Weekly tournaments
- Power-up marketplace

### Phase 3: Scale (Months 7-9)
- Battle Royale mode
- Mobile apps (iOS/Android)
- Cross-platform accounts
- Partnership integrations

### Phase 4: Ecosystem (Months 10-12)
- DAO governance activation
- Community-created content tools
- Esports league structure
- SDK for third-party modes

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Game balance issues | Beta testing, community feedback loops, adjustable parameters |
| Bot/cheat prevalence | Commit-reveal, server validation, stake slashing |
| Token volatility affecting gameplay | Stable entry fee tiers, prize pools in $DEBT not USD |
| Regulatory concerns | No real-money gambling, skill-based outcomes, clear terms |

## Success Metrics

- DAU/MAU > 20%
- Average session length > 15 minutes
- Tournament participation > 5% of active players
- Token velocity healthy (not hoarded, not dumped)
- Community-created content growth

---

*Clear your debt. Stack your wins. 🎮💸*
