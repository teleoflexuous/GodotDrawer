# Changelog

## 1.1.0 (2026-05-06)

### Added
- **Automatic overlay fallback**: When no CanvasLayer exists in the scene tree, `DrawerManager` now creates a dedicated `DrawerOverlay` CanvasLayer (layer 120) with a `DrawerRoot` control. This ensures drawers always have a proper parent for anchor-based positioning.
- **Optional debug logging**: Added `debug_logger_name` property (default: `"DebugLogger"`). When a matching autoload with a `.ui(message)` method exists, drawer lifecycle events are logged. Fully functional without any logger.

### Changed
- `_find_drawer_parent()` now calls `_ensure_drawer_overlay()` as the ultimate fallback instead of returning `root` directly.
