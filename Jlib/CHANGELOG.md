## 2026-12-12 — 0.3.12

- 修复火箭内部世界改挂其他星球后，物品移回原星球可能从取货候选中消失的问题。
- 按世界编号和父世界检测变化，移除世界时刷新取货索引，减少每名复制人重复排序的开销。
- 构建时读取本机游戏所带 System.Memory 的程序集版本。公共 ABI 保持为 1。

## 2026-11-20 — 0.3.10

- Add explicit pressure and occupied-volume availability to multicomponent
  snapshots while retaining the original constructors' known-value semantics.
- Keep the original Vent decision when the provider has no liquid fill; omit
  uncomputed partial pressure from composition hover text.
- The shared ABI remains 1. Consumers using these fields require Jlib 0.3.10.

## 2026-11-13 — 0.3.8

- 公开共享 NativeModule 加载、符号绑定和 MonoPath 接口，供 CycleTrim 复用，避免两份平台加载实现。
- 保留原生模块驻留与绝对路径校验。

## 2026-11-10 — 0.3.5

- Add a shared simulation scheduler for asynchronous native providers. Continue independent managed sub-ticks while native work runs; defer only handoffs whose completion signal is still busy.
- Preserve the current published snapshot for rendering. Bound accumulated elapsed time, clear deferred time on pause, isolate game lifetimes and propagate native faults.
- Exercise the real Harmony prefix against the private game loop shape, including variable render intervals and ready-to-busy transitions within a call. Runtime performance is recorded separately by the consumer.

## 2026-11-10 — 0.3.4

- Add opt-in shared CPU work optimizations: parent-world pickup indices, event-driven offset refresh, ordered tag candidates, and bounded navigation selection.
- Add optional publication revision support and concurrent decoded-color reuse. Existing providers without revisions retain their original read path.
- Add local differential tests and real Harmony hook tests in the OniMods consumer repository. Gameplay performance acceptance is recorded separately.

## 2026-11-10 — 0.3.3

- Batch multicomponent overlay reads within each render frame; release snapshots when the frame, provider or view changes.
- Compute oxygen overlay colours from total breathable gas mass, including polluted oxygen.
- Host coverage: 602 assertions passed before this version-only release change. Paused full-map overlay timings improved in the tested scene; running gameplay FPS is not yet accepted.
