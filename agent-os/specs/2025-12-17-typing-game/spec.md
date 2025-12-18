# Type - Typing Game Technical Specification

**Status:** Draft
**Version:** 1.0.0
**Author:** spec-writer agent
**Created:** 2025-12-17
**Last Updated:** 2025-12-17

---

## 1. Feature Overview

Type is a web-based typing game with two distinct modes designed for different audiences and play styles. The application emphasizes smooth performance, satisfying feedback, and age-appropriate design.

### 1.1 Modes

**Kids Mode:**
- Forgiving, encouragement-focused typing experience for children 5+ years old
- Single word display with character-by-character progression
- No penalties for mistakes—gentle error feedback only
- Celebration effects on word completion

**Word Rain Mode:**
- Challenging, fast-paced typing game for advanced users
- Multiple words falling simultaneously from top to bottom
- Strict input validation with progress reset on errors
- Progressive difficulty increase with score tracking
- Game over when any word reaches the bottom

### 1.2 Success Criteria

- Kids Mode: 5-year-olds can successfully type words with minimal frustration
- Word Rain Mode: Engaging challenge with fair difficulty progression
- Performance: Consistent 60 FPS animations with <50ms input latency
- Polish: Satisfying sound effects and visual feedback throughout
- Accessibility: Full keyboard-only navigation and interaction

---

## 2. Functional Requirements

### 2.1 Mode Selection

**FR-1:** The system MUST provide a mode selection screen on application start
- Display two clearly distinguished mode options: "Kids Mode" and "Word Rain Mode"
- Include visual preview or description for each mode
- Allow keyboard navigation (Tab, Enter) and mouse/pointer selection

**FR-2:** The system MUST allow returning to mode selection from any game mode
- Provide "Back" or "Exit" button during gameplay
- Confirm before exiting active Word Rain game (to prevent accidental score loss)
- No confirmation needed for Kids Mode exit

### 2.2 Kids Mode Requirements

**FR-3:** The system MUST display one word at a time in large, child-friendly typography
- Font size: minimum 48px (3rem)
- Font family: Sans-serif, highly legible (e.g., "Comic Sans MS", "Poppins", "Rounded")
- Word centered on screen with ample whitespace
- Current character to type highlighted with distinct visual indicator

**FR-4:** The system MUST implement forgiving input validation
- Wrong character does NOT reset word progress
- User can keep trying until correct character is pressed
- No penalty counter or error tracking visible to child

**FR-5:** The system MUST provide gentle error feedback
- Wrong character triggers red blink animation on current character
- Animation duration: 300ms
- No harsh sounds or visual penalties

**FR-6:** The system MUST celebrate word completion
- Trigger "good job" celebration effect on word completion
- Effect includes: visual animation (confetti, stars, sparkles, or similar)
- Play celebratory sound effect (cheerful, encouraging)
- Brief pause (800ms-1200ms) before next word appears
- Display encouraging message ("Great job!", "Awesome!", "Well done!")

**FR-7:** The system MUST progress to next word after completion
- Next word appears after celebration animation completes
- Words selected randomly from Kids word list (no repeats in sequence of 10)
- Track total words completed and display in non-intrusive manner

**FR-8:** The system MUST use age-appropriate vocabulary
- Word length: 3-6 characters
- Common, familiar words for 5-year-olds
- Examples: cat, dog, sun, tree, ball, happy, blue, mom, dad, car, run, jump, play, book, toy, etc.

### 2.3 Word Rain Mode Requirements

**FR-9:** The system MUST spawn words at regular intervals at top of screen
- Words appear at random horizontal positions within safe boundaries
- Initial spawn interval: 2000ms (2 seconds)
- Words spawn with unique IDs and metadata (position, speed, progress)

**FR-10:** The system MUST animate words falling from top to bottom
- Initial fall speed: 20 pixels per second
- Smooth animation using requestAnimationFrame (60 FPS target)
- Words continue falling during typing

**FR-11:** The system MUST identify and highlight the lowest word as current target
- Lowest word = word with greatest Y position (closest to bottom)
- Visual indicator: border, background color, or glow effect
- Only the lowest word can be typed at any given moment

**FR-12:** The system MUST implement strict input validation
- Characters must be typed in correct sequence
- Wrong character resets ALL progress on current word
- Reset feedback: visual shake animation, error sound
- Word continues falling after reset

**FR-13:** The system MUST provide character completion feedback
- Correct character turns green with brief visual effect (scale pulse, glow)
- Effect remains visible on falling word
- Progress indicator shows completed vs remaining characters

**FR-14:** The system MUST detect and handle game over condition
- Game over triggers when any word's Y position >= screen height - word height
- Immediate pause of all animations
- Display game over screen with final score
- Provide "Restart" and "Back to Menu" options

**FR-15:** The system MUST increase difficulty progressively
- Each correctly completed word increases difficulty
- Emit speed (spawn interval) decreases faster than fall speed increases
- Formula:
  - New emit interval = Previous interval × 0.92 (8% faster spawning)
  - New fall speed = Previous speed × 1.03 (3% faster falling)
  - Minimum emit interval: 800ms
  - Maximum fall speed: 80 pixels per second

**FR-16:** The system MUST track and display score
- Score calculated as: (Words completed × 10) + (Total characters typed × 1)
- Display current score during gameplay (top-right corner)
- Display final score on game over screen
- Track high score in localStorage

**FR-17:** The system MUST use challenging vocabulary
- Word length: 4-10+ characters
- Mix of common and less common words
- Examples: keyboard, function, mountain, butterfly, challenge, velocity, architecture, phenomenon, etc.
- No profanity or inappropriate words

### 2.4 Shared Features Requirements

**FR-18:** The system MUST provide sound effect controls
- Mute/unmute toggle accessible from all screens
- Visual indicator of current mute state (icon change)
- Persist sound preference in localStorage
- Keyboard shortcut: "M" key toggles mute

**FR-19:** The system MUST support dark and light themes
- Toggle between dark and light visual themes
- Persist theme preference in localStorage
- Default to system preference on first visit (prefers-color-scheme)
- Keyboard shortcut: "T" key toggles theme
- Theme toggle accessible from all screens

**FR-20:** The system MUST provide keyboard-only navigation
- All interactive elements accessible via Tab key
- Enter/Space activates buttons and selections
- Escape key returns to previous screen or menu
- Focus indicators clearly visible on all interactive elements

---

## 3. Non-Functional Requirements

### 3.1 Performance

**NFR-1:** The system MUST maintain 60 FPS animation frame rate
- Word falling animations smooth and consistent
- No dropped frames during simultaneous word spawning/falling (Word Rain)
- Use requestAnimationFrame for all animations

**NFR-2:** The system MUST respond to keyboard input within 50ms
- Character feedback (correct/incorrect) appears immediately
- No perceptible lag between keypress and visual response
- Use keydown event listeners (not keypress, which is deprecated)

**NFR-3:** The system MUST optimize rendering performance
- Use CSS transforms (translate3d) for GPU-accelerated animations
- Avoid layout thrashing (batch DOM reads/writes)
- Use React.memo and useMemo for expensive component renders
- Prefer useRef for frame-by-frame mutable state (avoid state updates during animations)

**NFR-4:** The system MUST load and start within 2 seconds
- Initial page load: < 2 seconds on 4G connection
- Asset optimization: minified JavaScript, compressed images/sounds
- Lazy load non-critical assets

### 3.2 Browser Compatibility

**NFR-5:** The system MUST support modern browsers
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- No Internet Explorer support required

**NFR-6:** The system MUST be responsive to different screen sizes
- Desktop-first design (primary target: 1280×720 and above)
- Minimum supported width: 768px (tablet landscape)
- Functional on tablet-sized screens (1024×768)
- No mobile phone support required (< 768px width displays message)

### 3.3 Accessibility

**NFR-7:** The system MUST support keyboard-only interaction
- All features accessible without mouse/pointer
- Logical tab order for focus navigation
- Visible focus indicators (outline, highlight, or border)

**NFR-8:** The system MUST provide adequate contrast ratios
- Text contrast: minimum 4.5:1 for normal text (WCAG AA)
- UI contrast: minimum 3:1 for interactive elements
- Both dark and light themes meet contrast requirements

**NFR-9:** The system MUST support screen reader accessibility (basic)
- Semantic HTML elements (button, nav, main, etc.)
- ARIA labels for icon-only buttons
- Status messages announced via aria-live regions

### 3.4 Data Persistence

**NFR-10:** The system MUST persist user preferences locally
- Theme preference (dark/light)
- Sound preference (muted/unmuted)
- High score for Word Rain Mode
- Use localStorage API
- Graceful degradation if localStorage unavailable (in-memory only)

### 3.5 Reliability

**NFR-11:** The system MUST handle edge cases gracefully
- Rapid key mashing does not break game state
- Window resize during gameplay does not crash application
- Focus loss/regain does not corrupt game state
- Invalid localStorage data does not prevent application start

---

## 4. Data Models

### 4.1 TypeScript Interfaces

#### Game State (Kids Mode)

```typescript
interface KidsGameState {
  currentWord: Word;
  currentCharIndex: number;
  wordsCompleted: number;
  recentWords: string[]; // Track last 10 words to avoid immediate repeats
  isShowingCelebration: boolean;
  celebrationMessage: string;
}

interface Word {
  id: string;
  text: string;
  displayText: string; // For rendering with highlighting
}
```

#### Game State (Word Rain Mode)

```typescript
interface WordRainGameState {
  words: FallingWord[];
  currentTargetId: string | null; // ID of lowest word
  score: number;
  wordsCompleted: number;
  totalCharsTyped: number;
  isGameOver: boolean;
  difficulty: DifficultySettings;
  lastSpawnTime: number;
}

interface FallingWord {
  id: string;
  text: string;
  x: number; // Horizontal position (pixels)
  y: number; // Vertical position (pixels)
  speed: number; // Fall speed (pixels per frame)
  progress: number; // Characters typed correctly (0 to text.length)
  createdAt: number; // Timestamp for animation timing
}

interface DifficultySettings {
  spawnInterval: number; // Milliseconds between word spawns
  fallSpeed: number; // Pixels per second
}

// Initial difficulty values
const INITIAL_DIFFICULTY: DifficultySettings = {
  spawnInterval: 2000, // 2 seconds
  fallSpeed: 20, // 20 pixels per second
};

const DIFFICULTY_LIMITS = {
  minSpawnInterval: 800, // Fastest spawn rate
  maxFallSpeed: 80, // Fastest fall speed
};
```

#### Global Application State

```typescript
interface AppState {
  currentMode: 'menu' | 'kids' | 'wordrain';
  theme: 'dark' | 'light';
  isMuted: boolean;
  highScore: number;
}

interface AppSettings {
  theme: 'dark' | 'light';
  isMuted: boolean;
  highScore: number;
}
```

#### Action Types (useReducer)

```typescript
// Kids Mode Actions
type KidsAction =
  | { type: 'START_GAME'; word: Word }
  | { type: 'CORRECT_CHAR'; charIndex: number }
  | { type: 'INCORRECT_CHAR' }
  | { type: 'WORD_COMPLETED'; message: string }
  | { type: 'NEXT_WORD'; word: Word }
  | { type: 'RESET_GAME' };

// Word Rain Mode Actions
type WordRainAction =
  | { type: 'START_GAME' }
  | { type: 'SPAWN_WORD'; word: FallingWord }
  | { type: 'UPDATE_POSITIONS'; deltaTime: number }
  | { type: 'CORRECT_CHAR'; wordId: string }
  | { type: 'INCORRECT_CHAR'; wordId: string }
  | { type: 'COMPLETE_WORD'; wordId: string }
  | { type: 'GAME_OVER' }
  | { type: 'RESTART_GAME' };

// App Actions
type AppAction =
  | { type: 'SET_MODE'; mode: 'menu' | 'kids' | 'wordrain' }
  | { type: 'TOGGLE_THEME' }
  | { type: 'TOGGLE_MUTE' }
  | { type: 'UPDATE_HIGH_SCORE'; score: number };
```

### 4.2 Word Lists

#### Kids Word List (Example)

```typescript
const KIDS_WORDS: string[] = [
  // 3 characters
  'cat', 'dog', 'sun', 'run', 'hop', 'toy', 'car', 'box', 'hat', 'red',
  'bus', 'bug', 'cup', 'pen', 'bed', 'fox', 'ant', 'bat',

  // 4 characters
  'ball', 'tree', 'play', 'jump', 'book', 'duck', 'fish', 'star', 'moon', 'bird',
  'frog', 'milk', 'cake', 'door', 'blue', 'song', 'bear', 'rain',

  // 5 characters
  'happy', 'apple', 'house', 'water', 'pizza', 'green', 'horse', 'chair', 'table', 'mouse',
  'plant', 'bread', 'smile', 'music', 'dream',

  // 6 characters
  'yellow', 'purple', 'friend', 'flower', 'cookie', 'orange', 'rocket', 'dragon', 'castle', 'banana',
];
```

#### Word Rain Word List (Example)

```typescript
const WORDRAIN_WORDS: string[] = [
  // 4-5 characters
  'code', 'type', 'game', 'fast', 'word', 'rain', 'keys', 'speed', 'focus', 'quick',

  // 6-7 characters
  'typing', 'finger', 'letter', 'rhythm', 'master', 'player', 'arcade', 'combo', 'streak',

  // 8-10 characters
  'keyboard', 'function', 'mountain', 'velocity', 'creation', 'dinosaur', 'butterfly', 'adventure',
  'waterfall', 'challenge', 'lightning', 'algorithm', 'generator', 'paragraph',

  // 10+ characters
  'architecture', 'performance', 'development', 'Application', 'programming', 'spectacular',
  'phenomenon', 'typescript', 'javascript', 'achievement',
];
```

### 4.3 Local Storage Schema

```typescript
interface LocalStorageSchema {
  'type-game-theme': 'dark' | 'light';
  'type-game-muted': 'true' | 'false'; // Stored as strings
  'type-game-high-score': string; // Number stored as string
}

// Helper functions
const STORAGE_KEYS = {
  THEME: 'type-game-theme',
  MUTED: 'type-game-muted',
  HIGH_SCORE: 'type-game-high-score',
} as const;

function saveSettings(settings: AppSettings): void {
  try {
    localStorage.setItem(STORAGE_KEYS.THEME, settings.theme);
    localStorage.setItem(STORAGE_KEYS.MUTED, String(settings.isMuted));
    localStorage.setItem(STORAGE_KEYS.HIGH_SCORE, String(settings.highScore));
  } catch (error) {
    console.warn('Failed to save settings to localStorage:', error);
  }
}

function loadSettings(): Partial<AppSettings> {
  try {
    return {
      theme: (localStorage.getItem(STORAGE_KEYS.THEME) as 'dark' | 'light') || undefined,
      isMuted: localStorage.getItem(STORAGE_KEYS.MUTED) === 'true',
      highScore: parseInt(localStorage.getItem(STORAGE_KEYS.HIGH_SCORE) || '0', 10),
    };
  } catch (error) {
    console.warn('Failed to load settings from localStorage:', error);
    return {};
  }
}
```

---

## 5. Architecture & Design

### 5.1 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         React App                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   App Component                        │  │
│  │  (Global state: mode, theme, sound, high score)       │  │
│  │                  useReducer + Context                  │  │
│  └───────────┬───────────────────────────────────────────┘  │
│              │                                                │
│      ┌───────┴────────┬─────────────────┬─────────────────┐ │
│      │                │                 │                 │ │
│  ┌───▼─────┐   ┌──────▼──────┐   ┌─────▼──────┐   ┌──────▼──┐
│  │  Mode   │   │    Kids     │   │ Word Rain  │   │ Settings│
│  │Selection│   │    Mode     │   │    Mode    │   │  Panel  │
│  └─────────┘   └─────────────┘   └────────────┘   └─────────┘
│                      │                   │                    │
│                ┌─────▼─────┐       ┌────▼─────┐              │
│                │WordDisplay│       │WordRain  │              │
│                │           │       │Container │              │
│                └───────────┘       └────┬─────┘              │
│                                         │                     │
│                                    ┌────▼─────┐              │
│                                    │Falling   │              │
│                                    │Word (×N) │              │
│                                    └──────────┘              │
└─────────────────────────────────────────────────────────────┘
          │                          │
    ┌─────▼──────┐           ┌───────▼────────┐
    │ Sound      │           │   Animation    │
    │ Manager    │           │   Loop         │
    │ (Web Audio)│           │(requestAnimationFrame)
    └────────────┘           └────────────────┘
```

### 5.2 Component Hierarchy

```
App
├── AppProvider (Context for global state)
│   ├── ModeSelection
│   │   ├── ModeCard (Kids)
│   │   └── ModeCard (Word Rain)
│   │
│   ├── KidsMode
│   │   ├── WordDisplay
│   │   │   └── CharacterSpan (×N, one per character)
│   │   ├── CelebrationEffect
│   │   └── StatsDisplay (words completed)
│   │
│   ├── WordRainMode
│   │   ├── GameHeader (score, difficulty)
│   │   ├── WordRainContainer
│   │   │   └── FallingWord (×N, dynamic)
│   │   │       └── CharacterSpan (×N, one per character)
│   │   └── GameOverScreen
│   │
│   ├── SettingsPanel
│   │   ├── ThemeToggle
│   │   └── SoundToggle
│   │
│   └── BackButton
```

### 5.3 State Management Strategy

**Global State (React Context + useReducer):**
- Current mode (menu, kids, wordrain)
- Theme preference (dark, light)
- Sound muted status
- High score

**Kids Mode Local State (useReducer):**
- Current word
- Current character index
- Words completed count
- Celebration status

**Word Rain Mode Local State (useReducer):**
- Array of falling words
- Current target word ID
- Score, words completed, chars typed
- Game over status
- Difficulty settings

**Ref-based State (useRef, not useState):**
- Animation frame IDs (for cleanup)
- Last frame timestamp (for delta time calculation)
- Sound effect instances
- DOM element references for imperative updates

**Rationale:**
- useReducer for complex state transitions (game logic)
- Context for truly global settings (theme, sound)
- useRef for high-frequency updates during animations (avoid re-renders)
- localStorage sync only on significant changes, not every frame

### 5.4 Animation Strategy

**requestAnimationFrame Game Loop:**

```typescript
function useGameLoop(callback: (deltaTime: number) => void, isActive: boolean) {
  const frameIdRef = useRef<number>();
  const lastTimeRef = useRef<number>(0);

  useEffect(() => {
    if (!isActive) return;

    function loop(currentTime: number) {
      const deltaTime = currentTime - lastTimeRef.current;
      lastTimeRef.current = currentTime;

      // Skip first frame (deltaTime would be too large)
      if (deltaTime < 100) {
        callback(deltaTime);
      }

      frameIdRef.current = requestAnimationFrame(loop);
    }

    frameIdRef.current = requestAnimationFrame(loop);

    return () => {
      if (frameIdRef.current) {
        cancelAnimationFrame(frameIdRef.current);
      }
    };
  }, [isActive, callback]);
}
```

**GPU-Accelerated Animations:**
- Use CSS `transform: translate3d(x, y, 0)` for falling words (not top/left)
- Use `transform: scale()` for pulse effects (not width/height)
- Use `opacity` for fade effects
- Avoid layout-triggering properties during animation

**Delta Time Normalization:**
- Calculate delta time between frames
- Multiply movement by deltaTime to ensure consistent speed across refresh rates
- Formula: `newY = oldY + (fallSpeed * deltaTime / 1000)` (fallSpeed in px/second)

### 5.5 Sound System Architecture

**Sound Manager Service:**

```typescript
class SoundManager {
  private audioContext: AudioContext | null = null;
  private sounds: Map<string, AudioBuffer> = new Map();
  private isMuted: boolean = false;

  async loadSound(name: string, url: string): Promise<void> {
    // Load and decode audio file
  }

  play(name: string, volume: number = 1.0): void {
    // Play sound if not muted
  }

  setMuted(muted: boolean): void {
    this.isMuted = muted;
  }
}

// Sound types
const SOUNDS = {
  KIDS_CORRECT: 'kids-correct.mp3',
  KIDS_WRONG: 'kids-wrong.mp3',
  KIDS_COMPLETE: 'kids-complete.mp3',
  WORDRAIN_CORRECT: 'wordrain-correct.mp3',
  WORDRAIN_WRONG: 'wordrain-wrong.mp3',
  WORDRAIN_COMPLETE: 'wordrain-complete.mp3',
  GAME_OVER: 'game-over.mp3',
} as const;
```

### 5.6 Technology Choices

**React 18+ with TypeScript:**
- Rationale: Industry-standard UI library with excellent TypeScript support
- useReducer for predictable state management
- React Context for prop drilling avoidance
- Strict mode enabled for development

**Vite for Build Tool:**
- Rationale: Fast development server with HMR, modern build optimizations
- TypeScript support out of the box
- Faster than Create React App or Webpack
- Trade-off: Newer tool, but stable and widely adopted

**CSS Modules or Tailwind CSS:**
- Option A: CSS Modules for scoped styles, minimal bundle size
- Option B: Tailwind CSS for rapid UI development, utility-first approach
- Recommendation: **Tailwind CSS** for faster development and built-in design system
- Trade-off: Larger initial CSS bundle, but PurgeCSS removes unused styles in production

**Web Audio API:**
- Rationale: Modern, powerful audio API with precise timing control
- Lower latency than HTML5 <audio> elements
- Better control over playback and mixing
- Trade-off: More complex API, but necessary for game-quality audio feedback

**No State Management Library (Redux, Zustand, etc.):**
- Rationale: Application state is simple enough for useReducer + Context
- Avoids additional dependencies and boilerplate
- Trade-off: More manual setup, but appropriate for project scope

---

## 6. Component Specifications

### 6.1 App Component

**Purpose:** Root component, manages global state and routing between modes

**State:**
- Current mode (menu | kids | wordrain)
- Theme (dark | light)
- Sound muted status
- High score

**Props:** None

**Key Methods:**
- `setMode(mode)` - Navigate to different mode
- `toggleTheme()` - Switch between dark/light
- `toggleMute()` - Mute/unmute sounds
- `updateHighScore(score)` - Update high score if new score is higher

**Keyboard Handlers:**
- `M` key - Toggle mute
- `T` key - Toggle theme
- `Escape` - Return to mode selection (with confirmation if in active game)

### 6.2 ModeSelection Component

**Purpose:** Display mode selection screen with two mode options

**Props:**
```typescript
interface ModeSelectionProps {
  onSelectMode: (mode: 'kids' | 'wordrain') => void;
}
```

**Rendering:**
- Two large, visually distinct cards for each mode
- Mode preview/description
- Keyboard navigation support (Tab, Enter)

### 6.3 KidsMode Component

**Purpose:** Main container for Kids Mode gameplay

**State (useReducer):**
```typescript
interface KidsGameState {
  currentWord: Word;
  currentCharIndex: number;
  wordsCompleted: number;
  recentWords: string[];
  isShowingCelebration: boolean;
  celebrationMessage: string;
}
```

**Key Methods:**
- `handleKeyPress(event)` - Process keyboard input
- `checkCharacter(key)` - Validate typed character
- `completeWord()` - Trigger celebration, load next word
- `getNextWord()` - Select random word (avoid recent repeats)

**Child Components:**
- WordDisplay - Renders current word with character highlighting
- CelebrationEffect - Shows confetti/stars animation
- StatsDisplay - Shows words completed count

### 6.4 WordDisplay Component (Kids Mode)

**Purpose:** Display current word with character-by-character highlighting

**Props:**
```typescript
interface WordDisplayProps {
  word: string;
  currentCharIndex: number;
  showError: boolean; // Triggers red blink on current char
}
```

**Rendering:**
- Large, centered word (48px+ font size)
- Characters rendered as individual <span> elements
- Current character highlighted (border, background, or underline)
- Completed characters styled differently (green or dimmed)
- Error state triggers red blink animation (300ms)

### 6.5 CelebrationEffect Component

**Purpose:** Display celebration animation and message on word completion

**Props:**
```typescript
interface CelebrationEffectProps {
  isVisible: boolean;
  message: string; // "Great job!", "Awesome!", etc.
  onComplete: () => void; // Callback when animation finishes
}
```

**Animation:**
- Confetti, stars, or sparkles falling/floating
- Brief duration (800ms-1200ms)
- Fade in message, hold, fade out
- Calls onComplete callback when animation finishes

**Implementation:**
- CSS animations or Canvas-based particles
- Lightweight to avoid performance impact

### 6.6 WordRainMode Component

**Purpose:** Main container for Word Rain Mode gameplay

**State (useReducer):**
```typescript
interface WordRainGameState {
  words: FallingWord[];
  currentTargetId: string | null;
  score: number;
  wordsCompleted: number;
  totalCharsTyped: number;
  isGameOver: boolean;
  difficulty: DifficultySettings;
  lastSpawnTime: number;
}
```

**Key Methods:**
- `handleKeyPress(event)` - Process keyboard input
- `spawnWord()` - Create new falling word at top
- `updateWordPositions(deltaTime)` - Move all words down based on delta time
- `checkGameOver()` - Detect if any word reached bottom
- `completeWord(wordId)` - Remove completed word, update score, increase difficulty
- `resetWordProgress(wordId)` - Reset typing progress on error

**Animation Loop (useGameLoop hook):**
```typescript
const gameLoop = useCallback((deltaTime: number) => {
  dispatch({ type: 'UPDATE_POSITIONS', deltaTime });

  // Check if it's time to spawn a new word
  const now = Date.now();
  if (now - state.lastSpawnTime >= state.difficulty.spawnInterval) {
    const newWord = createFallingWord();
    dispatch({ type: 'SPAWN_WORD', word: newWord });
  }

  // Check game over condition
  const hitBottom = state.words.some(w => w.y >= screenHeight - wordHeight);
  if (hitBottom) {
    dispatch({ type: 'GAME_OVER' });
  }
}, [state, dispatch]);

useGameLoop(gameLoop, !state.isGameOver);
```

**Child Components:**
- GameHeader - Displays score, difficulty info
- WordRainContainer - Container for falling words
- FallingWord (×N) - Individual falling word components
- GameOverScreen - Shown when game ends

### 6.7 FallingWord Component

**Purpose:** Render individual falling word with progress tracking

**Props:**
```typescript
interface FallingWordProps {
  word: FallingWord;
  isTarget: boolean; // Is this the lowest word?
  screenHeight: number;
}
```

**Rendering:**
- Positioned absolutely using transform: translate3d(x, y, 0)
- Characters rendered as individual <span> elements
- Completed characters styled green
- Current character highlighted if this is target word
- Target word has distinct visual indicator (border, glow)

**Styling:**
```css
.falling-word {
  position: absolute;
  /* Use GPU-accelerated transform */
  transform: translate3d(var(--x), var(--y), 0);
  will-change: transform; /* Hint for browser optimization */
}

.falling-word.target {
  outline: 2px solid var(--highlight-color);
  box-shadow: 0 0 10px var(--highlight-color);
}
```

### 6.8 GameOverScreen Component

**Purpose:** Display final score and restart options

**Props:**
```typescript
interface GameOverScreenProps {
  score: number;
  wordsCompleted: number;
  highScore: number;
  isNewHighScore: boolean;
  onRestart: () => void;
  onBackToMenu: () => void;
}
```

**Rendering:**
- Large "Game Over" title
- Final score display (prominent)
- High score display (if new high score, show celebration)
- Statistics: words completed, total characters typed
- Two action buttons: "Restart" and "Back to Menu"
- Keyboard support: Enter to restart, Escape for menu

### 6.9 SettingsPanel Component

**Purpose:** Provide theme and sound controls

**Props:**
```typescript
interface SettingsPanelProps {
  theme: 'dark' | 'light';
  isMuted: boolean;
  onToggleTheme: () => void;
  onToggleMute: () => void;
}
```

**Rendering:**
- Icon buttons for theme (sun/moon) and sound (speaker/mute)
- Tooltips on hover
- Visible on all screens (corner position)
- Animated transitions for icon changes

---

## 7. Visual Design Specifications

### 7.1 Kids Mode Aesthetic

**Color Palette (Light Theme):**
- Primary Background: `#FFF8E7` (Warm cream)
- Word Container: `#FFFFFF` (White)
- Current Character Highlight: `#FFD700` (Gold)
- Completed Character: `#90EE90` (Light Green)
- Error Blink: `#FF6B6B` (Soft Red)
- Text: `#2C3E50` (Dark Navy)

**Color Palette (Dark Theme):**
- Primary Background: `#2C3E50` (Dark Navy)
- Word Container: `#34495E` (Lighter Navy)
- Current Character Highlight: `#F39C12` (Orange)
- Completed Character: `#2ECC71` (Green)
- Error Blink: `#E74C3C` (Red)
- Text: `#ECF0F1` (Light Gray)

**Typography:**
- Font Family: "Comic Sans MS", "Poppins", "Rounded", sans-serif
- Word Font Size: 64px (4rem)
- Celebration Message: 32px (2rem), bold
- Stats Display: 20px (1.25rem)

**Animation Style:**
- Playful, bouncy animations (ease-out timing)
- Bright, cheerful colors
- Large, friendly UI elements
- Ample whitespace

### 7.2 Word Rain Mode Aesthetic

**Color Palette (Light Theme):**
- Primary Background: `#F8F9FA` (Light Gray)
- Word Background: `#FFFFFF` (White)
- Target Word Highlight: `#007BFF` (Blue)
- Completed Character: `#28A745` (Green)
- Error Feedback: `#DC3545` (Red)
- Text: `#212529` (Dark)

**Color Palette (Dark Theme):**
- Primary Background: `#1A1A2E` (Deep Blue-Black)
- Word Background: `#0F3460` (Navy Blue)
- Target Word Highlight: `#16213E` (Bright Blue)
- Completed Character: `#00FF41` (Neon Green)
- Error Feedback: `#FF0040` (Neon Red)
- Text: `#E2E2E2` (Light Gray)

**Typography:**
- Font Family: "Fira Code", "Monaco", "Courier New", monospace
- Word Font Size: 24px (1.5rem)
- Score Display: 32px (2rem), bold
- Header/UI: 18px (1.125rem)

**Animation Style:**
- Smooth, precise animations (linear timing for falling)
- Sharp, focused visual feedback
- Minimal, game-like UI
- High contrast for visibility

### 7.3 Animation Specifications

**Kids Mode - Error Blink:**
```css
@keyframes errorBlink {
  0%, 100% {
    color: inherit;
    transform: scale(1);
  }
  50% {
    color: var(--error-color);
    transform: scale(1.15);
  }
}

.character.error {
  animation: errorBlink 300ms ease-in-out;
}
```

**Kids Mode - Celebration Confetti:**
- 20-30 particles (colored circles or stars)
- Emit from center, spread outward
- Gravity effect (fall down after rising)
- Fade out after 1 second
- CSS keyframes or Canvas-based

**Word Rain - Character Complete:**
```css
@keyframes charComplete {
  0% {
    transform: scale(1);
    color: inherit;
  }
  50% {
    transform: scale(1.2);
    color: var(--complete-color);
  }
  100% {
    transform: scale(1);
    color: var(--complete-color);
  }
}

.character.complete {
  animation: charComplete 200ms ease-out;
  color: var(--complete-color);
}
```

**Word Rain - Word Reset Shake:**
```css
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-10px); }
  75% { transform: translateX(10px); }
}

.word.reset {
  animation: shake 300ms ease-in-out;
}
```

### 7.4 Responsive Layout

**Desktop (1280×720 and above):**
- Kids Mode: Word centered, large font (64px)
- Word Rain: Full-height play area, header with score
- Settings: Fixed position top-right corner

**Tablet (768×1024):**
- Kids Mode: Word centered, slightly smaller font (56px)
- Word Rain: Adjusted spawn width, same fall mechanics
- Settings: Adjusted for touch targets (larger buttons)

**Below 768px:**
- Display message: "This game requires a larger screen. Please use a tablet or desktop device."
- No gameplay available

---

## 8. Sound System Specifications

### 8.1 Sound Effects Required

**Kids Mode:**
- `kids-correct.mp3` - Subtle, encouraging sound on correct character (100ms, soft chime)
- `kids-wrong.mp3` - Gentle, non-harsh sound on wrong character (150ms, soft "oops" tone)
- `kids-complete.mp3` - Celebratory sound on word completion (1-2s, uplifting melody/fanfare)

**Word Rain Mode:**
- `wordrain-correct.mp3` - Sharp, satisfying click on correct character (50ms, mechanical click)
- `wordrain-wrong.mp3` - Error buzz on incorrect character (100ms, low buzz)
- `wordrain-complete.mp3` - Quick "pop" or "swoosh" on word completion (200ms, satisfying pop)
- `game-over.mp3` - Game over sound (1s, descending tone or "game over" voice)

### 8.2 Sound Implementation

**Web Audio API Setup:**
```typescript
class SoundManager {
  private context: AudioContext;
  private buffers: Map<string, AudioBuffer> = new Map();
  private isMuted: boolean = false;

  constructor() {
    this.context = new (window.AudioContext || (window as any).webkitAudioContext)();
  }

  async loadSound(name: string, url: string): Promise<void> {
    const response = await fetch(url);
    const arrayBuffer = await response.arrayBuffer();
    const audioBuffer = await this.context.decodeAudioData(arrayBuffer);
    this.buffers.set(name, audioBuffer);
  }

  play(name: string, volume: number = 1.0): void {
    if (this.isMuted) return;

    const buffer = this.buffers.get(name);
    if (!buffer) {
      console.warn(`Sound '${name}' not loaded`);
      return;
    }

    const source = this.context.createBufferSource();
    source.buffer = buffer;

    const gainNode = this.context.createGain();
    gainNode.gain.value = volume;

    source.connect(gainNode);
    gainNode.connect(this.context.destination);

    source.start(0);
  }

  setMuted(muted: boolean): void {
    this.isMuted = muted;
  }
}
```

**Sound Trigger Points:**
- Kids Mode: Play sound immediately on keypress validation
- Word Rain: Play sound immediately on keypress validation
- Ensure sounds are loaded before gameplay starts (preload during mode selection)

### 8.3 Sound File Requirements

**Format:** MP3 (widely supported, small file size)

**Quality:**
- Sample Rate: 44.1 kHz
- Bit Rate: 128 kbps (sufficient for game effects)
- Channels: Mono (smaller file size, no stereo needed)

**File Size Targets:**
- Correct/Wrong sounds: < 5 KB each
- Complete sounds: < 20 KB each
- Game over sound: < 30 KB

**Volume Levels:**
- Normalize all sounds to consistent perceived loudness
- Kids Mode sounds: Softer, gentler (60-70% max volume)
- Word Rain sounds: Sharper, more pronounced (80-90% max volume)

---

## 9. Performance Optimization Strategies

### 9.1 Animation Optimization

**Use GPU-Accelerated Properties:**
```css
/* ✅ GOOD - GPU accelerated */
.falling-word {
  transform: translate3d(var(--x), var(--y), 0);
  will-change: transform;
}

/* ❌ BAD - Triggers layout */
.falling-word {
  top: var(--y);
  left: var(--x);
}
```

**Batch DOM Updates:**
```typescript
// ✅ GOOD - Batch updates using refs
function updateWordPositions(words: FallingWord[]) {
  requestAnimationFrame(() => {
    words.forEach(word => {
      const element = wordRefs.current[word.id];
      if (element) {
        element.style.transform = `translate3d(${word.x}px, ${word.y}px, 0)`;
      }
    });
  });
}

// ❌ BAD - Multiple state updates causing re-renders
words.forEach(word => {
  setWords(prev => prev.map(w =>
    w.id === word.id ? { ...w, y: w.y + speed } : w
  ));
});
```

**Delta Time Normalization:**
```typescript
// Consistent speed regardless of frame rate
const newY = oldY + (fallSpeed * deltaTime / 1000);

// Handles variable refresh rates (60Hz, 120Hz, 144Hz)
// If deltaTime = 16.67ms (60 FPS): moves 20px * 16.67 / 1000 = 0.33px
// If deltaTime = 8.33ms (120 FPS): moves 20px * 8.33 / 1000 = 0.17px
// Result: Same speed (20px/second) on both displays
```

### 9.2 Component Optimization

**Memoize Expensive Components:**
```typescript
const FallingWord = React.memo(({ word, isTarget }: FallingWordProps) => {
  // Component only re-renders if word or isTarget changes
  return (
    <div className={`falling-word ${isTarget ? 'target' : ''}`}>
      {word.text.split('').map((char, i) => (
        <CharacterSpan
          key={i}
          char={char}
          isComplete={i < word.progress}
        />
      ))}
    </div>
  );
});

const CharacterSpan = React.memo(({ char, isComplete }: CharacterSpanProps) => {
  return (
    <span className={isComplete ? 'complete' : ''}>
      {char}
    </span>
  );
});
```

**Use useCallback for Stable Callbacks:**
```typescript
const handleKeyPress = useCallback((event: KeyboardEvent) => {
  // Stable reference across re-renders
  // Prevents child component re-renders
  dispatch({ type: 'KEY_PRESSED', key: event.key });
}, [dispatch]);
```

**Lazy Load Non-Critical Assets:**
```typescript
// Load sounds only when entering a mode
useEffect(() => {
  if (currentMode === 'kids') {
    soundManager.loadSound('kids-correct', '/sounds/kids-correct.mp3');
    soundManager.loadSound('kids-wrong', '/sounds/kids-wrong.mp3');
    soundManager.loadSound('kids-complete', '/sounds/kids-complete.mp3');
  }
}, [currentMode]);
```

### 9.3 Memory Management

**Clean Up Animation Frames:**
```typescript
useEffect(() => {
  const frameId = requestAnimationFrame(gameLoop);

  return () => {
    cancelAnimationFrame(frameId); // CRITICAL: Prevent memory leaks
  };
}, [gameLoop]);
```

**Limit Active Words (Word Rain):**
```typescript
// Maximum 10 words on screen simultaneously
const MAX_WORDS = 10;

function spawnWord() {
  if (state.words.length >= MAX_WORDS) {
    // Don't spawn new word if at limit
    return;
  }
  // ... spawn logic
}
```

**Avoid Memory Leaks in Event Listeners:**
```typescript
useEffect(() => {
  const handleKeyDown = (e: KeyboardEvent) => {
    handleKeyPress(e);
  };

  window.addEventListener('keydown', handleKeyDown);

  return () => {
    window.removeEventListener('keydown', handleKeyDown); // Clean up
  };
}, [handleKeyPress]);
```

### 9.4 Bundle Optimization

**Vite Configuration:**
```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true, // Remove console.log in production
      },
    },
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom'],
        },
      },
    },
  },
});
```

**Asset Optimization:**
- Compress images (WebP format, < 50 KB each)
- Compress audio files (MP3, 128 kbps)
- Use SVG for icons (scalable, small file size)

---

## 10. Testing Strategy

### 10.1 Unit Tests

**Test Framework:** Vitest (fast, Vite-native test runner)

**Game Logic Tests (Kids Mode):**

```typescript
describe('Kids Mode Reducer', () => {
  it('should advance to next character on correct input', () => {
    const initialState = {
      currentWord: { id: '1', text: 'cat' },
      currentCharIndex: 0,
      // ... other state
    };

    const action = { type: 'CORRECT_CHAR', charIndex: 0 };
    const newState = kidsReducer(initialState, action);

    expect(newState.currentCharIndex).toBe(1);
  });

  it('should NOT advance on incorrect input', () => {
    const initialState = {
      currentWord: { id: '1', text: 'cat' },
      currentCharIndex: 0,
    };

    const action = { type: 'INCORRECT_CHAR' };
    const newState = kidsReducer(initialState, action);

    expect(newState.currentCharIndex).toBe(0); // Still on same character
  });

  it('should trigger celebration on word completion', () => {
    const initialState = {
      currentWord: { id: '1', text: 'cat' },
      currentCharIndex: 2, // Last character
      isShowingCelebration: false,
    };

    const action = { type: 'WORD_COMPLETED', message: 'Great job!' };
    const newState = kidsReducer(initialState, action);

    expect(newState.isShowingCelebration).toBe(true);
    expect(newState.celebrationMessage).toBe('Great job!');
  });
});
```

**Game Logic Tests (Word Rain Mode):**

```typescript
describe('Word Rain Reducer', () => {
  it('should spawn new word at top of screen', () => {
    const initialState = { words: [], /* ... */ };
    const newWord = { id: '1', text: 'test', x: 100, y: 0, speed: 20, progress: 0 };

    const action = { type: 'SPAWN_WORD', word: newWord };
    const newState = wordRainReducer(initialState, action);

    expect(newState.words).toHaveLength(1);
    expect(newState.words[0].y).toBe(0); // At top
  });

  it('should move words down based on delta time', () => {
    const initialState = {
      words: [{ id: '1', y: 100, speed: 20 }],
      // ...
    };

    // 1 second delta (1000ms)
    const action = { type: 'UPDATE_POSITIONS', deltaTime: 1000 };
    const newState = wordRainReducer(initialState, action);

    // Should move 20px (20 px/second * 1 second)
    expect(newState.words[0].y).toBe(120);
  });

  it('should reset word progress on incorrect character', () => {
    const initialState = {
      words: [{ id: '1', text: 'test', progress: 2 }],
    };

    const action = { type: 'INCORRECT_CHAR', wordId: '1' };
    const newState = wordRainReducer(initialState, action);

    expect(newState.words[0].progress).toBe(0); // Reset to start
  });

  it('should increase difficulty on word completion', () => {
    const initialState = {
      difficulty: { spawnInterval: 2000, fallSpeed: 20 },
      words: [{ id: '1', text: 'test', progress: 3 }],
    };

    const action = { type: 'COMPLETE_WORD', wordId: '1' };
    const newState = wordRainReducer(initialState, action);

    expect(newState.difficulty.spawnInterval).toBe(1840); // 2000 * 0.92
    expect(newState.difficulty.fallSpeed).toBe(20.6); // 20 * 1.03
  });

  it('should detect game over when word reaches bottom', () => {
    const initialState = {
      words: [{ id: '1', y: 700 }], // Near bottom (screen height = 720)
      isGameOver: false,
    };

    const action = { type: 'GAME_OVER' };
    const newState = wordRainReducer(initialState, action);

    expect(newState.isGameOver).toBe(true);
  });
});
```

**Utility Function Tests:**

```typescript
describe('Word Selection', () => {
  it('should not repeat words from recent history', () => {
    const recentWords = ['cat', 'dog', 'sun'];
    const nextWord = getNextWord(recentWords);

    expect(recentWords).not.toContain(nextWord);
  });

  it('should select random word from list', () => {
    const words = ['apple', 'banana', 'cherry'];
    const selected = getRandomWord(words);

    expect(words).toContain(selected);
  });
});

describe('Difficulty Calculation', () => {
  it('should increase difficulty correctly', () => {
    const current = { spawnInterval: 2000, fallSpeed: 20 };
    const next = calculateNextDifficulty(current);

    expect(next.spawnInterval).toBe(1840); // 2000 * 0.92
    expect(next.fallSpeed).toBe(20.6); // 20 * 1.03
  });

  it('should enforce minimum spawn interval', () => {
    const current = { spawnInterval: 850, fallSpeed: 20 }; // Below min
    const next = calculateNextDifficulty(current);

    expect(next.spawnInterval).toBe(800); // Clamped to minimum
  });

  it('should enforce maximum fall speed', () => {
    const current = { spawnInterval: 1000, fallSpeed: 78 }; // Near max
    const next = calculateNextDifficulty(current);

    expect(next.fallSpeed).toBeLessThanOrEqual(80); // Clamped to maximum
  });
});
```

### 10.2 Component Tests

**Test Framework:** React Testing Library + Vitest

**Kids Mode Component Tests:**

```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { KidsMode } from './KidsMode';

describe('KidsMode Component', () => {
  it('should render current word', () => {
    render(<KidsMode />);
    const word = screen.getByTestId('current-word');
    expect(word).toBeInTheDocument();
  });

  it('should highlight current character', () => {
    render(<KidsMode />);
    const currentChar = screen.getByTestId('char-0'); // First character
    expect(currentChar).toHaveClass('current');
  });

  it('should advance on correct key press', () => {
    render(<KidsMode />);
    const currentChar = screen.getByTestId('char-0');
    const expectedChar = currentChar.textContent;

    fireEvent.keyDown(window, { key: expectedChar });

    const nextChar = screen.getByTestId('char-1');
    expect(nextChar).toHaveClass('current'); // Moved to next character
  });

  it('should show celebration on word completion', async () => {
    render(<KidsMode />);

    // Type entire word
    const word = screen.getByTestId('current-word').textContent;
    word.split('').forEach(char => {
      fireEvent.keyDown(window, { key: char });
    });

    const celebration = await screen.findByTestId('celebration-effect');
    expect(celebration).toBeInTheDocument();
  });
});
```

**Word Rain Component Tests:**

```typescript
describe('WordRainMode Component', () => {
  it('should spawn words at intervals', async () => {
    render(<WordRainMode />);

    // Wait for first word to spawn
    await screen.findByTestId('falling-word-0');

    // Wait for second word (after spawn interval)
    await screen.findByTestId('falling-word-1', {}, { timeout: 3000 });

    expect(screen.getAllByTestId(/falling-word-/).length).toBeGreaterThan(1);
  });

  it('should identify lowest word as target', () => {
    const words = [
      { id: '1', y: 100 },
      { id: '2', y: 200 }, // Lowest
      { id: '3', y: 50 },
    ];

    render(<WordRainMode initialWords={words} />);

    const targetWord = screen.getByTestId('falling-word-2');
    expect(targetWord).toHaveClass('target');
  });

  it('should trigger game over when word reaches bottom', async () => {
    render(<WordRainMode />);

    // Wait for word to fall to bottom (simulated or mocked)
    const gameOverScreen = await screen.findByTestId('game-over-screen', {}, { timeout: 5000 });

    expect(gameOverScreen).toBeInTheDocument();
  });
});
```

### 10.3 E2E Tests

**Test Framework:** Playwright

**Kids Mode E2E Test:**

```typescript
import { test, expect } from '@playwright/test';

test('Kids Mode: Complete word successfully', async ({ page }) => {
  await page.goto('http://localhost:5173');

  // Select Kids Mode
  await page.click('text=Kids Mode');

  // Get current word
  const wordElement = page.locator('[data-testid="current-word"]');
  const word = await wordElement.textContent();

  // Type each character
  for (const char of word) {
    await page.keyboard.press(char);
  }

  // Expect celebration to appear
  await expect(page.locator('[data-testid="celebration-effect"]')).toBeVisible();

  // Expect next word to appear
  await expect(wordElement).not.toHaveText(word);
});

test('Kids Mode: Handle incorrect input gracefully', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.click('text=Kids Mode');

  // Press wrong key
  await page.keyboard.press('Z');

  // Expect error animation but no reset
  const currentChar = page.locator('[data-testid="char-0"]');
  await expect(currentChar).toHaveClass(/error/);

  // Still on same character
  await expect(currentChar).toHaveClass('current');
});
```

**Word Rain Mode E2E Test:**

```typescript
test('Word Rain: Complete word and increase difficulty', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.click('text=Word Rain Mode');

  // Wait for first word to spawn
  const firstWord = page.locator('[data-testid^="falling-word-"]').first();
  await firstWord.waitFor();

  // Get word text
  const word = await firstWord.textContent();

  // Type word correctly
  for (const char of word) {
    await page.keyboard.press(char);
  }

  // Expect word to be removed
  await expect(firstWord).not.toBeVisible();

  // Expect score to increase
  const scoreElement = page.locator('[data-testid="score"]');
  const score = parseInt(await scoreElement.textContent());
  expect(score).toBeGreaterThan(0);
});

test('Word Rain: Game over when word reaches bottom', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.click('text=Word Rain Mode');

  // Wait for a word to fall to bottom (don't type anything)
  await page.waitForTimeout(10000); // Wait long enough for word to fall

  // Expect game over screen
  await expect(page.locator('[data-testid="game-over-screen"]')).toBeVisible();
});

test('Word Rain: Reset progress on incorrect character', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.click('text=Word Rain Mode');

  const firstWord = page.locator('[data-testid^="falling-word-"]').first();
  const word = await firstWord.textContent();

  // Type first character correctly
  await page.keyboard.press(word[0]);

  // Verify progress (first char should be green)
  const firstChar = firstWord.locator('[data-testid="char-0"]');
  await expect(firstChar).toHaveClass(/complete/);

  // Type wrong character
  await page.keyboard.press('Z');

  // Expect progress to reset (first char no longer green)
  await expect(firstChar).not.toHaveClass(/complete/);
});
```

### 10.4 Performance Tests

**Animation Performance Test:**

```typescript
test('Word Rain maintains 60 FPS with 10 falling words', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.click('text=Word Rain Mode');

  // Measure FPS using browser performance API
  const fps = await page.evaluate(() => {
    return new Promise<number>((resolve) => {
      let frameCount = 0;
      let lastTime = performance.now();

      function countFrames() {
        frameCount++;
        const currentTime = performance.now();

        if (currentTime - lastTime >= 1000) {
          resolve(frameCount);
        } else {
          requestAnimationFrame(countFrames);
        }
      }

      requestAnimationFrame(countFrames);
    });
  });

  expect(fps).toBeGreaterThanOrEqual(55); // Allow 5 frame drop tolerance
});
```

**Input Latency Test:**

```typescript
test('Keyboard input latency < 50ms', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.click('text=Kids Mode');

  const latency = await page.evaluate(() => {
    return new Promise<number>((resolve) => {
      const startTime = performance.now();

      document.addEventListener('keydown', () => {
        const endTime = performance.now();
        resolve(endTime - startTime);
      }, { once: true });

      // Simulate keypress
      const event = new KeyboardEvent('keydown', { key: 'a' });
      document.dispatchEvent(event);
    });
  });

  expect(latency).toBeLessThan(50);
});
```

### 10.5 Accessibility Tests

**Keyboard Navigation Test:**

```typescript
test('All interactive elements accessible via Tab key', async ({ page }) => {
  await page.goto('http://localhost:5173');

  // Tab through all interactive elements
  await page.keyboard.press('Tab'); // Focus on first mode
  await page.keyboard.press('Tab'); // Focus on second mode
  await page.keyboard.press('Tab'); // Focus on settings

  // Verify focus is visible
  const focusedElement = page.locator(':focus');
  await expect(focusedElement).toBeVisible();

  // Verify outline or focus indicator exists
  const outline = await focusedElement.evaluate(el =>
    window.getComputedStyle(el).outline
  );
  expect(outline).not.toBe('none');
});
```

**Screen Reader Test (Manual):**
- Mode selection buttons have descriptive labels
- Game state changes are announced (word completed, game over)
- Score updates are announced in Word Rain mode
- Focus management is logical and predictable

---

## 11. Acceptance Criteria

**AC-1:** GIVEN a user launches the application WHEN the app loads THEN they see a mode selection screen with Kids Mode and Word Rain Mode options

**AC-2:** GIVEN a user selects Kids Mode WHEN a word appears THEN the word is displayed in large, child-friendly typography with the first character highlighted

**AC-3:** GIVEN a user in Kids Mode types the correct character WHEN they press the key THEN the next character is highlighted and progress advances

**AC-4:** GIVEN a user in Kids Mode types an incorrect character WHEN they press the wrong key THEN the current character blinks red but progress is NOT reset

**AC-5:** GIVEN a user in Kids Mode completes a word WHEN the last character is typed correctly THEN a celebration effect appears with an encouraging message and sound

**AC-6:** GIVEN a user in Kids Mode completes the celebration WHEN the animation finishes THEN a new word appears automatically

**AC-7:** GIVEN a user selects Word Rain Mode WHEN the game starts THEN words begin spawning at the top of the screen and falling toward the bottom

**AC-8:** GIVEN multiple words are falling in Word Rain Mode WHEN the user begins typing THEN only the lowest word (closest to bottom) accepts input and is highlighted

**AC-9:** GIVEN a user in Word Rain Mode types a character correctly WHEN they press the key THEN that character turns green on the falling word

**AC-10:** GIVEN a user in Word Rain Mode types an incorrect character WHEN they press the wrong key THEN all progress on that word is reset and the word continues falling

**AC-11:** GIVEN a user in Word Rain Mode completes a word WHEN the last character is typed correctly THEN the word disappears, score increases, and difficulty increases

**AC-12:** GIVEN a user in Word Rain Mode has not completed a word WHEN the word reaches the bottom of the screen THEN the game ends and the game over screen appears

**AC-13:** GIVEN a user completes multiple words in Word Rain Mode WHEN difficulty increases THEN words spawn faster (shorter intervals) and fall faster (higher speed)

**AC-14:** GIVEN a user finishes a Word Rain game WHEN the game over screen appears THEN their final score and high score are displayed with restart options

**AC-15:** GIVEN a user toggles the sound setting WHEN they click the mute icon or press "M" THEN sounds are muted/unmuted and the preference is saved to localStorage

**AC-16:** GIVEN a user toggles the theme setting WHEN they click the theme icon or press "T" THEN the visual theme switches between dark and light and the preference is saved

**AC-17:** GIVEN a user plays either mode WHEN animations occur (falling words, character feedback) THEN animations run at 60 FPS with no perceptible lag or stutter

**AC-18:** GIVEN a user types in either mode WHEN they press a key THEN visual feedback appears within 50ms (immediately perceptible as instant)

**AC-19:** GIVEN a user navigates the application WHEN they use only the keyboard (Tab, Enter, Escape) THEN all features are accessible without requiring a mouse

**AC-20:** GIVEN a user refreshes the page WHEN the app reloads THEN their theme preference, sound preference, and high score are restored from localStorage

---

## 12. Assumptions & Dependencies

### 12.1 Assumptions

- Users have a functioning keyboard for input (no touch typing support)
- Users have a modern browser with JavaScript enabled
- Users have a screen width of at least 768px (tablet or desktop)
- Users have audio output capability (though sounds can be muted)
- Users have basic typing familiarity (know where keys are located)
- Kids Mode users have adult supervision for initial setup/explanation
- localStorage is available for preferences (graceful degradation if not)

### 12.2 Dependencies

**External Libraries:**
- React 18+ (UI framework)
- React DOM 18+ (React renderer)
- TypeScript 5+ (type safety)
- Vite 5+ (build tool)
- Tailwind CSS 3+ (styling, optional - could use CSS Modules)

**Development Dependencies:**
- Vitest (unit/component testing)
- React Testing Library (component testing utilities)
- Playwright (E2E testing)
- ESLint (code linting)
- Prettier (code formatting)

**Browser APIs:**
- Web Audio API (sound effects)
- requestAnimationFrame (smooth animations)
- localStorage (preference persistence)
- KeyboardEvent API (keyboard input)
- matchMedia (system theme preference detection)

**Assets Required:**
- Sound effect files (7 MP3 files, total < 100 KB)
- Optional: Celebration animation images/sprites (if not CSS-based)
- Favicon and app icons

### 12.3 Risks & Mitigation

**Risk 1: Performance issues on low-end devices**
- Impact: Dropped frames, laggy animations
- Mitigation: Target 60 FPS but degrade gracefully to 30 FPS if needed; limit max simultaneous words to 10; use GPU-accelerated CSS properties

**Risk 2: Browser audio context issues**
- Impact: Sounds don't play or require user interaction to enable
- Mitigation: Prompt user to click "Start" button before gameplay (enables audio context); provide clear mute toggle if sounds are problematic

**Risk 3: Keyboard layout differences**
- Impact: Non-QWERTY keyboards may have unexpected behavior
- Mitigation: Use KeyboardEvent.key (not keyCode) which provides character value regardless of layout; test with international keyboards

**Risk 4: localStorage quota exceeded**
- Impact: Preferences cannot be saved
- Mitigation: Graceful fallback to in-memory state; localStorage usage is minimal (<1 KB), unlikely to exceed quota

**Risk 5: Difficulty progression too fast/slow**
- Impact: Game becomes frustrating or boring
- Mitigation: Allow difficulty parameters to be easily tuned via constants; gather user feedback and adjust formulas in updates

**Risk 6: Word lists too easy/hard**
- Impact: Kids Mode too difficult for 5-year-olds; Word Rain too easy for advanced users
- Mitigation: Curate word lists carefully; test with target age groups; allow for future customization or difficulty presets

---

## 13. Implementation Phases

### 13.1 Phase 1: Foundation (Days 1-2)

**Goals:**
- Project setup with Vite, React, TypeScript, Tailwind
- Basic routing between modes
- Global state management (theme, sound)
- localStorage integration

**Deliverables:**
- Vite project configured
- Mode selection screen (basic UI)
- Theme toggle working
- Sound toggle working (UI only, no sounds yet)

### 13.2 Phase 2: Kids Mode (Days 3-4)

**Goals:**
- Kids Mode gameplay implementation
- Word selection and display
- Forgiving input validation
- Character highlighting
- Celebration effects

**Deliverables:**
- Fully functional Kids Mode
- 50+ word list for kids
- Red blink error animation
- Celebration effect (confetti or stars)
- Sound integration (placeholder sounds if needed)

### 13.3 Phase 3: Word Rain Mode (Days 5-7)

**Goals:**
- Word Rain gameplay implementation
- Word spawning and falling animation
- Target word identification
- Strict input validation
- Difficulty progression
- Game over detection

**Deliverables:**
- Fully functional Word Rain Mode
- 100+ word list for advanced users
- Smooth 60 FPS falling animation
- Score tracking and high score
- Difficulty increase formula working

### 13.4 Phase 4: Polish & Performance (Days 8-9)

**Goals:**
- Sound effects integration (real sounds)
- Animation refinement
- Performance optimization (60 FPS target)
- Visual polish (colors, spacing, typography)
- Responsive adjustments

**Deliverables:**
- All sound effects implemented
- Animations smooth and satisfying
- Performance tested and optimized
- UI polished and visually appealing

### 13.5 Phase 5: Testing & Accessibility (Day 10)

**Goals:**
- Unit tests for game logic
- Component tests for UI
- E2E tests for full gameplay
- Accessibility audit and fixes

**Deliverables:**
- 80%+ test coverage for game logic
- Key E2E scenarios covered
- Keyboard navigation working perfectly
- Focus indicators visible
- WCAG AA contrast met

### 13.6 Phase 6: Deployment (Day 11)

**Goals:**
- Production build optimization
- Deployment to static host (Vercel, Netlify, Cloudflare Pages)
- Final testing in production environment

**Deliverables:**
- Production-ready build
- Deployed application with public URL
- Performance verified in production

---

## 14. Technical Stack Summary

| Category | Technology | Version | Rationale |
|----------|-----------|---------|-----------|
| **UI Framework** | React | 18+ | Industry standard, excellent ecosystem, hooks for state management |
| **Language** | TypeScript | 5+ | Type safety, better developer experience, catches bugs at compile time |
| **Build Tool** | Vite | 5+ | Fast dev server, modern build optimizations, TypeScript support |
| **Styling** | Tailwind CSS | 3+ | Rapid development, utility-first, built-in design system, PurgeCSS |
| **State Management** | React useReducer + Context | Built-in | Sufficient for app complexity, no external dependency needed |
| **Animation** | CSS + requestAnimationFrame | Native | GPU-accelerated, 60 FPS target, no external library needed |
| **Sound** | Web Audio API | Native | Low latency, precise control, better than HTML5 audio for games |
| **Testing (Unit)** | Vitest | Latest | Fast, Vite-native, compatible with Jest API |
| **Testing (Component)** | React Testing Library | Latest | User-centric testing, best practices for React |
| **Testing (E2E)** | Playwright | Latest | Cross-browser, reliable, modern E2E testing |
| **Linting** | ESLint | Latest | Code quality, catch errors early |
| **Formatting** | Prettier | Latest | Consistent code style |

---

## 15. File Structure

```
type-game/
├── public/
│   ├── sounds/
│   │   ├── kids-correct.mp3
│   │   ├── kids-wrong.mp3
│   │   ├── kids-complete.mp3
│   │   ├── wordrain-correct.mp3
│   │   ├── wordrain-wrong.mp3
│   │   ├── wordrain-complete.mp3
│   │   └── game-over.mp3
│   └── favicon.ico
│
├── src/
│   ├── components/
│   │   ├── App.tsx
│   │   ├── ModeSelection.tsx
│   │   ├── SettingsPanel.tsx
│   │   ├── ThemeToggle.tsx
│   │   ├── SoundToggle.tsx
│   │   │
│   │   ├── KidsMode/
│   │   │   ├── KidsMode.tsx
│   │   │   ├── WordDisplay.tsx
│   │   │   ├── CharacterSpan.tsx
│   │   │   ├── CelebrationEffect.tsx
│   │   │   └── StatsDisplay.tsx
│   │   │
│   │   └── WordRainMode/
│   │       ├── WordRainMode.tsx
│   │       ├── GameHeader.tsx
│   │       ├── WordRainContainer.tsx
│   │       ├── FallingWord.tsx
│   │       ├── CharacterSpan.tsx
│   │       └── GameOverScreen.tsx
│   │
│   ├── hooks/
│   │   ├── useGameLoop.ts
│   │   ├── useKeyPress.ts
│   │   ├── useLocalStorage.ts
│   │   └── useSoundManager.ts
│   │
│   ├── reducers/
│   │   ├── appReducer.ts
│   │   ├── kidsReducer.ts
│   │   └── wordRainReducer.ts
│   │
│   ├── contexts/
│   │   └── AppContext.tsx
│   │
│   ├── utils/
│   │   ├── wordLists.ts (KIDS_WORDS, WORDRAIN_WORDS)
│   │   ├── wordSelection.ts (getNextWord, getRandomWord)
│   │   ├── difficulty.ts (calculateNextDifficulty)
│   │   └── storage.ts (saveSettings, loadSettings)
│   │
│   ├── services/
│   │   └── SoundManager.ts
│   │
│   ├── types/
│   │   ├── app.types.ts
│   │   ├── kids.types.ts
│   │   └── wordrain.types.ts
│   │
│   ├── styles/
│   │   └── globals.css (Tailwind imports, custom animations)
│   │
│   ├── main.tsx (App entry point)
│   └── vite-env.d.ts
│
├── tests/
│   ├── unit/
│   │   ├── reducers/
│   │   │   ├── kidsReducer.test.ts
│   │   │   └── wordRainReducer.test.ts
│   │   └── utils/
│   │       ├── wordSelection.test.ts
│   │       └── difficulty.test.ts
│   │
│   ├── component/
│   │   ├── KidsMode.test.tsx
│   │   └── WordRainMode.test.tsx
│   │
│   └── e2e/
│       ├── kids-mode.spec.ts
│       └── wordrain-mode.spec.ts
│
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── .eslintrc.json
├── .prettierrc
└── README.md
```

---

## 16. Configuration Files

### 16.1 package.json

```json
{
  "name": "type-game",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:e2e": "playwright test",
    "lint": "eslint . --ext ts,tsx",
    "format": "prettier --write \"src/**/*.{ts,tsx,css}\""
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@playwright/test": "^1.40.0",
    "@testing-library/react": "^14.1.0",
    "@testing-library/user-event": "^14.5.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@typescript-eslint/eslint-plugin": "^6.13.0",
    "@typescript-eslint/parser": "^6.13.0",
    "@vitejs/plugin-react": "^4.2.0",
    "autoprefixer": "^10.4.16",
    "eslint": "^8.54.0",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.4",
    "postcss": "^8.4.32",
    "prettier": "^3.1.0",
    "tailwindcss": "^3.3.6",
    "typescript": "^5.3.0",
    "vite": "^5.0.0",
    "vitest": "^1.0.0"
  }
}
```

### 16.2 tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,

    /* Path aliases */
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### 16.3 vite.config.ts

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  build: {
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
      },
    },
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom'],
        },
      },
    },
  },
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
});
```

### 16.4 tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        // Kids Mode Light Theme
        'kids-bg-light': '#FFF8E7',
        'kids-container-light': '#FFFFFF',
        'kids-current-light': '#FFD700',
        'kids-complete-light': '#90EE90',
        'kids-error-light': '#FF6B6B',
        'kids-text-light': '#2C3E50',

        // Kids Mode Dark Theme
        'kids-bg-dark': '#2C3E50',
        'kids-container-dark': '#34495E',
        'kids-current-dark': '#F39C12',
        'kids-complete-dark': '#2ECC71',
        'kids-error-dark': '#E74C3C',
        'kids-text-dark': '#ECF0F1',

        // Word Rain Light Theme
        'wordrain-bg-light': '#F8F9FA',
        'wordrain-container-light': '#FFFFFF',
        'wordrain-target-light': '#007BFF',
        'wordrain-complete-light': '#28A745',
        'wordrain-error-light': '#DC3545',
        'wordrain-text-light': '#212529',

        // Word Rain Dark Theme
        'wordrain-bg-dark': '#1A1A2E',
        'wordrain-container-dark': '#0F3460',
        'wordrain-target-dark': '#16213E',
        'wordrain-complete-dark': '#00FF41',
        'wordrain-error-dark': '#FF0040',
        'wordrain-text-dark': '#E2E2E2',
      },
      fontFamily: {
        'kids': ['"Comic Sans MS"', '"Poppins"', 'sans-serif'],
        'wordrain': ['"Fira Code"', '"Monaco"', 'monospace'],
      },
      animation: {
        'error-blink': 'errorBlink 300ms ease-in-out',
        'char-complete': 'charComplete 200ms ease-out',
        'shake': 'shake 300ms ease-in-out',
      },
      keyframes: {
        errorBlink: {
          '0%, 100%': { transform: 'scale(1)' },
          '50%': { transform: 'scale(1.15)' },
        },
        charComplete: {
          '0%': { transform: 'scale(1)' },
          '50%': { transform: 'scale(1.2)' },
          '100%': { transform: 'scale(1)' },
        },
        shake: {
          '0%, 100%': { transform: 'translateX(0)' },
          '25%': { transform: 'translateX(-10px)' },
          '75%': { transform: 'translateX(10px)' },
        },
      },
    },
  },
  plugins: [],
}
```

---

## 17. Appendix

### 17.1 Research References

**React Performance:**
- [Performant Game Loops in JavaScript](https://www.aleksandrhovhannisyan.com/blog/javascript-game-loop/)
- [Window: requestAnimationFrame() method - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- [Supercharge Your Web Animations: Optimize requestAnimationFrame Like a Pro](https://dev.to/josephciullo/supercharge-your-web-animations-optimize-requestanimationframe-like-a-pro-22i5)

**React State Management:**
- [React.dev - useReducer Hook](https://react.dev/reference/react/useReducer)
- [React.dev - Managing State](https://react.dev/learn/managing-state)

**Web Audio API:**
- [MDN Web Audio API Guide](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

### 17.2 Glossary

- **Delta Time:** Time elapsed between animation frames, used to normalize movement speed across different frame rates
- **FPS (Frames Per Second):** Number of animation frames rendered per second; 60 FPS is standard for smooth animations
- **GPU Acceleration:** Using graphics processing unit for rendering, achieved via CSS transforms and opacity
- **Layout Thrashing:** Performance issue caused by alternating DOM reads and writes, forcing browser to recalculate layout repeatedly
- **requestAnimationFrame:** Browser API for scheduling animations synchronized with display refresh rate
- **useReducer:** React hook for managing complex state transitions via reducer function
- **Web Audio API:** Modern browser API for audio processing and synthesis with low latency
- **Forgiving Input:** Input validation that allows mistakes without penalties (Kids Mode)
- **Strict Input:** Input validation that resets progress on any mistake (Word Rain Mode)

### 17.3 Future Enhancements (Out of Scope)

- **User Accounts:** Authentication, user profiles, online high score leaderboards
- **Multiplayer:** Real-time competitive typing races between players
- **Mobile Support:** Touch-optimized UI for phones, on-screen keyboard support
- **Custom Word Lists:** User-uploaded word lists, themed word packs
- **Detailed Statistics:** WPM tracking, accuracy percentage, graphs of progress over time
- **Difficulty Presets:** Easy/Medium/Hard presets for Word Rain Mode
- **Pause Functionality:** Ability to pause Word Rain game mid-session
- **Achievements:** Unlockable badges for milestones (100 words, 50 WPM, etc.)
- **Background Music:** Optional background music tracks for each mode
- **Power-ups:** Special abilities in Word Rain (slow time, remove word, etc.)

---

**End of Technical Specification**
