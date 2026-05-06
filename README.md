# ProperUI Drawer

A slide-in drawer system for Godot 4.x with smooth animations and automatic parent finding. Designed for **scene-based visual editing** with easy GUI setup.

## Features

- **Scene-Based**: Create drawers as `.tscn` scenes for easy visual editing in the Godot editor
- **Configurable Scope**: Choose between screen-wide overlay (recommended) or parent-contained positioning
- **Auto-Reparenting**: Screen-wide drawers automatically reparent to CanvasLayer for reliable positioning
- **Four Sides**: Slide from left, right, top, or bottom
- **Smooth Animations**: Configurable slide duration with easing - no manual animation code needed
- **Signal-Based API**: Connect drawer content signals for automatic dismissal
- **Consistent with ProperUI Modal**: Similar patterns and usage

## Installation

1. Copy the `properUI_drawer` folder into `addons/`
2. Enable the plugin in **Project > Project Settings > Plugins**
3. The `DrawerManager` autoload will be registered automatically

## Testing

Run `addons/properUI_drawer/TestScene.tscn` to see all drawer patterns in action:
- **Right, Left, Top, Bottom drawers** - Scene-attached with anchor-based positioning
- **Dynamic drawer** - Created via DrawerManager for overlay effect
- **Interactive examples** - Shows proper anchor configurations and animations for each direction

## Quick Start: Creating a Drawer Scene

### Method 0: See It In Action

Run `addons/properUI_drawer/TestScene.tscn` to see working examples of all drawer directions and patterns.

### Method 1: Using the Template

1. Open `addons/properUI_drawer/DrawerTemplate.tscn` in the Godot editor
2. Click **Scene > Save Scene As** and save to your scenes folder (e.g., `res://scenes/ui/components/MyDrawer.tscn`)
3. Modify the scene visually - add your UI elements to the `Content` node
4. Duplicate `DrawerTemplate.gd` as your drawer script (or create a new one)
5. Attach your script to the root `PanelContainer` node

### Method 2: From Scratch

Create a new scene with this structure:
- Root: `PanelContainer` (with `theme_type_variation = "drawer"`)
  - `MarginContainer` (for padding)
    - `VBoxContainer` (main layout)
      - `Header` (HBoxContainer with title and close button)
      - Content nodes...

**Important:** Your root node must emit a `closed` signal when the drawer should dismiss.

## Usage

### Show a Drawer Scene

```gdscript
# In your tab or UI script
const MyDrawerScene := preload("res://scenes/ui/components/MyDrawer.tscn")

func _on_open_drawer_pressed() -> void:
    var drawer = DrawerManager.show_drawer(MyDrawerScene, {
        "side": "right",
        "width": 400,
        "slide_duration": 0.3
    })

    # Optional: Pass data to drawer if it has a setup() method
    if drawer and drawer.has_method("setup"):
        drawer.setup({"data": "example"})
```

### Drawer Options

```gdscript
DrawerManager.show_drawer(content, {
    "side": "right",           # "left", "right", "top", "bottom"
    "width": 400,              # Width in pixels (for left/right)
    "height": 300,             # Height in pixels (for top/bottom)
    "slide_duration": 0.3      # Animation duration in seconds
})
```

## Drawer Script Pattern

Your drawer script should follow this pattern:

```gdscript
extends PanelContainer

signal closed  # Required for DrawerManager

@onready var close_button: Button = %CloseButton
@onready var content: VBoxContainer = %Content

func _ready() -> void:
    close_button.pressed.connect(_on_close_pressed)
    # NO manual animation code - DrawerManager handles everything!

func setup(data: Dictionary) -> void:
    # Optional: Initialize drawer with data
    pass

func _on_close_pressed() -> void:
    closed.emit()  # DrawerManager auto-handles slide-out animation
```

**Key Points:**
- ✅ Emit `closed` or `cancelled` signal to dismiss
- ✅ DrawerManager auto-connects these signals
- ✅ DrawerManager handles all slide animations
- ❌ Don't write manual animation code
- ❌ Don't call `queue_free()` yourself
- ❌ Don't set `custom_minimum_size` on root (DrawerManager controls sizing)

## Auto-Parenting

DrawerManager automatically finds the best parent for your drawer:

1. Searches for a `CanvasLayer` in the scene tree
2. Looks for a `MarginContainer` child (ideal for anchor-based layout)
3. Falls back to CanvasLayer or root if needed
4. If no CanvasLayer exists at all, creates a dedicated `DrawerOverlay` CanvasLayer with a `DrawerRoot` control

This ensures your drawer's anchor presets work correctly without manual parent management.

## Optional Debug Logger

The drawer system supports optional debug logging. By default it looks for an autoload named `DebugLogger` with a `.ui(message)` method. **The addon works fully without any logger** -- all log calls are silently skipped when no logger is present.

To integrate your own logger:

1. Create an autoload with a `ui(message: String)` method
2. Set `DrawerManager.debug_logger_name` to match your autoload's name (default: `"DebugLogger"`)

```gdscript
func _ready() -> void:
    DrawerManager.debug_logger_name = "MyCustomLogger"
```

## Drawer Scope: Screen-Wide vs Parent-Contained

Drawers support two positioning modes via the `drawer_scope` export property:

### Screen-Wide Mode (Recommended - Default)
- **What**: Drawer overlays the entire viewport
- **How**: Automatically reparents to CanvasLayer at runtime
- **Benefits**:
  - ✅ Independent of parent container layout
  - ✅ Reliable positioning on first open
  - ✅ Works perfectly in TabContainers and complex UIs
  - ✅ No layout timing issues
- **Best for**: Tabs, nested UIs, complex layouts, production use

### Parent-Contained Mode
- **What**: Drawer stays within parent container boundaries
- **How**: Uses parent-relative anchor positioning
- **Benefits**:
  - ✅ Contained within specific UI area
  - ✅ Respects parent boundaries
- **Limitations**:
  - ⚠️ Subject to parent layout timing (2-3 frame delay in TabContainers)
  - ⚠️ Requires stable parent size
- **Best for**: Simple single-screen UIs, specific containment needs

## Two Usage Patterns

### Pattern 1: Scene-Attached Drawer (Recommended)
Attach the drawer directly in your scene tree for easy visual editing. The drawer's `drawer_scope` property controls positioning behavior.

### Pattern 2: Dynamic Drawer (via DrawerManager)
Use DrawerManager to dynamically instantiate and show drawers with full-screen anchor positioning.

## Pattern 1: Scene-Attached Drawer Example

This pattern is ideal when you want the drawer to be part of your tab's layout and easily editable in the Godot editor.

### Step 1: Create the Drawer Scene Visually

1. Open `DrawerTemplate.tscn` in Godot editor
2. Save as `scenes/ui/components/LaborDrawer.tscn`
3. Modify the scene structure in the editor:
   - Add `HSplitContainer` to `Content` node
   - Add `WorkersSection` (VBoxContainer) with workers list
   - Add `TasksSection` (VBoxContainer) with tasks list
   - Add scroll containers, labels, etc.

4. Save the scene - you now have a visually editable drawer!

### Step 2: Create/Attach the Drawer Script

```gdscript
# scripts/ui/components/LaborDrawer.gd
extends PanelContainer
class_name LaborDrawer

signal closed()

@onready var close_button: Button = %CloseButton
@onready var workers_list: VBoxContainer = %WorkersList
@onready var tasks_list: VBoxContainer = %TasksList

var _parcel_id: int = -1

func _ready() -> void:
    close_button.pressed.connect(_on_close_pressed)
    # DrawerManager handles animation automatically

func setup(data: Dictionary) -> void:
    _parcel_id = data.get("parcel_id", -1)
    _refresh()

func _refresh() -> void:
    _populate_workers()
    _populate_tasks()

func _on_close_pressed() -> void:
    closed.emit()  # DrawerManager handles slide-out
```

### Step 3A: Attach Drawer to Your Tab Scene

1. Open `EstateTab.tscn` in Godot editor
2. Select the **root node** (e.g., `EstateTab`)
3. Right-click → **Instantiate Child Scene**
4. Select `LaborDrawer.tscn`
5. In the Inspector, configure the drawer:
   - Set **Visible** to `false` (hidden by default)
   - Set **Drawer Scope** to `SCREEN_WIDE (1)` - **RECOMMENDED for tabs**
   - Set **Slide Side** to desired direction (e.g., `RIGHT (1)`)
   - Set **Drawer Width** to `400` (for left/right drawers)
   - Set **Drawer Height** to `300` (for top/bottom drawers)
   - Enable **Unique Name in Owner**

**That's it!** When using `SCREEN_WIDE` mode, the drawer will:
- Automatically reparent itself to CanvasLayer at runtime
- Set up proper anchors and offsets based on `slide_side`
- Position reliably on first open, even in TabContainers

**For Parent-Contained Mode (Optional):**
If you need the drawer to stay within the tab boundaries:
- Set **Drawer Scope** to `PARENT_CONTAINED (0)`
- You must also configure anchors manually in the Inspector (see advanced section below)
- Expect 2-3 frame delay on first open in TabContainers

### Step 3B: Control Drawer from Script

```gdscript
# In EstateTab.gd
extends MarginContainer

@onready var labor_drawer: LaborDrawer = %LaborDrawer

func _ready() -> void:
    _connect_signals()

func _connect_signals() -> void:
    labor_drawer.closed.connect(_on_labor_drawer_closed)
    # ... other signals

func _on_manage_labor_pressed() -> void:
    if labor_drawer.visible:
        _hide_drawer()
        return

    labor_drawer.setup({"parcel_id": _selected_parcel_id})
    _show_drawer()

func _show_drawer() -> void:
    # Position offscreen based on slide_side
    var width = labor_drawer.drawer_width
    var height = labor_drawer.drawer_height

    match labor_drawer.slide_side:
        LaborDrawer.DrawerSide.RIGHT:
            labor_drawer.offset_left = 0.0
            labor_drawer.offset_right = width
        LaborDrawer.DrawerSide.LEFT:
            labor_drawer.offset_left = -width
            labor_drawer.offset_right = 0.0
        LaborDrawer.DrawerSide.TOP:
            labor_drawer.offset_top = -height
            labor_drawer.offset_bottom = 0.0
        LaborDrawer.DrawerSide.BOTTOM:
            labor_drawer.offset_top = 0.0
            labor_drawer.offset_bottom = height

    labor_drawer.visible = true
    await get_tree().process_frame  # Wait for layout

    # Animate slide in
    var tween = create_tween()
    tween.set_ease(Tween.EASE_OUT)
    tween.set_trans(Tween.TRANS_CUBIC)

    match labor_drawer.slide_side:
        LaborDrawer.DrawerSide.RIGHT:
            tween.tween_property(labor_drawer, "offset_left", -width, 0.3)
            tween.parallel().tween_property(labor_drawer, "offset_right", 0.0, 0.3)
        LaborDrawer.DrawerSide.LEFT:
            tween.tween_property(labor_drawer, "offset_left", 0.0, 0.3)
            tween.parallel().tween_property(labor_drawer, "offset_right", width, 0.3)
        LaborDrawer.DrawerSide.TOP:
            tween.tween_property(labor_drawer, "offset_top", 0.0, 0.3)
            tween.parallel().tween_property(labor_drawer, "offset_bottom", height, 0.3)
        LaborDrawer.DrawerSide.BOTTOM:
            tween.tween_property(labor_drawer, "offset_top", -height, 0.3)
            tween.parallel().tween_property(labor_drawer, "offset_bottom", 0.0, 0.3)

func _hide_drawer() -> void:
    var width = labor_drawer.drawer_width
    var height = labor_drawer.drawer_height

    var tween = create_tween()
    tween.set_ease(Tween.EASE_IN)
    tween.set_trans(Tween.TRANS_CUBIC)

    match labor_drawer.slide_side:
        LaborDrawer.DrawerSide.RIGHT:
            tween.tween_property(labor_drawer, "offset_left", 0.0, 0.2)
            tween.parallel().tween_property(labor_drawer, "offset_right", width, 0.2)
        LaborDrawer.DrawerSide.LEFT:
            tween.tween_property(labor_drawer, "offset_left", -width, 0.2)
            tween.parallel().tween_property(labor_drawer, "offset_right", 0.0, 0.2)
        LaborDrawer.DrawerSide.TOP:
            tween.tween_property(labor_drawer, "offset_top", -height, 0.2)
            tween.parallel().tween_property(labor_drawer, "offset_bottom", 0.0, 0.2)
        LaborDrawer.DrawerSide.BOTTOM:
            tween.tween_property(labor_drawer, "offset_top", 0.0, 0.2)
            tween.parallel().tween_property(labor_drawer, "offset_bottom", height, 0.2)

    await tween.finished
    labor_drawer.visible = false

func _on_labor_drawer_closed() -> void:
    _hide_drawer()
```

**Benefits of Scene-Attached Pattern:**
- ✅ Drawer visible in scene tree for easy editing
- ✅ Can be positioned/sized visually in the editor using anchor presets
- ✅ Slide direction customizable via anchor configuration
- ✅ No dynamic instantiation needed
- ✅ Uses Godot's anchor system for responsive positioning

**Key Concept: Anchor-Based Positioning**

The drawer uses `layout_mode = 1` (Anchors) instead of `layout_mode = 2` (Container). This allows:
- Visual positioning in the editor
- Free placement not controlled by containers
- Smooth sliding by animating `offset_left/right/top/bottom`
- Responsive sizing relative to parent

## Pattern 2: Dynamic Drawer Example (DrawerManager)

This pattern is ideal for floating drawers that overlay the entire screen.

```gdscript
# In your UI script
const MyDrawerScene := preload("res://scenes/ui/components/MyDrawer.tscn")

func _on_open_drawer_pressed() -> void:
    var drawer = DrawerManager.show_drawer(MyDrawerScene, {
        "side": "right",
        "width": 400,
        "slide_duration": 0.3
    })

    if drawer and drawer.has_method("setup"):
        drawer.setup({"data": "example"})
```

**Benefits of DrawerManager Pattern:**
- ✅ Full-screen anchor-based positioning
- ✅ Automatic parenting to CanvasLayer
- ✅ Managed lifecycle (auto cleanup)
- ✅ Can overlay any content

## Best Practices

1. **Use Scene-Based Workflow**: Always create drawers as `.tscn` scenes for easy visual editing
2. **Start from Template**: Use `DrawerTemplate.tscn` as a starting point
3. **Root Node**: Use `PanelContainer` with `theme_type_variation = "drawer"`
4. **Signal Names**: Emit `closed` or `cancelled` for dismissal
5. **Choose the Right Pattern**:
   - **Scene-Attached**: For tab-specific drawers that are part of the layout
   - **DrawerManager**: For floating drawers that overlay content
6. **Unique Names**: Use `unique_name_in_owner = true` for node references
7. **Don't Mix Patterns**: Choose one pattern per drawer and stick with it

### For Scene-Attached Drawers:
- ✅ Attach drawer as direct child of root Control (NOT inside a container)
- ✅ Use `layout_mode = 1` (Anchors mode)
- ✅ Configure anchors visually in the editor for desired slide direction
- ✅ Handle slide animations in your tab script using offset properties
- ❌ Don't make drawer a child of HSplitContainer, VBoxContainer, or similar
- ❌ Don't use `layout_mode = 2` (Container mode)
- ❌ Don't use DrawerManager.show_drawer() on scene-attached drawers

### For DrawerManager Drawers:
- ✅ Let DrawerManager handle all parenting and animation
- ✅ Use DrawerManager options for sizing
- ❌ Don't set `custom_minimum_size` on root
- ❌ Don't call `queue_free()` yourself

## Troubleshooting

### Drawer positioning is inconsistent or broken (especially in tabs)
- ✅ **PRIMARY FIX:** Set `drawer_scope = SCREEN_WIDE` in Inspector (default, recommended)
- ✅ Screen-wide mode automatically reparents to CanvasLayer for reliable positioning
- ✅ Works perfectly in TabContainers, HSplitContainers, and complex UIs
- ⚠️ If using `PARENT_CONTAINED` in TabContainer, positioning may be delayed 2-3 frames

### Drawer doesn't appear at all
- ✅ Check `visible = false` in scene, then `visible = true` in script
- ✅ Verify drawer script emits `closed` signal
- ✅ For `SCREEN_WIDE` mode: Ensure a CanvasLayer exists in scene tree (usually GameUI)
- ✅ For `PARENT_CONTAINED` mode: Check anchors configured correctly in Inspector

### Drawer appears but doesn't slide
- ✅ Verify parent script calls show/hide methods with proper tween animation
- ✅ Check `slide_side` enum matches desired direction
- ✅ Ensure `drawer_width` / `drawer_height` properties are set correctly

### Drawer won't close
- ✅ Verify drawer script emits `closed` signal when close button pressed
- ✅ Ensure signal is connected in parent script's `_ready()`

### Need help?
Run `addons/properUI_drawer/TestScene.tscn` to see working examples of all patterns. You can inspect the scene tree and script to understand the proper setup.

## Comparison with ProperUI Modal

| Feature | Modal | Drawer |
|---------|-------|--------|
| Position | Centered | Side-anchored |
| Background Dim | Yes | No |
| Close on Outside Click | Yes | No |
| Animation | Fade + Scale | Slide |
| Use Case | Confirmations, Forms | Context Panels, Tools |

## License

MIT License.
