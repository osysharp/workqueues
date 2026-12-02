# Osysharp.WorkQueues.Reports — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ArrivedAt()` → `InboxWorkReport.ArrivedAt()`
  - `Cap(…)` → `InboxReportWords.Capitalized(…)`
  - `DoneAt()` → `InboxWorkReport.DoneAt()`
  - `FirstRespondedAt()` → `InboxWorkReport.FirstRespondedAt()`
  - `HandlingPath()` → `InboxWorkReport.HandlingPath()`
  - `InboxPromiseSource(…)` → `InboxPromiseReport.SourceOf(…)`
  - `InboxPromises(…)` → `InboxPromiseReport.Build(…)`
  - `InboxWork(…)` → `InboxWorkReport.Build(…)`
  - `InboxWorkSource(…)` → `InboxWorkReport.SourceOf(…)`
  - `IsDone()` → `InboxWorkReport.IsDone()`
  - `PromiseSourceOf(…)` → `InboxPromiseReport.Describe(…)`
  - `WorkDimensions(…)` → `InboxReportWords.WorkDimensions(…)`
  - `WorkSourceOf(…)` → `InboxWorkReport.Describe(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.WorkQueues.Reports@1;`, then the calls above.
