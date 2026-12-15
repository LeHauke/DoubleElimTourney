# Phase 5: Real-time Features (Weeks 12-13)
## Development Plan - Implementation Guide

**Duration:** 2 weeks | **Effort:** 4-6 person-weeks

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Previous: Phase 4](DEVELOPMENT_PLAN_PHASE4.md) | [Next: Phase 6 →](DEVELOPMENT_PLAN_PHASE6.md)

---

## Overview

Implement WebSocket infrastructure and real-time updates for live tournament viewing.

**Key Deliverables:**
- ✅ WebSocket server with authentication
- ✅ Real-time event broadcasting
- ✅ Client-side event handlers
- ✅ Optimistic UI updates
- ✅ Error recovery mechanisms

---

## Week 12: WebSocket Setup

### Server-Side Implementation

**Install Dependencies:**
```bash
npm install socket.io
npm install -D @types/socket.io
```

**WebSocket Server Setup:**

Create `src/services/websocket.service.ts`:
```typescript
import { Server } from 'socket.io';
import { Server as HttpServer } from 'http';
import jwt from 'jsonwebtoken';

export class WebSocketService {
  private io: Server;

  constructor(httpServer: HttpServer) {
    this.io = new Server(httpServer, {
      cors: {
        origin: process.env.ALLOWED_ORIGINS?.split(','),
        credentials: true,
      },
    });

    this.setupMiddleware();
    this.setupEventHandlers();
  }

  private setupMiddleware() {
    // Authentication middleware
    this.io.use((socket, next) => {
      const token = socket.handshake.auth.token;
      
      if (!token) {
        // Allow public access for spectators
        socket.data.role = 'spectator';
        return next();
      }

      try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
        socket.data.userId = decoded.id;
        socket.data.role = decoded.role;
        next();
      } catch (error) {
        next(new Error('Authentication failed'));
      }
    });
  }

  private setupEventHandlers() {
    this.io.on('connection', (socket) => {
      console.log(`Client connected: ${socket.id}`);

      // Subscribe to tournament
      socket.on('subscribe:tournament', (tournamentId: string) => {
        socket.join(`tournament:${tournamentId}`);
        console.log(`Client ${socket.id} subscribed to tournament ${tournamentId}`);
      });

      // Unsubscribe from tournament
      socket.on('unsubscribe:tournament', (tournamentId: string) => {
        socket.leave(`tournament:${tournamentId}`);
      });

      // Admin: Record match result
      socket.on('match:result', async (data) => {
        if (socket.data.role !== 'admin') {
          socket.emit('error', { message: 'Unauthorized' });
          return;
        }
        // Handle match result recording
        // Broadcast update to all subscribers
      });

      // Heartbeat
      socket.on('ping', () => {
        socket.emit('pong');
      });

      // Disconnect
      socket.on('disconnect', () => {
        console.log(`Client disconnected: ${socket.id}`);
      });
    });
  }

  // Broadcast methods
  broadcastMatchResult(tournamentId: string, matchResult: any) {
    this.io.to(`tournament:${tournamentId}`).emit('match:completed', matchResult);
  }

  broadcastBracketUpdate(tournamentId: string, bracketData: any) {
    this.io.to(`tournament:${tournamentId}`).emit('bracket:updated', bracketData);
  }

  broadcastRoundAdvance(tournamentId: string, roundData: any) {
    this.io.to(`tournament:${tournamentId}`).emit('round:advanced', roundData);
  }

  broadcastTournamentComplete(tournamentId: string, results: any) {
    this.io.to(`tournament:${tournamentId}`).emit('tournament:completed', results);
  }

  getConnectedClients(tournamentId: string): number {
    return this.io.sockets.adapter.rooms.get(`tournament:${tournamentId}`)?.size || 0;
  }
}
```

**Integration with Express:**

Update `src/index.ts`:
```typescript
import http from 'http';
import { WebSocketService } from './services/websocket.service';

const server = http.createServer(app);
const wsService = new WebSocketService(server);

// Make wsService available to other services
app.set('wsService', wsService);

server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**Tasks:**
- [ ] Install Socket.io
- [ ] Create WebSocketService
- [ ] Implement authentication middleware
- [ ] Set up room/channel management
- [ ] Add heartbeat mechanism
- [ ] Implement connection pooling
- [ ] Add reconnection handling
- [ ] Write WebSocket tests

---

## Week 13: Real-time Updates

### Client-Side Implementation

**Install Dependencies:**
```bash
cd frontend
npm install socket.io-client
```

**WebSocket Client Service:**

Create `src/services/websocket.ts`:
```typescript
import { io, Socket } from 'socket.io-client';

class WebSocketClient {
  private socket: Socket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;

  connect(token?: string) {
    this.socket = io(import.meta.env.VITE_WS_URL, {
      auth: { token },
      reconnection: true,
      reconnectionDelay: 1000,
      reconnectionDelayMax: 5000,
      reconnectionAttempts: this.maxReconnectAttempts,
    });

    this.setupEventHandlers();
  }

  private setupEventHandlers() {
    if (!this.socket) return;

    this.socket.on('connect', () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
    });

    this.socket.on('disconnect', () => {
      console.log('WebSocket disconnected');
    });

    this.socket.on('connect_error', (error) => {
      console.error('Connection error:', error);
      this.reconnectAttempts++;
      
      if (this.reconnectAttempts >= this.maxReconnectAttempts) {
        console.error('Max reconnection attempts reached');
        // Fallback to polling
      }
    });
  }

  subscribeTournament(tournamentId: string) {
    this.socket?.emit('subscribe:tournament', tournamentId);
  }

  unsubscribeTournament(tournamentId: string) {
    this.socket?.emit('unsubscribe:tournament', tournamentId);
  }

  onMatchCompleted(callback: (data: any) => void) {
    this.socket?.on('match:completed', callback);
  }

  onBracketUpdated(callback: (data: any) => void) {
    this.socket?.on('bracket:updated', callback);
  }

  onRoundAdvanced(callback: (data: any) => void) {
    this.socket?.on('round:advanced', callback);
  }

  onTournamentCompleted(callback: (data: any) => void) {
    this.socket?.on('tournament:completed', callback);
  }

  disconnect() {
    this.socket?.disconnect();
  }
}

export const wsClient = new WebSocketClient();
```

**React Hook for WebSocket:**

Create `src/hooks/useWebSocket.ts`:
```typescript
import { useEffect } from 'react';
import { wsClient } from '../services/websocket';
import { useDispatch } from 'react-redux';
import { updateMatch, updateBracket, advanceRound } from '../store/tournamentSlice';

export function useWebSocket(tournamentId: string) {
  const dispatch = useDispatch();

  useEffect(() => {
    // Connect and subscribe
    wsClient.connect();
    wsClient.subscribeTournament(tournamentId);

    // Set up event handlers
    wsClient.onMatchCompleted((data) => {
      dispatch(updateMatch(data));
    });

    wsClient.onBracketUpdated((data) => {
      dispatch(updateBracket(data));
    });

    wsClient.onRoundAdvanced((data) => {
      dispatch(advanceRound(data));
    });

    wsClient.onTournamentCompleted((data) => {
      // Show celebration, update UI
    });

    // Cleanup
    return () => {
      wsClient.unsubscribeTournament(tournamentId);
    };
  }, [tournamentId, dispatch]);
}
```

### Optimistic UI Updates

**Implementation:**
```typescript
// When admin records match result
async function recordMatchResult(matchId: string, winnerId: string) {
  // 1. Optimistic update (immediate UI feedback)
  dispatch(updateMatchOptimistic({ matchId, winnerId }));

  try {
    // 2. Send to server
    const result = await matchApi.recordResult(matchId, winnerId);
    
    // 3. Confirm update with server data
    dispatch(updateMatchConfirmed(result));
  } catch (error) {
    // 4. Rollback on error
    dispatch(updateMatchRollback(matchId));
    showError('Failed to record result');
  }
}
```

### Event Broadcasting Integration

**Update Services to Broadcast:**

In `src/services/match.service.ts`:
```typescript
async recordResult(matchId: string, winnerId: string, notes?: string) {
  const match = await this.matchRepo.update(matchId, {
    winnerId,
    loserId: /* calculate */,
    status: 'COMPLETED',
    completedAt: new Date(),
    notes,
  });

  // Broadcast to WebSocket clients
  const wsService = app.get('wsService');
  wsService.broadcastMatchResult(match.tournamentId, {
    matchId: match.id,
    winnerId: match.winnerId,
    loserId: match.loserId,
    timestamp: match.completedAt,
  });

  return match;
}
```

### Performance Optimization

**Message Compression:**
```typescript
// Send delta updates instead of full bracket
broadcastBracketUpdate(tournamentId: string, changes: any) {
  this.io.to(`tournament:${tournamentId}`).emit('bracket:updated', {
    type: 'delta',
    changes, // Only changed matches
  });
}
```

**Batching Updates:**
```typescript
// Batch multiple updates within time window
private updateQueue: Map<string, any[]> = new Map();

queueUpdate(tournamentId: string, update: any) {
  if (!this.updateQueue.has(tournamentId)) {
    this.updateQueue.set(tournamentId, []);
    
    // Flush after 100ms
    setTimeout(() => {
      this.flushUpdates(tournamentId);
    }, 100);
  }
  
  this.updateQueue.get(tournamentId)!.push(update);
}

private flushUpdates(tournamentId: string) {
  const updates = this.updateQueue.get(tournamentId);
  if (updates && updates.length > 0) {
    this.io.to(`tournament:${tournamentId}`).emit('batch:update', updates);
    this.updateQueue.delete(tournamentId);
  }
}
```

---

## Testing

### WebSocket Tests

**Server Tests:**
```typescript
import { io as Client } from 'socket.io-client';

describe('WebSocket Server', () => {
  let clientSocket: any;

  beforeAll((done) => {
    clientSocket = Client('http://localhost:3000');
    clientSocket.on('connect', done);
  });

  afterAll(() => {
    clientSocket.close();
  });

  it('should allow subscription to tournament', (done) => {
    clientSocket.emit('subscribe:tournament', 'tournament-1');
    
    clientSocket.on('match:completed', (data: any) => {
      expect(data.matchId).toBeDefined();
      done();
    });

    // Trigger match completion
  });

  it('should broadcast to all subscribers', (done) => {
    const client2 = Client('http://localhost:3000');
    
    client2.on('connect', () => {
      client2.emit('subscribe:tournament', 'tournament-1');
      
      // Trigger update
      // Both clients should receive
      
      client2.close();
      done();
    });
  });
});
```

**Client Tests:**
```typescript
describe('WebSocket Client', () => {
  it('should connect and subscribe', () => {
    wsClient.connect();
    wsClient.subscribeTournament('tournament-1');
    
    expect(wsClient.isConnected()).toBe(true);
  });

  it('should handle reconnection', async () => {
    // Simulate disconnect
    // Verify reconnection attempts
    // Verify state recovery
  });
});
```

---

## Phase 5 Completion Checklist

### WebSocket Server
- [ ] Socket.io server configured
- [ ] Authentication middleware working
- [ ] Room management functional
- [ ] Heartbeat mechanism active
- [ ] Connection pooling implemented
- [ ] Tests passing

### Real-time Updates
- [ ] Client connection working
- [ ] Event broadcasting functional
- [ ] Match updates real-time
- [ ] Bracket updates real-time
- [ ] Round advancement real-time
- [ ] Tournament completion real-time

### Client Integration
- [ ] WebSocket client service created
- [ ] React hooks implemented
- [ ] Optimistic updates working
- [ ] Error recovery functional
- [ ] Fallback to polling available

### Performance
- [ ] Update latency <2s (200+ viewers)
- [ ] Message compression working
- [ ] Batching implemented
- [ ] No memory leaks
- [ ] Reconnection stable

---

## Success Metrics

- ✅ Real-time updates <2s latency
- ✅ Support 200+ concurrent viewers
- ✅ Stable reconnection
- ✅ Optimistic UI responsive
- ✅ Zero data loss

---

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Next: Phase 6 →](DEVELOPMENT_PLAN_PHASE6.md)