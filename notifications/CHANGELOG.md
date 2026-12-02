# Osysharp.WorkQueues.Notifications — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `InboxNotify(…)` → `InboxNotifications.Tell(…)`
  - `InboxNotifyAll(…)` → `InboxNotifications.TellEach(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.WorkQueues.Notifications@1;`, then the calls above.
