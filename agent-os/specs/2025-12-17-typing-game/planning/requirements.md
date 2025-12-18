# Requirements: Type - Typing Game

**Created:** 2025-12-17
**Status:** Draft

---

## Overview

A typing game with two distinct modes designed for different audiences:
1. **Kids Mode** - A forgiving, encouraging experience for young children (5 y/o)
2. **Word Rain Mode** - A challenging, fast-paced game for advanced users

---

## Target Users

### Primary Users
1. **Young Children (5+ years)** - Learning to type, need encouragement and forgiveness
2. **Casual/Advanced Gamers** - Want a fun typing challenge with increasing difficulty

### User Goals
- **Kids:** Learn to type in a fun, stress-free environment
- **Advanced:** Test typing speed under pressure, beat high scores, survive as long as possible

---

## Mode 1: Kids Mode

### Core Mechanics

#### Word Display
- Single word appears on screen
- Large, clear, child-friendly typography
- Word stays visible until completed
- Current character to type is highlighted/indicated

#### Typing Mechanics
- User types the displayed word character by character
- **Forgiving input:** Wrong character does NOT reset progress
- Child can keep trying until they hit the correct key

#### Error Feedback
- Wrong character: Current character **blinks red**
- No penalty, no reset
- Gentle, non-frustrating feedback

#### Success Feedback
- Word completed: Satisfying **"good job" celebration effect**
- Visual effect (animation, confetti, stars, sparkles, etc.)
- Sound effect for completion
- Next word appears after brief celebration

### Word List (Kids)
- Simple, common words appropriate for 5-year-olds
- Short words (3-6 characters)
- Examples: cat, dog, sun, tree, ball, happy, blue, mom, dad, car

---

## Mode 2: Word Rain Mode

### Core Mechanics

#### Word Rain Display
- Words appear at **top of screen** at regular intervals (emit interval)
- Words slowly **fall toward bottom** of screen (fall speed)
- Multiple words can be visible simultaneously
- Creates a "word rain" effect

#### Typing Target
- User must type the **lowest available word** first
- Clear visual indication of which word is the current target
- Words above the lowest cannot be typed

#### Typing Mechanics
- Type characters in **correct sequence**
- **Strict input:** Wrong character/sequence **resets entire word progress**
- Word continues falling during typing
- Must complete word before it hits bottom

#### Character Feedback
- Correct character: Turns **green with visual effect**
- Effect visible on the falling word itself
- Progress is visible as characters turn green one by one

#### Game Over Condition
- Word reaches **bottom of screen** = **Game Over**
- Clear game over screen with final score
- Option to restart

#### Difficulty Progression
- Speed increases with each correctly typed word
- **Emit speed** (word spawn rate) increases **faster** than **fall speed**
- Creates increasing challenge: more words appearing, slightly faster falling
- Formula: `emit_speed_increase_factor > fall_speed_increase_factor`
- Example: Emit speed +8% per word, Fall speed +3% per word

### Word List (Advanced)
- More challenging vocabulary
- Varied word lengths (4-10+ characters)
- Mix of common and less common words

---

## Shared Features

### Score Tracking

#### Kids Mode Scoring
- Track words completed
- Encouraging display (stars, streaks, etc.)
- No pressure metrics (no WPM for children)

#### Word Rain Scoring
- Display current score during gameplay
- Track words completed
- Track total characters typed
- Final score on game over
- Optional: High score persistence

---

### Sound Effects

#### Typing Sounds
- Audio feedback for keystrokes (subtle)
- Different sound for correct vs incorrect

#### Success Sounds
- **Kids Mode:** Celebratory sound on word completion
- **Word Rain:** Satisfying "pop" or "swoosh" on word completion

#### Game Events
- Game over sound (Word Rain)
- Background music (optional, can be disabled)

#### Sound Controls
- Mute/unmute toggle
- Persist preference

---

### Visual Theme

#### Dark/Light Mode
- Toggle between dark and light themes
- Theme persists across sessions (localStorage)
- Default to system preference or dark

#### Visual Design
- **Kids Mode:** Bright, colorful, playful aesthetic
- **Word Rain:** Clean, focused, game-like aesthetic

---

## Non-Functional Requirements

### Platform
- Web browser application
- Tech stack: **React + TypeScript**
- Works on modern browsers (Chrome, Firefox, Safari, Edge)

### Performance
- Smooth animations (**60 FPS**)
- Instant keystroke feedback (**<50ms**)
- No lag during Word Rain with multiple falling words
- Smooth word falling animation

### Responsiveness
- Desktop-first design
- Functional on tablet-sized screens
- Minimum width: 768px

### Data Persistence
- Theme preference saved locally (localStorage)
- High scores saved locally
- Sound preference saved locally
- No user accounts required

---

## Technical Constraints

- **Client-side only** (no backend)
- Static hosting compatible (Vercel, Netlify, Cloudflare Pages)
- No external API dependencies

---

## Success Criteria

1. **Kids Mode:** 5-year-old can successfully type words with minimal frustration
2. **Kids Mode:** Celebration effects feel rewarding and fun
3. **Word Rain:** Provides engaging challenge that increases in difficulty
4. **Word Rain:** Difficulty curve feels fair but challenging
5. **Performance:** No perceptible lag or stutter during gameplay
6. **Polish:** Sound effects and visual feedback feel satisfying
7. **Accessibility:** Can be played with keyboard only

---

## Out of Scope (Future Enhancements)

- User accounts / online leaderboards
- Multiplayer modes
- Mobile touch typing
- Custom word lists upload
- Detailed statistics/analytics
- Multiple difficulty presets
- Pause functionality
