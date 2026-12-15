# Phase 4: Frontend Development (Weeks 4-11, Parallel)
## Development Plan - Implementation Guide

**Duration:** 8 weeks (parallel with Phases 2-3) | **Effort:** 16-24 person-weeks

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Previous: Phase 3](DEVELOPMENT_PLAN_PHASE3.md) | [Next: Phase 5 →](DEVELOPMENT_PLAN_PHASE5.md)

---

## Overview

Create UI components, bracket visualization, admin dashboard, and spectator view. Runs in parallel with backend development.

**Key Deliverables:**
- ✅ Component library with Storybook
- ✅ Interactive bracket visualization
- ✅ Admin dashboard
- ✅ Spectator view
- ✅ Responsive design

---

## Weeks 4-5: UI Components

### Component Library

**Layout Components:**
- [ ] Header with navigation
- [ ] Footer
- [ ] Sidebar (admin)
- [ ] MainLayout wrapper
- [ ] Responsive grid system

**Form Components:**
- [ ] Input (text, number, select)
- [ ] Button (primary, secondary, danger)
- [ ] Checkbox, Radio
- [ ] FormField with validation display
- [ ] Error messages

**Card Components:**
- [ ] FighterCard (name, status, stats)
- [ ] MatchCard (fighters, result, status)
- [ ] TournamentCard (info, progress)

**Modal/Dialog Components:**
- [ ] Modal wrapper
- [ ] ConfirmDialog
- [ ] AlertDialog
- [ ] FormModal

**Table Components:**
- [ ] DataTable with sorting
- [ ] Pagination
- [ ] Row selection
- [ ] Responsive table

**Common Components:**
- [ ] Loading spinner
- [ ] Skeleton screens
- [ ] ErrorBoundary
- [ ] EmptyState

**Storybook Setup:**
- [ ] Install Storybook
- [ ] Create stories for all components
- [ ] Add interactive controls
- [ ] Document props and usage

---

## Weeks 6-7: Bracket Visualization

### Bracket Display

**Tasks:**
- [ ] Design bracket layout algorithm
- [ ] Implement SVG/Canvas rendering
- [ ] Create match node components
- [ ] Draw bracket connection lines
- [ ] Add zoom and pan controls
- [ ] Implement responsive scaling
- [ ] Build print view
- [ ] Add animations for updates

### Adaptive Visualization Modes

**Small Tournaments (≤32 fighters):**
- Full bracket view
- Detailed match cards
- Animations enabled
- All rounds visible

**Medium Tournaments (33-64 fighters):**
- Focused view on active rounds
- Collapsible completed rounds
- Simplified match cards
- Reduced animations

**Large Tournaments (65-128 fighters):**
- Compact view
- Minimap navigation
- Virtual scrolling
- Minimal animations
- List view option

**Mobile (all sizes):**
- List view default
- Expandable match details
- Swipe navigation
- Touch-optimized

**Key Components:**
```typescript
<BracketVisualization
  tournament={tournament}
  matches={matches}
  fighters={fighters}
  mode="full" | "focused" | "compact" | "mobile"
  onMatchClick={handleMatchClick}
  highlightFighter={fighterId}
/>
```

---

## Weeks 8-9: Admin Dashboard

### Tournament Setup

**Components:**
- [ ] TournamentCreationForm
- [ ] FighterRegistrationForm
- [ ] FighterList with edit/delete
- [ ] PairingStrategySelector
- [ ] BracketGenerationPanel
- [ ] ByeShortageWarning

### Match Management

**Components:**
- [ ] ActiveMatchesList
- [ ] MatchResultForm
- [ ] RoundAdvanceButton
- [ ] TournamentProgressTracker

### Fighter Management

**Components:**
- [ ] FighterTable (sortable, filterable)
- [ ] FighterEditModal
- [ ] FighterDeleteConfirmation
- [ ] SeedingManager (drag-and-drop)

**Admin Routes:**
```
/admin/dashboard
/admin/tournament/create
/admin/tournament/:id/setup
/admin/tournament/:id/fighters
/admin/tournament/:id/matches
/admin/tournament/:id/bracket
```

---

## Week 10: Spectator View

### Spectator Interface

**Components:**
- [ ] TournamentLandingPage
- [ ] ReadOnlyBracketView
- [ ] CurrentMatchesDisplay
- [ ] FighterInfoPanel
- [ ] TournamentProgressIndicator
- [ ] ShareButton (URL, QR code)

**Features:**
- [ ] Real-time updates (WebSocket)
- [ ] Auto-refresh fallback
- [ ] Mobile-responsive
- [ ] No authentication required
- [ ] Read-only access

**Spectator Routes:**
```
/tournament/:id
/tournament/:id/bracket
/tournament/:id/matches
/tournament/:id/fighter/:fighterId
```

---

## State Management

### Store Structure (Redux Toolkit or Zustand)

**Slices/Stores:**
```typescript
// Tournament Store
{
  current: Tournament | null,
  loading: boolean,
  error: string | null
}

// Fighters Store
{
  fighters: Fighter[],
  filters: FighterFilters,
  loading: boolean
}

// Matches Store
{
  matches: Match[],
  activeMatches: Match[],
  loading: boolean
}

// Bracket Store
{
  winnersBracket: Match[],
  losersBracket: Match[],
  visualizationMode: 'full' | 'focused' | 'compact'
}
```

---

## API Integration

### API Service Layer

**Create `src/services/api/`:**
- [ ] `tournamentApi.ts` - Tournament CRUD
- [ ] `fighterApi.ts` - Fighter operations
- [ ] `matchApi.ts` - Match operations
- [ ] `bracketApi.ts` - Bracket queries
- [ ] `pairingApi.ts` - Pairing operations

**Example:**
```typescript
// src/services/api/fighterApi.ts
export const fighterApi = {
  async create(tournamentId: string, data: FighterInput) {
    const response = await fetch(`${API_URL}/tournaments/${tournamentId}/fighters`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    });
    return response.json();
  },
  
  async list(tournamentId: string, filters?: FighterFilters) {
    const params = new URLSearchParams(filters as any);
    const response = await fetch(`${API_URL}/tournaments/${tournamentId}/fighters?${params}`);
    return response.json();
  },
  
  // ... other methods
};
```

---

## Testing

### Component Tests

**Unit Tests (Jest + React Testing Library):**
- [ ] Test component rendering
- [ ] Test user interactions
- [ ] Test prop variations
- [ ] Test error states
- [ ] Test loading states

**Example:**
```typescript
describe('FighterCard', () => {
  it('renders fighter information', () => {
    render(<FighterCard fighter={mockFighter} />);
    expect(screen.getByText(mockFighter.name)).toBeInTheDocument();
  });
  
  it('shows Chivalry badge when applicable', () => {
    render(<FighterCard fighter={{ ...mockFighter, isChivalry: true }} />);
    expect(screen.getByText('Chivalry')).toBeInTheDocument();
  });
});
```

### Integration Tests

**E2E Tests (Playwright):**
- [ ] Test complete user flows
- [ ] Test admin workflows
- [ ] Test spectator workflows
- [ ] Test responsive behavior

---

## Phase 4 Completion Checklist

### Components
- [ ] All components implemented
- [ ] Storybook stories created
- [ ] Component tests passing
- [ ] Responsive design verified

### Bracket Visualization
- [ ] All visualization modes working
- [ ] Zoom/pan functional
- [ ] Print view working
- [ ] Animations smooth
- [ ] Performance acceptable

### Admin Dashboard
- [ ] Tournament creation working
- [ ] Fighter management working
- [ ] Match management working
- [ ] All forms validated
- [ ] Error handling implemented

### Spectator View
- [ ] Read-only bracket working
- [ ] Real-time updates working
- [ ] Mobile responsive
- [ ] Share functionality working

### Overall
- [ ] API integration complete
- [ ] State management working
- [ ] Routing configured
- [ ] Tests passing
- [ ] Documentation complete

---

## Success Metrics

- ✅ All components functional
- ✅ Bracket renders in <4s (large tournaments)
- ✅ Responsive on all devices
- ✅ >70% component test coverage
- ✅ Intuitive UX (minimal training needed)

---

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Next: Phase 5 →](DEVELOPMENT_PLAN_PHASE5.md)