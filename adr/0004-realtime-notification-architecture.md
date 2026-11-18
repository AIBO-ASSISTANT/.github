# ADR 0004: Dual-Channel Real-Time Notification Architecture

## Status

Accepted

## Context

User engagement and schedule adherence in an intelligent assistant depend heavily on timely, accurate alerts (e.g., upcoming meetings, overdue tasks, system confirmations). Prior iterations suffered from race conditions between client polling, delayed WebSocket broadcasts, and inconsistent unread badge counts across multiple active browser tabs.

## Decision

We instituted a dual-channel notification pipeline integrating persistent MongoDB storage, background scheduling queues, and real-time Socket.io pub/sub:
1. **Authoritative Persistence Before Push**: Every notification is first committed to MongoDB (`Notification` model) with indexing on `(userId, read, createdAt)`. This guarantees notifications are never lost if a user is temporarily disconnected.
2. **Real-Time Push via Socket.io**: Upon successful database save, the notification is immediately emitted over the user's private Socket.io room (`user:<userId>`), providing sub-50ms instant delivery to all active browser sessions.
3. **Background Delivery via BullMQ**: Scheduled reminder triggers and digest notifications are queued in BullMQ (Redis-backed), ensuring reliable asynchronous processing, retry handling, and jitter prevention.
4. **Quiet Hours & Category Filtering**: Delivery respects user preferences (`quietHoursStart`, `quietHoursEnd`, and per-category toggles for `task`, `schedule`, `system`, and `reminder`). During quiet hours, non-urgent alerts are stored silently and flagged as `quietHoursSuppressed=true` without triggering audio/visual alerts.
5. **Optimistic Read Synchronization**: Marking a notification or batch of notifications as read triggers an immediate optimistic UI update, emits `notification:read` to synchronize all active client tabs, and updates the database record.

## Consequences

### Positive
- Sub-50ms real-time delivery with zero lost messages.
- Consistent unread counts across multiple devices and tabs.
- Respect for user focus and quiet hours.

### Negative / Tradeoffs
- Requires Redis operational health for background queue scheduling.
