# Type - Typing Game Implementation Plan

---

## Task Group 1: Project Foundation & Testing Infrastructure {#tg1-foundation}

### Overview {#tg1-overview}

Set up the project with React, TypeScript, Vite, and comprehensive testing infrastructure. **TDD requires a solid testing foundation before any feature code is written.** This includes Vitest for unit tests, React Testing Library for component tests, and Playwright for E2E tests.

### Codebase Context {#tg1-context}

New project - no existing codebase. Will create standard Vite + React + TypeScript structure:
- `src/` - Source code
- `src/components/` - React components
- `src/hooks/` - Custom hooks
- `src/reducers/` - State reducers
- `src/utils/` - Utility functions
- `src/data/` - Word lists, constants
- `src/types/` - TypeScript interfaces
- `tests/` - Test files (mirrors src structure)
- `e2e/` - Playwright E2E tests

### Rationale {#tg1-rationale}

TDD requires tests to be written BEFORE implementation. The testing infrastructure must be in place and validated before any game logic is written. This ensures:
- Tests can run immediately when written
- CI/CD pipeline catches regressions from day one
- Developers have confidence in test reliability

### Expected Outcome {#tg1-outcome}

- Vite project initialized with React 18 + TypeScript
- Vitest configured with coverage reporting (80%+ threshold)
- React Testing Library installed and configured
- Playwright installed for E2E testing
- Tailwind CSS configured for styling
- ESLint + Prettier configured
- All configuration tests pass (vitest runs, playwright runs)
- Empty test files in place for core modules

### Dependencies {#tg1-dependencies}

None - foundational task group

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "Vitest Unit Testing", "Playwright E2E"]

### Tasks

- [ ] Initialize Vite project with React + TypeScript template
- [ ] Install and configure Vitest with React Testing Library
    - Configure jsdom environment
    - Set coverage threshold to 80%
    - Create test setup file with custom matchers
- [ ] Install and configure Playwright for E2E tests
    - Configure chromium browser for tests
    - Create basic E2E test structure
- [ ] Install and configure Tailwind CSS
- [ ] Configure ESLint + Prettier with TypeScript rules
- [ ] Create project directory structure (src/components, src/hooks, etc.)
- [ ] Create TypeScript interfaces from spec at src/types/index.ts
    - See [Data Models in spec](spec.md#4-data-models)
- [ ] Verify test infrastructure works: `npm run test` passes with sample test
- [ ] Verify E2E infrastructure works: `npm run test:e2e` passes with sample test

---

## Task Group 2: Core Game Logic - Tests First {#tg2-core-logic}

### Overview {#tg2-overview}

**TDD RED PHASE:** Write comprehensive unit tests for all core game reducers, utilities, and word selection logic BEFORE implementing them. Tests will fail initially (red). Then implement the minimum code to make tests pass (green).

### Codebase Context {#tg2-context}

Project foundation from Task Group 1. Tests will be written in `tests/` directory mirroring `src/` structure:
- `tests/reducers/kidsReducer.test.ts`
- `tests/reducers/wordRainReducer.test.ts`
- `tests/reducers/appReducer.test.ts`
- `tests/utils/wordSelection.test.ts`
- `tests/utils/scoring.test.ts`
- `tests/utils/difficulty.test.ts`

### Rationale {#tg2-rationale}

Core game logic (reducers, utilities) is the foundation that all UI depends on. Writing tests first ensures:
- Clear specification of expected behavior
- All edge cases considered upfront
- Implementation is guided by test requirements
- Refactoring is safe with test coverage

### Expected Outcome {#tg2-outcome}

**Phase 1 (RED):** Complete test suites written, all failing:
- Kids reducer tests: START_GAME, CORRECT_CHAR, INCORRECT_CHAR, WORD_COMPLETED, NEXT_WORD, RESET_GAME
- Word Rain reducer tests: All action types, position updates, game over detection
- Word selection tests: Random selection, no immediate repeats, list exhaustion
- Scoring tests: Score calculation, high score updates
- Difficulty tests: Progression formula, limits enforcement

**Phase 2 (GREEN):** All tests passing with implemented code

### Dependencies {#tg2-dependencies}

- Task Group 1: Project Foundation must be complete

### Recommended Agent

test-automator

### Recommended Skills

- ["Vitest Unit Testing", "TDD Red Green Refactor", "React.js Development"]

### Tasks

- [ ] **[RED]** Write tests for Kids Mode reducer at tests/reducers/kidsReducer.test.ts
    - Test START_GAME initializes with word and resets indices
    - Test CORRECT_CHAR increments currentCharIndex
    - Test INCORRECT_CHAR does NOT reset progress (forgiving)
    - Test WORD_COMPLETED sets celebration state
    - Test NEXT_WORD loads new word and clears celebration
    - Test RESET_GAME returns to initial state
- [ ] **[RED]** Write tests for Word Rain reducer at tests/reducers/wordRainReducer.test.ts
    - Test START_GAME initializes empty words array and difficulty
    - Test SPAWN_WORD adds word to array
    - Test UPDATE_POSITIONS moves all words down by deltaTime × speed
    - Test CORRECT_CHAR increments word progress
    - Test INCORRECT_CHAR resets word progress to 0
    - Test COMPLETE_WORD removes word, increases score, adjusts difficulty
    - Test GAME_OVER sets isGameOver flag
    - Test currentTargetId always points to lowest word
- [ ] **[RED]** Write tests for App reducer at tests/reducers/appReducer.test.ts
    - Test SET_MODE changes currentMode
    - Test TOGGLE_THEME switches between dark/light
    - Test TOGGLE_MUTE toggles isMuted
    - Test UPDATE_HIGH_SCORE updates if new score is higher
- [ ] **[RED]** Write tests for word selection utility at tests/utils/wordSelection.test.ts
    - Test returns random word from list
    - Test does not return same word twice in sequence of 10
    - Test handles list exhaustion gracefully
    - Test Kids words are 3-6 characters
    - Test Word Rain words are 4-10+ characters
- [ ] **[RED]** Write tests for scoring utility at tests/utils/scoring.test.ts
    - Test score = (wordsCompleted × 10) + (charsTyped × 1)
    - Test high score only updates if new score is higher
- [ ] **[RED]** Write tests for difficulty progression at tests/utils/difficulty.test.ts
    - Test emit interval decreases by 8% per word
    - Test fall speed increases by 3% per word
    - Test emit interval never goes below 800ms
    - Test fall speed never exceeds 80 pixels/second
- [ ] **[GREEN]** Implement Kids reducer at src/reducers/kidsReducer.ts to pass tests
- [ ] **[GREEN]** Implement Word Rain reducer at src/reducers/wordRainReducer.ts to pass tests
- [ ] **[GREEN]** Implement App reducer at src/reducers/appReducer.ts to pass tests
- [ ] **[GREEN]** Implement word selection utility at src/utils/wordSelection.ts to pass tests
- [ ] **[GREEN]** Implement scoring utility at src/utils/scoring.ts to pass tests
- [ ] **[GREEN]** Implement difficulty utility at src/utils/difficulty.ts to pass tests
- [ ] Verify all tests pass: `npm run test` shows 100% pass rate

---

## Task Group 3: Kids Mode UI - Tests First {#tg3-kids-mode}

### Overview {#tg3-overview}

**TDD for React components:** Write component tests first, then implement Kids Mode UI. Tests verify rendering, user interactions, and state changes before the components exist.

### Codebase Context {#tg3-context}

Reducers and utilities from Task Group 2 are complete and tested. Component tests go in:
- `tests/components/KidsMode.test.tsx`
- `tests/components/WordDisplay.test.tsx`
- `tests/components/CelebrationEffect.test.tsx`
- `tests/components/CharacterSpan.test.tsx`

Components will be in:
- `src/components/KidsMode.tsx`
- `src/components/WordDisplay.tsx`
- `src/components/CelebrationEffect.tsx`
- `src/components/CharacterSpan.tsx`

### Rationale {#tg3-rationale}

Component tests ensure UI behaves correctly before implementation. Tests verify:
- Correct rendering of word and characters
- Keyboard input handling
- Visual feedback (correct char = green, incorrect = red blink)
- Celebration effect triggering
- Accessibility (keyboard navigation, focus management)

### Expected Outcome {#tg3-outcome}

**Phase 1 (RED):** Component tests written, failing
**Phase 2 (GREEN):** Components implemented, tests passing

Kids Mode working with:
- Large, child-friendly word display
- Character highlighting (current char indicated)
- Forgiving input (wrong key = red blink, no reset)
- Celebration on word completion (animation + message)
- Words completed counter
- Exit button to return to menu

### Dependencies {#tg3-dependencies}

- Task Group 1: Testing infrastructure
- Task Group 2: Core game logic (reducers, utilities)

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "Vitest Unit Testing", "Jest Unit Tests"]

### Tasks

- [ ] **[RED]** Write tests for WordDisplay component at tests/components/WordDisplay.test.tsx
    - Test renders word with correct number of CharacterSpan children
    - Test current character has highlight styling
    - Test completed characters have green styling
    - Test receives keyboard events and calls onKeyPress
- [ ] **[RED]** Write tests for CharacterSpan component at tests/components/CharacterSpan.test.tsx
    - Test renders character text
    - Test applies 'current' class when isCurrent=true
    - Test applies 'correct' class when isCorrect=true
    - Test applies 'error-blink' animation class when isError=true
- [ ] **[RED]** Write tests for CelebrationEffect component at tests/components/CelebrationEffect.test.tsx
    - Test renders celebration message
    - Test shows confetti/stars animation
    - Test calls onComplete after animation duration
- [ ] **[RED]** Write tests for KidsMode component at tests/components/KidsMode.test.tsx
    - Test renders WordDisplay with current word
    - Test correct keypress advances character
    - Test incorrect keypress triggers error blink (not reset)
    - Test word completion triggers celebration
    - Test celebration ends and next word appears
    - Test displays words completed count
    - Test exit button calls onExit prop
- [ ] **[GREEN]** Implement CharacterSpan component at src/components/CharacterSpan.tsx
- [ ] **[GREEN]** Implement WordDisplay component at src/components/WordDisplay.tsx
- [ ] **[GREEN]** Implement CelebrationEffect component at src/components/CelebrationEffect.tsx
- [ ] **[GREEN]** Implement KidsMode component at src/components/KidsMode.tsx
- [ ] Add Kids Mode CSS styles (large font, child-friendly colors)
- [ ] Add red blink animation CSS for error feedback
- [ ] Add celebration animation CSS (confetti, stars)
- [ ] Verify all component tests pass

---

## Task Group 4: Word Rain Mode UI - Tests First {#tg4-wordrain-mode}

### Overview {#tg4-overview}

**TDD for Word Rain components:** Write component and hook tests first, then implement the falling words game loop, UI, and game over screen.

### Codebase Context {#tg4-context}

Core reducers from Task Group 2 are complete. Component tests go in:
- `tests/components/WordRainMode.test.tsx`
- `tests/components/FallingWord.test.tsx`
- `tests/components/GameOverScreen.test.tsx`
- `tests/hooks/useGameLoop.test.ts`
- `tests/hooks/useWordSpawner.test.ts`

### Rationale {#tg4-rationale}

Word Rain Mode has complex animation logic (falling words, spawning, game loop). TDD ensures:
- Game loop updates positions correctly with delta time
- Word spawning follows difficulty settings
- Lowest word detection is accurate
- Game over triggers when word hits bottom
- Score and difficulty progression work correctly

### Expected Outcome {#tg4-outcome}

**Phase 1 (RED):** Tests for game loop, spawner, and components written
**Phase 2 (GREEN):** Implementation passes all tests

Word Rain Mode working with:
- Words falling from top to bottom (60 FPS smooth)
- Lowest word highlighted as target
- Correct chars turn green on falling word
- Wrong sequence resets word progress
- Game over when word hits bottom
- Score display during gameplay
- Difficulty increases (spawn faster, fall faster)
- Game over screen with score and options

### Dependencies {#tg4-dependencies}

- Task Group 1: Testing infrastructure
- Task Group 2: Core game logic (Word Rain reducer)

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "Vitest Unit Testing"]

### Tasks

- [ ] **[RED]** Write tests for useGameLoop hook at tests/hooks/useGameLoop.test.ts
    - Test calls update function on each animation frame
    - Test provides delta time in milliseconds
    - Test can be paused and resumed
    - Test cleans up on unmount
- [ ] **[RED]** Write tests for useWordSpawner hook at tests/hooks/useWordSpawner.test.ts
    - Test spawns word after interval elapses
    - Test spawn interval decreases as difficulty increases
    - Test spawned words have random X position within bounds
- [ ] **[RED]** Write tests for FallingWord component at tests/components/FallingWord.test.tsx
    - Test renders at correct X/Y position using CSS transform
    - Test applies 'target' class when isTarget=true
    - Test renders characters with correct progress highlighting
    - Test completed characters show green styling
- [ ] **[RED]** Write tests for GameOverScreen component at tests/components/GameOverScreen.test.tsx
    - Test displays final score
    - Test displays high score
    - Test Restart button calls onRestart
    - Test Menu button calls onMenu
- [ ] **[RED]** Write tests for WordRainMode component at tests/components/WordRainMode.test.tsx
    - Test renders falling words from state
    - Test lowest word is marked as target
    - Test correct keypress advances target word progress
    - Test incorrect keypress resets target word progress
    - Test word reaching bottom triggers game over
    - Test completed word is removed and score increases
    - Test displays current score
- [ ] **[GREEN]** Implement useGameLoop hook at src/hooks/useGameLoop.ts
    - Use requestAnimationFrame with delta time normalization
    - Reference [spec NFR-1](spec.md#31-performance) for 60 FPS requirement
- [ ] **[GREEN]** Implement useWordSpawner hook at src/hooks/useWordSpawner.ts
- [ ] **[GREEN]** Implement FallingWord component at src/components/FallingWord.tsx
    - Use CSS transform: translate3d for GPU acceleration
- [ ] **[GREEN]** Implement GameOverScreen component at src/components/GameOverScreen.tsx
- [ ] **[GREEN]** Implement WordRainMode component at src/components/WordRainMode.tsx
- [ ] Add Word Rain CSS styles (game container, falling animation)
- [ ] Add target word highlight CSS (border, glow effect)
- [ ] Add character progress green styling
- [ ] Verify all component and hook tests pass

---

## Task Group 5: Sound System - Tests First {#tg5-sound}

### Overview {#tg5-overview}

**TDD for sound system:** Write tests for sound manager and hook, then implement Web Audio API-based sound effects with mute/unmute functionality.

### Codebase Context {#tg5-context}

Tests will be in:
- `tests/hooks/useSound.test.ts`
- `tests/utils/soundManager.test.ts`

Implementation will be in:
- `src/hooks/useSound.ts`
- `src/utils/soundManager.ts`
- `public/sounds/` - Sound effect files

### Rationale {#tg5-rationale}

Sound effects enhance game feel but must be tested to ensure:
- Correct sounds play for correct events
- Mute setting is respected
- Web Audio API is used correctly
- No errors on unsupported browsers

### Expected Outcome {#tg5-outcome}

Sound effects working for:
- Kids Mode: Key correct, key incorrect, word complete celebration
- Word Rain: Key correct, key incorrect, word complete, game over
- Mute/unmute toggle via M key
- Sound preference persisted in localStorage

### Dependencies {#tg5-dependencies}

- Task Group 1: Testing infrastructure
- Task Group 2: App reducer (for mute state)

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "Vitest Unit Testing"]

### Tasks

- [ ] **[RED]** Write tests for soundManager at tests/utils/soundManager.test.ts
    - Test play() triggers audio playback
    - Test play() does nothing when muted
    - Test setMuted() updates mute state
    - Test preload() loads sound files
    - Test handles missing audio gracefully (no crash)
- [ ] **[RED]** Write tests for useSound hook at tests/hooks/useSound.test.ts
    - Test provides playSound function
    - Test respects isMuted from context
    - Test returns available sound names
- [ ] **[GREEN]** Implement soundManager at src/utils/soundManager.ts
    - Use Web Audio API for low-latency playback
    - Preload sounds on initialization
    - Handle browser autoplay restrictions
- [ ] **[GREEN]** Implement useSound hook at src/hooks/useSound.ts
- [ ] Add sound effect files to public/sounds/
    - keyCorrect.mp3 - Subtle click/pop
    - keyIncorrect.mp3 - Gentle error tone
    - wordComplete.mp3 - Cheerful celebration
    - gameOver.mp3 - Game over sound
- [ ] Integrate sounds into KidsMode component
- [ ] Integrate sounds into WordRainMode component
- [ ] Add M key shortcut for mute toggle
- [ ] Verify all sound tests pass

---

## Task Group 6: Theme System & Settings - Tests First {#tg6-theme}

### Overview {#tg6-overview}

**TDD for theme and settings:** Write tests for theme toggling, localStorage persistence, and settings panel before implementing them.

### Codebase Context {#tg6-context}

Tests will be in:
- `tests/hooks/useTheme.test.ts`
- `tests/hooks/useLocalStorage.test.ts`
- `tests/components/SettingsPanel.test.tsx`

Implementation will be in:
- `src/hooks/useTheme.ts`
- `src/hooks/useLocalStorage.ts`
- `src/components/SettingsPanel.tsx`

### Rationale {#tg6-rationale}

Theme system and persistence must be tested to ensure:
- Dark/light themes apply correct CSS variables
- Preferences persist across sessions
- System preference detection works on first visit
- Settings panel is accessible

### Expected Outcome {#tg6-outcome}

Theme system working with:
- Dark and light themes with CSS variables
- Theme toggle via T key and UI button
- System preference detection (prefers-color-scheme)
- Settings panel with theme and sound toggles
- All preferences persisted in localStorage

### Dependencies {#tg6-dependencies}

- Task Group 1: Testing infrastructure
- Task Group 2: App reducer (for theme state)

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "Vitest Unit Testing"]

### Tasks

- [ ] **[RED]** Write tests for useLocalStorage hook at tests/hooks/useLocalStorage.test.ts
    - Test reads initial value from localStorage
    - Test writes value to localStorage on change
    - Test handles missing localStorage gracefully
    - Test handles corrupted data gracefully
- [ ] **[RED]** Write tests for useTheme hook at tests/hooks/useTheme.test.ts
    - Test returns current theme
    - Test toggle switches between dark/light
    - Test detects system preference on first load
    - Test applies CSS class to document root
- [ ] **[RED]** Write tests for SettingsPanel component at tests/components/SettingsPanel.test.tsx
    - Test renders theme toggle button
    - Test renders mute toggle button
    - Test theme button calls onToggleTheme
    - Test mute button calls onToggleMute
    - Test shows correct icons for current state
- [ ] **[GREEN]** Implement useLocalStorage hook at src/hooks/useLocalStorage.ts
- [ ] **[GREEN]** Implement useTheme hook at src/hooks/useTheme.ts
- [ ] **[GREEN]** Implement SettingsPanel component at src/components/SettingsPanel.tsx
- [ ] Create CSS variables for dark theme (src/styles/themes/dark.css)
- [ ] Create CSS variables for light theme (src/styles/themes/light.css)
- [ ] Add T key shortcut for theme toggle
- [ ] Verify all theme and settings tests pass

---

## Task Group 7: Mode Selection & App Shell - Tests First {#tg7-app-shell}

### Overview {#tg7-overview}

**TDD for app shell:** Write tests for mode selection, navigation, and the main App component that ties everything together.

### Codebase Context {#tg7-context}

All game modes from previous task groups are complete. Tests will be in:
- `tests/components/ModeSelection.test.tsx`
- `tests/components/ModeCard.test.tsx`
- `tests/components/App.test.tsx`

### Rationale {#tg7-rationale}

The app shell connects all pieces. Testing ensures:
- Mode selection navigates to correct mode
- Back navigation works from game modes
- Keyboard navigation (Tab, Enter, Escape) works
- Global context provides state to children

### Expected Outcome {#tg7-outcome}

Complete app shell with:
- Mode selection screen (Kids Mode, Word Rain Mode cards)
- Navigation between modes
- Settings panel accessible from all screens
- Keyboard navigation throughout
- Context providers for global state

### Dependencies {#tg7-dependencies}

- Task Group 3: Kids Mode complete
- Task Group 4: Word Rain Mode complete
- Task Group 5: Sound System complete
- Task Group 6: Theme System complete

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "Vitest Unit Testing"]

### Tasks

- [ ] **[RED]** Write tests for ModeCard component at tests/components/ModeCard.test.tsx
    - Test renders title and description
    - Test calls onSelect when clicked
    - Test calls onSelect when Enter pressed while focused
    - Test has proper focus styling
- [ ] **[RED]** Write tests for ModeSelection component at tests/components/ModeSelection.test.tsx
    - Test renders Kids Mode and Word Rain Mode cards
    - Test clicking Kids Mode calls onSelectMode('kids')
    - Test clicking Word Rain calls onSelectMode('wordrain')
    - Test Tab navigation works between cards
- [ ] **[RED]** Write tests for App component at tests/components/App.test.tsx
    - Test initially shows ModeSelection
    - Test selecting Kids Mode shows KidsMode component
    - Test selecting Word Rain shows WordRainMode component
    - Test Escape key returns to mode selection
    - Test settings panel is accessible
- [ ] **[GREEN]** Implement ModeCard component at src/components/ModeCard.tsx
- [ ] **[GREEN]** Implement ModeSelection component at src/components/ModeSelection.tsx
- [ ] **[GREEN]** Implement App component at src/App.tsx with context providers
- [ ] Add mode selection CSS styles
- [ ] Verify all app shell tests pass

---

## Task Group 8: E2E Tests & Integration Verification {#tg8-e2e}

### Overview {#tg8-overview}

Write Playwright E2E tests to verify complete user flows work end-to-end. This is the final verification that all components work together correctly in a real browser.

### Codebase Context {#tg8-context}

All components are complete and unit tested. E2E tests go in:
- `e2e/kids-mode.spec.ts`
- `e2e/wordrain-mode.spec.ts`
- `e2e/settings.spec.ts`
- `e2e/accessibility.spec.ts`

### Rationale {#tg8-rationale}

E2E tests catch integration issues that unit tests miss:
- Real keyboard events work correctly
- Animations render smoothly
- Sound plays in real browser
- LocalStorage persists correctly
- Full user journeys complete without errors

### Expected Outcome {#tg8-outcome}

Playwright E2E test suite covering:
- Complete Kids Mode flow: select mode → type word → celebration → repeat
- Complete Word Rain flow: select mode → type words → game over → restart
- Settings: toggle theme, toggle sound, verify persistence
- Accessibility: keyboard-only navigation through entire app

### Dependencies {#tg8-dependencies}

- Task Group 7: App Shell complete (all components integrated)

### Recommended Agent

test-automator

### Recommended Skills

- ["Playwright E2E", "Integration Testing"]

### Tasks

- [ ] Write E2E test for Kids Mode flow at e2e/kids-mode.spec.ts
    - Navigate to app
    - Select Kids Mode
    - Type word characters one by one
    - Verify celebration appears
    - Verify next word loads
    - Exit to menu
- [ ] Write E2E test for Word Rain Mode flow at e2e/wordrain-mode.spec.ts
    - Navigate to app
    - Select Word Rain Mode
    - Type falling word correctly
    - Verify score increases
    - Let word hit bottom
    - Verify game over screen
    - Restart and verify game resets
- [ ] Write E2E test for settings persistence at e2e/settings.spec.ts
    - Toggle theme, verify CSS changes
    - Reload page, verify theme persists
    - Toggle mute, verify state
    - Reload page, verify mute persists
- [ ] Write E2E test for accessibility at e2e/accessibility.spec.ts
    - Navigate entire app using only keyboard
    - Tab through mode selection
    - Enter to select mode
    - Escape to exit mode
    - Verify focus indicators visible
- [ ] Run all E2E tests and verify passing
- [ ] Fix any integration issues discovered by E2E tests

---

## Task Group 9: Polish, Performance & Final Verification {#tg9-polish}

### Overview {#tg9-overview}

Final polish pass: optimize performance, ensure 60 FPS animations, verify accessibility compliance, and prepare for deployment.

### Codebase Context {#tg9-context}

All features complete and tested. This task group focuses on:
- Performance profiling and optimization
- Accessibility audit
- Bundle size optimization
- Documentation

### Rationale {#tg9-rationale}

Final verification ensures the app meets all non-functional requirements:
- 60 FPS animations
- <50ms input latency
- <2s initial load
- WCAG AA accessibility compliance

### Expected Outcome {#tg9-outcome}

Production-ready application with:
- Lighthouse performance score 90+
- All accessibility checks passing
- Bundle size optimized (<100KB gzipped JS)
- README with setup and deployment instructions
- CI pipeline running tests on push

### Dependencies {#tg9-dependencies}

- Task Group 8: E2E Tests complete

### Recommended Agent

frontend-specialist

### Recommended Skills

- ["React.js Development", "UI/UX Principles"]

### Tasks

- [ ] Profile performance with Chrome DevTools
    - Verify 60 FPS during Word Rain with 5+ falling words
    - Verify <50ms input latency
- [ ] Optimize bundle with code splitting if needed
- [ ] Run Lighthouse audit and address issues
    - Target: Performance 90+, Accessibility 100
- [ ] Add meta tags for SEO and social sharing
- [ ] Create README.md with:
    - Project description
    - Setup instructions
    - Available scripts
    - Deployment guide
- [ ] Configure GitHub Actions CI pipeline
    - Run unit tests on push
    - Run E2E tests on push
    - Fail if coverage drops below 80%
- [ ] Final manual testing of complete app
- [ ] Tag v1.0.0 release

---
