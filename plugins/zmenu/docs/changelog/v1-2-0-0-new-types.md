---
title: "New API types in 1.2.0.0"
description: "Every type added to the zMenu API in 1.2.0.0, with its description and its public members"
---

# New API types in 1.2.0.0

The 259 types added to the API in 1.2.0.0, by area. Each one lists the public and protected members it declares, without those it inherits; `new Type(...)` is a constructor. The changes to the types that already existed are in [API changes](./v1-2-0-0-api).

All names are relative to `fr.maxlego08.menu.api`.

## Menus

### MenuAttribute

`menu.MenuAttribute` (record). A typed value an addon keeps on a menu, set while the menu is loaded (by a `MenuOption` for example) and read with `Menu#attribute(MenuAttribute)`.

```java
new MenuAttribute(Key, Class<T>);
static <T> MenuAttribute<T> of(Key, Class<T>);
T cast(Object);
Key key();
Class<T> type();
```

### MenuOptionTarget

`menu.MenuOptionTarget` (interface). What a `MenuOption` may add to a menu while it is loaded, for every kind of menu (chest menus, dialogs, Bedrock forms).

```java
MenuOptionTarget conditionalName(ConditionalName);
<T> MenuOptionTarget attribute(MenuAttribute<T>, T);
```

### MenuContext

`menu.context.MenuContext` (interface). Where actions and requirements run: the player, the menu and the open view when there is one, the button, the placeholders and why they run.

```java
Player player();
MenuPlugin plugin();
Placeholders placeholders();
Menu menu();
Optional<MenuView> view();
MenuHistory history();
Button button();
MenuTrigger trigger();
MenuContext withButton(Button);
MenuContext withPlaceholders(Placeholders);
MenuContext withPlayer(Player);
MenuContext withTrigger(MenuTrigger);
static MenuContext of(MenuView, Player, Button, Placeholders, MenuTrigger);
static MenuContext.Builder builder(Player, MenuPlugin);
```

### MenuContext.Builder

`menu.context.MenuContext.Builder` (class). Builds a `MenuContext`.

```java
MenuContext.Builder placeholders(Placeholders);
MenuContext.Builder menu(Menu);
MenuContext.Builder view(MenuView);
MenuContext.Builder history(MenuHistory);
MenuContext.Builder button(Button);
MenuContext.Builder trigger(MenuTrigger);
MenuContext build();
```

### MenuTrigger

`menu.context.MenuTrigger` (enum). What made actions or requirements run.

Values: `CLICK`, `OPEN`, `CLOSE`, `RENDER`, `DIALOG`, `BEDROCK`, `COMMAND`, `ITEM`, `ANIMATION`, `ANVIL_TEXT`, `ANTI_DUPE`, `OTHER`.

### MenuOpenRequest

`menu.open.MenuOpenRequest` (record). Everything needed to open a menu: who, which menu, which page, the history the menu gets, why it is opened and the values given to this opening (`OpenData`).

```java
new MenuOpenRequest(Player, Menu, int, MenuHistory, OpenCause, OpenData);
new MenuOpenRequest(Player, Menu, int, MenuHistory, OpenCause);
static MenuOpenRequest of(Player, Menu);
static MenuOpenRequest.Builder builder(Player, Menu);
MenuOpenRequest withMenu(Menu);
MenuOpenRequest withPage(int);
MenuOpenRequest withHistory(MenuHistory);
MenuOpenRequest withCause(OpenCause);
MenuOpenRequest withData(OpenData);
MenuOpenRequest.Builder toBuilder();
Player player();
Menu menu();
int page();
MenuHistory history();
OpenCause cause();
OpenData data();
```

### MenuOpenRequest.Builder

`menu.open.MenuOpenRequest.Builder` (class). Builds a `MenuOpenRequest`.

```java
MenuOpenRequest.Builder menu(Menu);
MenuOpenRequest.Builder page(int);
MenuOpenRequest.Builder history(MenuHistory);
MenuOpenRequest.Builder cause(OpenCause);
MenuOpenRequest.Builder data(OpenData);
MenuOpenRequest.Builder data(String, String);
MenuOpenRequest build();
```

### OpenCause

`menu.open.OpenCause` (record). Why a menu is opened.

```java
static OpenCause OPEN;
static OpenCause REFRESH;
static OpenCause PAGE;
static OpenCause BACK;
static OpenCause HOME;
static OpenCause RELOAD;
new OpenCause(Key);
static OpenCause of(Key);
boolean keepsTheMenu();
Key key();
```

### OpenData

`menu.open.OpenData` (record). Values given to one opening of a menu, such as the target player or the selected home.

```java
static String PLACEHOLDER_PREFIX;
new OpenData(Map<String, String>, Map<String, String>);
static OpenData empty();
static OpenData of(Map<String, String>);
static OpenData.Builder builder();
String value(String);
OpenData with(String, String);
boolean isEmpty();
OpenData.Builder toBuilder();
Map<String, String> state();
```

### OpenData.Builder

`menu.open.OpenData.Builder` (class). Builds an `OpenData`.

```java
OpenData.Builder value(String, String);
OpenData.Builder state(String, String);
OpenData build();
```

### OpenResult

`menu.open.OpenResult` (enum). What came of a `MenuOpenRequest`.

Values: `OPENED`, `OPENING`, `DENIED`, `CANCELLED`, `FAILED`.

```java
boolean isSuccess();
```

### MenuSettings

`menu.option.MenuSettings` (class). The settings a menu changes for itself, written in the `settings` section of its file with the paths of `config.yml`; the settings of an addon go in a section named after its plugin, in lower case.

```java
static String SECTION;
static MenuSettings EMPTY;
static MenuSettings read(ConfigurationSection, Collection<? extends Setting<?>>);
static MenuSettings read(ConfigurationSection, Map<String, ? extends Collection<? extends Setting<?>>>);
void write(ConfigurationSection);
void write(ConfigurationSection, Function<Setting<?>, String>);
<T> MenuSettings with(Setting<T>, T);
MenuSettings withAll(MenuSettings);
MenuSettings without(Setting<?>);
<T> Optional<T> get(Setting<T>);
<T> T resolve(Setting<T>, SettingsView);
<T> T resolve(Setting<T>);
Set<Setting<?>> overridden();
boolean isEmpty();
```

### ClearedInventory

`menu.saved.ClearedInventory` (record). The inventory of a player emptied by a `clear-inventory` menu, as kept in the player's own data until it is given back.

```java
new ClearedInventory(Key, boolean, Set<Integer>, int, String, Instant);
Key mode();
boolean stored();
Set<Integer> slots();
int stashed();
String server();
Instant time();
```

### LeaveReason

`menu.saved.LeaveReason` (enum). Why a player's inventory is given back, see `ClearedInventoryService#leave`.

Values: `CLOSED`, `SWITCH`, `OPEN_FAILED`, `QUIT`, `DEATH`, `SHUTDOWN`, `RECOVERY`.

### MenuHistory

`menu.session.MenuHistory` (class). The menus a player came through before the one they see, oldest first.

```java
static MenuHistory empty();
static MenuHistory of(List<MenuHistory.Entry>);
MenuHistory push(Menu, int);
MenuHistory push(Menu, int, OpenData);
MenuHistory pop();
Optional<MenuHistory.Entry> last();
Optional<MenuHistory.Entry> first();
MenuHistory replace(Menu, Menu);
boolean contains(Menu);
List<MenuHistory.Entry> entries();
List<Menu> menus();
int size();
boolean isEmpty();
Iterator<MenuHistory.Entry> iterator();
```

### MenuHistory.Entry

`menu.session.MenuHistory.Entry` (record). A menu the player came through, the page they were on and the values it was opened with.

```java
new Entry(Menu, int, OpenData);
new Entry(Menu, int);
Menu menu();
int page();
OpenData data();
```

### MenuSession

`menu.session.MenuSession` (interface). Everything zMenu keeps about one player's menus: the menu they see, its page and the menus they came through.

```java
UUID playerId();
MenuHistory history();
Optional<Menu> currentMenu();
Optional<MenuView> currentView();
int page();
int maxPage();
OpenData data();
MenuHistory historyForNextMenu();
```

### ContainerMenu.Builder

`menu.type.ContainerMenu.Builder` (interface). Builds a `ContainerMenu`.

```java
MenuType menuType();
ContainerMenu.Builder key(Key);
ContainerMenu.Builder name(String);
ContainerMenu.Builder translatedNames(Map<String, String>);
ContainerMenu.Builder size(int);
int size();
ContainerMenu.Builder file(File);
ContainerMenu.Builder buttons(List<Button>);
List<Button> buttons();
ContainerMenu.Builder patterns(List<Pattern>);
ContainerMenu.Builder fillItem(FillItem);
ContainerMenu.Builder updateInterval(int);
ContainerMenu.Builder clearInventory(boolean);
ContainerMenu.Builder clearInventoryMode(ClearInventoryMode);
ContainerMenu.Builder cancelItemPickup(boolean);
ContainerMenu.Builder centerName(boolean);
ContainerMenu.Builder preventClose(boolean);
ContainerMenu.Builder settings(MenuSettings);
ContainerMenu.Builder targetPlayerNamePlaceholder(String);
ContainerMenu.Builder openRequirement(Requirement);
ContainerMenu.Builder openWithItem(OpenWithItem);
ContainerMenu.Builder openActions(List<Action>);
ContainerMenu.Builder closeActions(List<Action>);
ContainerMenu.Builder replacement(InventoryReplacement);
ContainerMenu.Builder titleAnimation(TitleAnimation);
ContainerMenu.Builder openAnimation(SlotAnimationSettings);
ContainerMenu.Builder closeAnimation(SlotAnimationSettings);
ContainerMenu build();
MenuOptionTarget attribute(MenuAttribute, Object);
```

### FillItem

`menu.type.FillItem` (record). The item put in every slot of a chest menu before its buttons.

```java
new FillItem(MenuItem, boolean);
void serialize(ConfigurationSection);
MenuItem item();
boolean useCache();
```

### MenuType

`menu.type.MenuType` (interface). A kind of chest-like menu, registered in `Registries.MENU_TYPE`.

```java
InventoryType inventoryType();
void load(LoadContext, ContainerMenu.Builder);
```

### CloseReason

`menu.view.CloseReason` (enum). Why a `MenuView` closed.

Values: `CLOSED`, `SWITCH`, `DEATH`, `QUIT`, `OPEN_FAILED`.

```java
boolean leavesTheMenus();
```

### SlotRef

`menu.view.SlotRef` (record). A slot of a view: in the menu, or in the player inventory under it.

```java
new SlotRef(boolean, int);
static SlotRef menu(int);
static SlotRef player(int);
static SlotRef of(boolean, int);
boolean playerInventory();
int index();
```

### ViewState

`menu.view.ViewState` (enum). Where a `MenuView` is in its life.

Values: `OPENING`, `OPEN`, `CLOSED`.

## Buttons

### ButtonOptionType

`button.ButtonOptionType` (record). A `ButtonOption` registered in `Registries.BUTTON_OPTION`.

```java
new ButtonOptionType(Key, Plugin, Class<? extends ButtonOption>);
static ButtonOptionType of(Plugin, Class<? extends ButtonOption>);
Key key();
Plugin plugin();
Class<? extends ButtonOption> optionClass();
```

## Items

### ItemStackService

`item.ItemStackService` (interface). Reads, converts and compares the items of zMenu.

```java
MenuItem load(YamlConfiguration, String, File);
MenuItem load(File, Map<String, Object>);
MenuItemBuilder newItem();
MenuItemStackConversion fromItemStack(ItemStack);
String serialize(ItemStack);
ItemStack deserialize(String);
ItemStack applyPlayerHead(ItemStack, Button, Player, Placeholders);
ItemStack applyPlayerHead(ItemStack, String);
Optional<ItemStackSimilar> getVerification(String);
```

### MenuItemBuilder

`item.MenuItemBuilder` (interface). Builds a `MenuItem`: from `ItemStackService#newItem()` for a new item, or `MenuItem#toBuilder()` for a copy of an existing one.

```java
MenuItemBuilder material(String);
MenuItemBuilder material(Material);
MenuItemBuilder targetPlayer(String);
MenuItemBuilder amount(String);
MenuItemBuilder amountType(AmountType);
MenuItemBuilder url(String);
MenuItemBuilder data(String);
MenuItemBuilder durability(int);
MenuItemBuilder durability(String);
MenuItemBuilder potion(Potion);
MenuItemBuilder lore(List<String>);
MenuItemBuilder flags(List<ItemFlag>);
MenuItemBuilder displayName(String);
MenuItemBuilder glowing(boolean);
MenuItemBuilder modelId(String);
MenuItemBuilder modelId(int);
MenuItemBuilder enchantments(Map<Enchantment, Integer>);
MenuItemBuilder attributes(List<AttributeWrapper>);
MenuItemBuilder attributeMergeStrategy(AttributeMergeStrategy);
MenuItemBuilder banner(Banner);
MenuItemBuilder firework(Firework);
MenuItemBuilder leatherArmor(LeatherArmor);
MenuItemBuilder tooltipStyle(String);
MenuItemBuilder translatedDisplayName(Map<String, String>);
MenuItemBuilder translatedLore(Map<String, List<String>>);
MenuItemBuilder displayNameTemplate(Template);
MenuItemBuilder loreTemplate(TemplateList);
MenuItemBuilder maxStackSize(int);
MenuItemBuilder maxDamage(int);
MenuItemBuilder damage(int);
MenuItemBuilder repairCost(int);
MenuItemBuilder unbreakableEnabled(Boolean);
MenuItemBuilder unbreakableShowInTooltip(Boolean);
MenuItemBuilder fireResistant(Boolean);
MenuItemBuilder hideTooltip(Boolean);
MenuItemBuilder hideAdditionalTooltip(Boolean);
MenuItemBuilder enchantmentGlint(Boolean);
MenuItemBuilder enchantmentShowInTooltip(Boolean);
MenuItemBuilder attributeShowInTooltip(Boolean);
MenuItemBuilder trimConfiguration(TrimConfiguration);
MenuItemBuilder itemRarity(MenuItemRarity);
MenuItemBuilder centerLore(boolean);
MenuItemBuilder centerName(boolean);
MenuItemBuilder loreWrap(int);
MenuItemBuilder loreType(LoreType);
MenuItemBuilder itemModel(NamespacedKey);
MenuItemBuilder itemModel(String);
MenuItemBuilder equippedModel(String);
MenuItemBuilder clearDefaultAttributes(boolean);
MenuItemBuilder component(ItemComponent);
MenuItem build();
```

### StaticCheck

`item.StaticCheck` (class). Whether what goes into a built item is the same for every player and every build: no placeholder, no value tag, no nested item that depends on the player.

```java
static boolean fieldsStatic(Object);
static boolean isStatic(Object);
```

### RemovalSource

`item.dupe.RemovalSource` (enum). What a player did with a menu item outside its menu, when zMenu removed it.

Values: `INTERACT`, `INTERACT_ENTITY`, `PLACE`, `CONSUME`, `DROP`, `PICKUP`, `SWAP`, `CLICK`.

```java
String id();
```

## Dialogs and canvases

### DialogActionLoader

`dialog.DialogActionLoader` (interface). Reads an action of a dialog button from its configuration; its key is the `type` the action is written with.

```java
ZDialogAction load(MenuPlugin, YamlConfiguration, String, File);
```

### Canvas

`dialog.builder.Canvas` (class). Starts the elements of a canvas, for `CanvasBodyBuilder#add(CanvasElementBuilder)`.

```java
static CanvasElementBuilder element(String, String);
static CanvasElementBuilder panel(String);
static CanvasElementBuilder image(String);
static CanvasElementBuilder text(String);
static CanvasElementBuilder button(String);
static CanvasElementBuilder item(String);
static CanvasElementBuilder row(String);
static CanvasElementBuilder column(String);
static CanvasElementBuilder list(String);
```

### CanvasBodyBuilder

`dialog.builder.CanvasBodyBuilder` (class). A canvas in the body of a dialog (`type: dialog-canvas`): its size, its fallback text and its elements, built with `Canvas`.

```java
static CanvasBodyBuilder builder(int, int);
CanvasBodyBuilder fallback(String...);
CanvasBodyBuilder add(CanvasElementBuilder);
```

### CanvasElementBuilder

`dialog.builder.CanvasElementBuilder` (class). An element of a canvas, made by `Canvas`: its name, its `type` and its keys.

```java
String name();
CanvasElementBuilder at(int, int);
CanvasElementBuilder size(int, int);
CanvasElementBuilder text(String);
CanvasElementBuilder glyph(String);
CanvasElementBuilder texture(String);
CanvasElementBuilder border(int);
CanvasElementBuilder hover(String...);
CanvasElementBuilder actions(List<? extends Map<String, ?>>);
CanvasElementBuilder refresh(boolean);
CanvasElementBuilder item(Map<String, ?>);
CanvasElementBuilder fromEntry();
CanvasElementBuilder source(String);
CanvasElementBuilder perPage(int);
CanvasElementBuilder slot(int, int);
CanvasElementBuilder gap(int);
CanvasElementBuilder filter(String);
CanvasElementBuilder filterOn(String);
CanvasElementBuilder emptyText(String);
CanvasElementBuilder template(CanvasElementBuilder);
CanvasElementBuilder previous(int, int, int, int, String);
CanvasElementBuilder next(int, int, int, int, String);
CanvasElementBuilder add(CanvasElementBuilder);
```

### DialogBuilder

`dialog.builder.DialogBuilder` (class). A dialog written in code, as the YAML section of a dialog file.

```java
static DialogBuilder of(String, String);
static DialogBuilder notice(String);
static DialogBuilder confirmation(String);
static DialogBuilder multiAction(String);
DialogBuilder externalTitle(String);
DialogBuilder canCloseWithEscape(boolean);
DialogBuilder afterAction(String);
DialogBuilder openActions(List<? extends Map<String, ?>>);
DialogBuilder closeActions(List<? extends Map<String, ?>>);
DialogBuilder body(String, SectionBuilder<?>);
DialogBuilder canvas(CanvasBodyBuilder);
DialogBuilder input(String, SectionBuilder<?>);
DialogBuilder notice(UnaryOperator<DialogButtonBuilder>);
DialogBuilder yes(UnaryOperator<DialogButtonBuilder>);
DialogBuilder no(UnaryOperator<DialogButtonBuilder>);
DialogBuilder action(String, UnaryOperator<DialogButtonBuilder>);
DialogBuilder exitButton(UnaryOperator<DialogButtonBuilder>);
```

### DialogButtonBuilder

`dialog.builder.DialogButtonBuilder` (class). A button of a dialog footer (`notice`, `confirmation.yes`, a `multi-actions` entry, `exit-button`): a label, a tooltip, a width and zMenu actions run on a click (`custom-click`).

```java
static DialogButtonBuilder builder();
DialogButtonBuilder label(String);
DialogButtonBuilder tooltip(String);
DialogButtonBuilder width(int);
DialogButtonBuilder actions(List<? extends Map<String, ?>>);
```

### SectionBuilder

`dialog.builder.SectionBuilder` (abstract class). Writes a YAML section, key by key, in the order the keys are set.

```java
new SectionBuilder();
B self();
B set(String, Object);
Object get(String);
void writeTo(ConfigurationSection);
Map<String, Object> toMap();
YamlConfiguration toSection();
String toYaml();
```

### DialogCanvasBody

`dialog.button.body.DialogCanvasBody` (class). A dialog body drawing images and text at pixel positions, type `dialog-canvas`.

```java
static int LINE_HEIGHT;
static int TEXT_PADDING;
static int BODY_SPACING;
static int ITEM_SIZE;
new DialogCanvasBody(CanvasValue<Integer>, CanvasValue<Integer>, List<CanvasElement>, List<String>);
List<DialogCanvasBody.RealItem> getRealItems();
List<CanvasElement> getElements();
boolean hasClickableElements();
CanvasValue<Integer> getCanvasWidth();
CanvasValue<Integer> getCanvasHeight();
boolean isStatic();
void useLines(GeneratedPack, int[], int[]);
```

### DialogCanvasBody.RealItem

`dialog.button.body.DialogCanvasBody.RealItem` (record). An element drawn as a real item.

```java
new RealItem(String, RealItemElement, int, int);
Key model();
RealItemPose pose();
String name();
RealItemElement element();
int dx();
int dy();
```

### CanvasBuilder

`dialog.canvas.CanvasBuilder` (interface). Draws images and text at pixel positions, then turns them into the component of a dialog `plain_message` body.

```java
int width();
int height();
CanvasBuilder line(int);
CanvasBuilder glyph(ResolvedGlyph, int, int);
boolean hasGlyph(ResolvedGlyph, int);
CanvasBuilder text(Component, String, int, int);
CanvasBuilder text(Component, String, int, int, int, HAlign);
CanvasBuilder inline(Component, double, int, int);
CanvasBuilder area(int, int, int, int, ClickEvent, HoverEventSource<?>);
List<Component> wrap(Component, String, int, boolean, int, boolean);
double measure(Component, String);
Component build();
int bodyWidth();
```

### CanvasCondition

`dialog.canvas.CanvasCondition` (interface). A condition of a canvas, such as the `visible` key of an element or the `enabled` key of a widget, read with `CanvasManager#condition(String)`.

```java
String raw();
boolean test(CanvasRenderContext);
```

### CanvasElement

`dialog.canvas.CanvasElement` (interface). One thing drawn on a canvas: an image, a text, a button...

```java
String name();
void collectVariants(CanvasVariants);
boolean isClickable();
boolean isStatic();
void render(CanvasRenderContext, CanvasBuilder);
void renderOverlay(CanvasRenderContext, CanvasBuilder);
boolean hasOverlay();
```

### CanvasElementLoader

`dialog.canvas.CanvasElementLoader` (interface). Reads one type of canvas element, selected by the `type` key of the element.

```java
CanvasElement load(MenuPlugin, String, ConfigurationSection, String);
```

### CanvasLayoutable

`dialog.canvas.CanvasLayoutable` (interface). A canvas element that a `row` or `column` layout can place.

```java
int preferredWidth(Function<String, Optional<ResolvedGlyph>>);
int preferredHeight(Function<String, Optional<ResolvedGlyph>>);
CanvasElement placed(int, int, int, int);
```

### CanvasManager

`dialog.canvas.CanvasManager` (interface). Draws dialog canvases: images, text and click areas placed at pixel positions inside a dialog `plain_message` body, using fonts zMenu generates into a resource pack.

```java
Optional<ResolvedGlyph> resolveGlyph(String);
CanvasBuilder newCanvas(int, int);
CanvasBuilder newCanvas(int, int, Player);
ClickEvent callback(Player, Consumer<Player>);
ClickEvent click(CanvasRenderContext, String, Predicate<Player>);
boolean hasClickHandlers(CanvasRenderContext, String);
boolean change(Player, DialogInventory, String, String, String, String);
void resetClicks(Player);
Optional<CanvasElementLoader> getElementLoader(String);
void regenerate(String);
Optional<GeneratedPack> generateForPackBuild(String);
Optional<GeneratedPack> getGeneratedPack();
Optional<CanvasPackTarget> getActiveTarget();
boolean canSeeCanvas(Player);
Player viewer(Player);
Optional<Key> realItemModel(Key, int, int);
Optional<Key> realItemModel(Key, int, int, RealItemPose);
boolean drawsRealItems(Player);
void reportResourcePack(UUID, UUID, boolean);
Optional<Boolean> getResourcePackStatus(UUID);
boolean isBedrockPlayer(Player);
Map<String, List<String>> getProblems();
CanvasStateService getStateService();
void reopen(Player, String);
CanvasCondition condition(String);
Path getResourcePackFolder();
```

### CanvasPackTarget

`dialog.canvas.CanvasPackTarget` (interface). Delivers the generated canvas files to players, usually by adding them to the resource pack another plugin builds and hosts (Nexo, ItemsAdder, CraftEngine).

```java
boolean isAvailable();
boolean install(GeneratedPack);
void requestRebuild();
String rebuildHint();
boolean supportsOverlays();
Optional<byte[]> readPackFile(String);
Optional<byte[]> readPackFile(String, int, int);
```

### CanvasRenderContext

`dialog.canvas.CanvasRenderContext` (record). What an element needs to draw itself for one player.

```java
new CanvasRenderContext(MenuPlugin, CanvasManager, Player, MenuView, MetaUpdater, Placeholders, DialogInventory);
new CanvasRenderContext(MenuPlugin, CanvasManager, Player, MenuView, MetaUpdater, Placeholders, DialogInventory, Map<String, String>, Set<String>, Map<String, String>, CanvasScope);
OpenData data();
CanvasRenderContext withEntry(String, CanvasEntry, int);
ClickEvent click(String, Predicate<Player>);
boolean hasClickHandlers(String);
MenuContext menuContext(Player, Placeholders);
CanvasRenderContext with(Map<String, String>);
String resolve(String);
Component format(String);
Component format(String, boolean);
static String resolveEscaped(String, UnaryOperator<String>);
MenuPlugin plugin();
CanvasManager canvasManager();
Player player();
MenuView engine();
MetaUpdater metaUpdater();
Placeholders placeholders();
DialogInventory dialog();
Map<String, String> resolved();
Set<String> local();
Map<String, String> localResolved();
CanvasScope scope();
```

### CanvasScope

`dialog.canvas.CanvasScope` (class). What one drawing of a canvas shares between its elements: a cache for values computed once per drawing (the entries of a list, asked of their source once although the list draws twice), and the list entry an element is drawn for.

```java
static CanvasScope create();
CanvasScope withEntry(String, CanvasEntry);
<T> T cached(Object, Supplier<T>);
Optional<String> list();
Optional<CanvasEntry> entry();
```

### CanvasSections

`dialog.canvas.CanvasSections` (class). Checks shared by the canvas element loaders, with the error messages of the built-in elements.

```java
static void rejectUnknownKeys(ConfigurationSection, Set<String>, String, String);
static int requireInt(ConfigurationSection, String, String, String);
static String requireString(ConfigurationSection, String, String, String);
static String texture(String);
static DialogException error(String, String, String);
```

### CanvasStateService

`dialog.canvas.CanvasStateService` (interface). The state of the widgets of dialog canvases: values by player, dialog file name and key, kept in memory only.

```java
static boolean isValidKey(String);
String get(UUID, String, String);
void set(UUID, String, String, String, CanvasStateService.Keep);
void remove(UUID, String, String);
Map<String, String> all(UUID, String);
Map<String, Map<String, String>> all(UUID);
void markReopen(UUID, String);
void cancelReopen(UUID, String);
void onOpen(UUID, String);
void clear(UUID);
void clearAll();
```

### CanvasStateService.Keep

`dialog.canvas.CanvasStateService.Keep` (enum). How long a value is kept.

Values: `OPEN`, `SESSION`.

```java
static CanvasStateService.Keep parse(String);
```

### CanvasValue

`dialog.canvas.CanvasValue` (class). A value of a canvas key that may hold placeholders: zMenu placeholders, then PlaceholderAPI, are resolved for each player when the canvas is drawn, and the result is read as the key's type.

```java
static <T> CanvasValue<T> of(T);
static CanvasValue<Integer> number(ConfigurationSection, String, int, int, int, String);
static CanvasValue<String> text(ConfigurationSection, String, String, String);
static CanvasValue<Boolean> bool(ConfigurationSection, String, boolean, String);
static <E extends Enum<E>> CanvasValue<E> enumeration(ConfigurationSection, String, Class<E>, E, String);
static CanvasValue<Key> key(ConfigurationSection, String, Key, String);
boolean isPlaceholder();
T fixed();
T fallback();
T fixedOrFallback();
String raw();
T resolve(CanvasRenderContext);
void serialize(ConfigurationSection, String);
```

### CanvasVariants

`dialog.canvas.CanvasVariants` (interface). Collects what the resource pack must contain for a canvas to be drawn.

```java
void glyph(ResolvedGlyph, int);
void text(String, int);
void area(int, int, int);
ResolvedGlyph resolve(String);
int canvasWidth();
void realItem(Key, int, int);
void realItem(Key, int, int, RealItemPose);
int canvasHeight();
Collection<ResolvedGlyph> entryIcons();
void entryIcon(ResolvedGlyph, int);
void beginOverlay();
void endOverlay();
```

### GeneratedPack

`dialog.canvas.GeneratedPack` (interface). The files the canvas manager generated for the canvases of the loaded dialogs.

```java
Path assets();
Path zip();
String sha1();
String contentHash();
boolean changed();
boolean isEmpty();
List<PackOverlay> overlays();
Path packFolder();
String mcmeta();
```

### GlyphCell

`dialog.canvas.GlyphCell` (record). One cell of a bitmap texture that a canvas can draw: a whole image, or one cell of a grid of images sharing a texture.

```java
new GlyphCell(Key, int, int, int, int, int, int, int, int, Key, String, int);
int advance();
boolean hasNativeGlyph();
int nativeY();
static int advance(int, int, int);
GlyphCell withHeight(int);
Key texture();
int gridColumns();
int gridRows();
int column();
int row();
int cellWidth();
int cellHeight();
int height();
int inkWidth();
Key nativeFont();
String nativeChar();
int nativeAscent();
```

### GlyphProvider

`dialog.canvas.GlyphProvider` (interface). Resolves the images of one source for canvases: zMenu's own textures, vanilla textures, or the glyphs of a plugin such as Nexo, ItemsAdder or CraftEngine.

```java
boolean isAvailable();
Optional<ResolvedGlyph> resolve(String);
Optional<BufferedImage> readTexture(Key);
void reload();
```

### HAlign

`dialog.canvas.HAlign` (enum). The horizontal alignment of text inside its box.

Values: `LEFT`, `CENTER`, `RIGHT`.

```java
double offset(double, double);
static HAlign parse(String);
```

### PackOverlay

`dialog.canvas.PackOverlay` (record). An overlay of the generated pack: files that only clients of some resource pack formats load, over the base files.

```java
new PackOverlay(String, int, int, int, int, Path);
String directory();
int minMajor();
int minMinor();
int maxMajor();
int maxMinor();
Path folder();
```

### RealItemElement

`dialog.canvas.RealItemElement` (interface). An element of a canvas that can be drawn as a real item: the client draws the item itself, exact and animated, instead of a baked icon.

```java
static Key EMPTY_ITEM_MODEL;
Key realItemModel();
boolean isRealItem();
RealItemPose realItemPose();
int realItemX();
int realItemY();
ItemStack realItemStack(CanvasRenderContext);
static boolean isDrawn(CanvasRenderContext, String);
```

### RealItemPose

`dialog.canvas.RealItemPose` (record). How a real item is drawn: its size and the angle it is seen from.

```java
static int MIN_SIZE;
static int MAX_SIZE;
static RealItemPose DEFAULT;
new RealItemPose(int, List<Integer>);
boolean isDefault();
String suffix();
int size();
List<Integer> rotation();
```

### ResolvedGlyph

`dialog.canvas.ResolvedGlyph` (record). An image a canvas can draw, resolved from a reference such as `nexo:menu_items` by its `GlyphProvider`.

```java
new ResolvedGlyph(String, List<GlyphCell>, boolean);
List<List<GlyphCell>> rows();
int rowHeight();
int[] cellOffsets(List<GlyphCell>);
boolean hasNativeGlyph();
int nativeY();
int advance();
int visualWidth();
int height();
ResolvedGlyph withHeight(int);
String reference();
List<GlyphCell> cells();
boolean animated();
```

### CanvasEntry

`dialog.canvas.source.CanvasEntry` (record). One entry of a `CanvasSource`.

```java
new CanvasEntry(String, Map<String, String>, ItemStack, String);
static CanvasEntry of(String);
static CanvasEntry of(String, Map<String, String>);
static CanvasEntry.Builder builder(String);
String field(String);
ItemStack item();
String id();
Map<String, String> fields();
String icon();
```

### CanvasEntry.Builder

`dialog.canvas.source.CanvasEntry.Builder` (class). Builds a `CanvasEntry`.

```java
CanvasEntry.Builder field(String, String);
CanvasEntry.Builder field(String, Object);
CanvasEntry.Builder item(ItemStack);
CanvasEntry.Builder icon(String);
CanvasEntry build();
```

### CanvasIcons

`dialog.canvas.source.CanvasIcons` (record). The icons the items of a `CanvasSource` can draw.

```java
new CanvasIcons(boolean, Set<String>);
static CanvasIcons none();
static CanvasIcons allItems();
static CanvasIcons of(Collection<String>);
CanvasIcons plus(Collection<String>);
boolean vanillaItems();
Set<String> glyphs();
```

### CanvasListQuery

`dialog.canvas.source.CanvasListQuery` (record). What a `CanvasSource` is asked for.

```java
new CanvasListQuery(Player, OpenData, CanvasRenderContext, String, int, int);
Player player();
OpenData data();
CanvasRenderContext context();
String filter();
int page();
int perPage();
```

### CanvasListSource

`dialog.canvas.source.CanvasListSource` (interface). A source giving every entry: zMenu keeps the ones matching the list's `filter` and shows them a page at a time.

```java
List<CanvasEntry> entries(CanvasListQuery);
```

### CanvasPage

`dialog.canvas.source.CanvasPage` (record). One page of a `CanvasPagedSource`.

```java
new CanvasPage(List<CanvasEntry>, int);
List<CanvasEntry> entries();
int total();
```

### CanvasPagedSource

`dialog.canvas.source.CanvasPagedSource` (interface). A source giving one page at a time, for lists too large to build whole each time a canvas is drawn.

```java
CanvasPage page(CanvasListQuery);
```

### CanvasSource

`dialog.canvas.source.CanvasSource` (interface). Entries a plugin gives to the canvas `list` widget, by key (`source: "myhomes:homes"`).

```java
CanvasIcons icons();
```

### AbstractCanvasWidget

`dialog.canvas.widget.AbstractCanvasWidget` (abstract class). A canvas element with a state: a set of values, click areas that change the value, and visuals chosen by the value.

```java
CanvasWidgetSettings settings;
static int CLICK_ROW;
static int MAX_AREA_HEIGHT;
new AbstractCanvasWidget(CanvasWidgetSettings);
static String reference(DialogInventory);
static List<String> outside(int, int, int, int, String);
CanvasWidgetSettings settings();
boolean isEnabled(CanvasRenderContext);
Component text(CanvasRenderContext, String, String);
Component hover(CanvasRenderContext, String);
Component hover(CanvasRenderContext, String, CanvasWidgetPart);
Component hover(CanvasRenderContext, String, List<String>);
void drawText(CanvasRenderContext, CanvasBuilder, CanvasWidgetPart, String, String, int, int, int, int, int, HAlign, String);
static void collectText(CanvasVariants, CanvasWidgetPart, String, int, int, String);
static void collectTexts(CanvasVariants, List<CanvasWidgetPart>, String, int, int, String);
ClickEvent change(CanvasRenderContext, String);
ClickEvent update(CanvasRenderContext, Map<String, String>, String);
String stored(CanvasRenderContext, String);
static void coverCanvas(CanvasBuilder, ClickEvent);
static ClickEvent nothing(CanvasRenderContext);
static void coverCanvas(CanvasVariants);
void glyph(CanvasRenderContext, CanvasBuilder, String, int, int);
ResolvedGlyph glyph(CanvasVariants, String, int);
Optional<ResolvedGlyph> resolveGlyph(CanvasRenderContext, String);
ResolvedGlyph resolveGlyph(CanvasVariants, String);
```

### AbstractPagedCanvasWidget

`dialog.canvas.widget.AbstractPagedCanvasWidget` (abstract class). A widget showing one page out of several, with previous and next buttons.

```java
PageNavigation navigation;
new AbstractPagedCanvasWidget(CanvasWidgetSettings, PageNavigation);
static int page(String, int);
static CanvasRenderContext pageContext(CanvasRenderContext, int, int);
void renderNavigation(CanvasRenderContext, CanvasBuilder, int, int);
boolean canGoNext(CanvasRenderContext, int);
void collectNavigation(CanvasVariants);
```

### CanvasTextureValues

`dialog.canvas.widget.CanvasTextureValues` (record). The values a placeholder in a widget's textures can give, so one widget changes look with a state, like the `texture-values` of a panel.

```java
static CanvasTextureValues NONE;
new CanvasTextureValues(List<String>, String);
static CanvasTextureValues read(ConfigurationSection, String, String);
boolean isEmpty();
List<String> expand(String);
String fallback(String);
String resolve(CanvasRenderContext, String);
void serialize(ConfigurationSection);
String defaultValue();
```

### CanvasWidget

`dialog.canvas.widget.CanvasWidget` (interface). A canvas element that keeps a value in the canvas state (`%canvas_<key>%`) and changes it on a click.

```java
String key();
CanvasStateService.Keep keep();
String value(CanvasRenderContext);
List<String> problems(int, int);
List<CanvasElement> children();
```

### CanvasWidgetPart

`dialog.canvas.widget.CanvasWidgetPart` (record). A text or a glyph a widget draws, such as the label of a toggle or the minus button of a stepper.

```java
static CanvasWidgetPart NONE;
new CanvasWidgetPart(String, String, String, Integer, Integer, Integer, HAlign, String, List<String>);
static CanvasWidgetPart ofText(String);
static CanvasWidgetPart ofGlyph(String);
static CanvasWidgetPart read(ConfigurationSection, String, boolean, String, String);
String text(String);
String glyph(String);
String glyphDisabled(String);
int x(int);
int y(int);
int width(int);
HAlign align(HAlign);
String font(String);
CanvasWidgetPart withText(String);
boolean isSet();
CanvasWidgetPart orElse(CanvasWidgetPart);
void serialize(ConfigurationSection, String, boolean);
String text();
String glyph();
String glyphDisabled();
Integer x();
Integer y();
Integer width();
HAlign align();
String font();
List<String> hover();
```

### CanvasWidgetSettings

`dialog.canvas.widget.CanvasWidgetSettings` (record). The keys every widget accepts: `key`, `default`, `keep`, `x`, `y`, `enabled`, `hover`, `escape-placeholders`, `on-change`, `texture-values` and `texture-default`.

```java
static Set<String> KEYS;
new CanvasWidgetSettings(String, String, String, CanvasStateService.Keep, int, int, CanvasCondition, List<String>, boolean, List<Action>, CanvasTextureValues);
new CanvasWidgetSettings(String, String, String, CanvasStateService.Keep, int, int, CanvasCondition, List<String>, boolean, List<Action>);
static Set<String> keys(String...);
static CanvasWidgetSettings read(MenuPlugin, String, ConfigurationSection, String, String);
void serialize(ConfigurationSection, String, String);
String name();
String key();
String defaultValue();
CanvasStateService.Keep keep();
int x();
int y();
CanvasCondition enabled();
List<String> hover();
boolean escapePlaceholders();
List<Action> onChange();
CanvasTextureValues textures();
```

### PageNavigation

`dialog.canvas.widget.PageNavigation` (record). The previous and next buttons and the page text of a paged widget (`previous`, `next`, `page-text`).

```java
new PageNavigation(PageNavigation.Button, PageNavigation.Button, PageNavigation.PageText);
void collectVariants(CanvasVariants);
void collectVariants(CanvasVariants, CanvasTextureValues);
static PageNavigation read(ConfigurationSection, String, String);
void serialize(ConfigurationSection);
PageNavigation.Button previous();
PageNavigation.Button next();
PageNavigation.PageText pageText();
```

### PageNavigation.Button

`dialog.canvas.widget.PageNavigation.Button` (record). A button of the navigation.

```java
new Button(int, int, int, int, String, String, String, String);
int textY();
int x();
int y();
int width();
int height();
String glyph();
String glyphDisabled();
String text();
String font();
```

### PageNavigation.PageText

`dialog.canvas.widget.PageNavigation.PageText` (record). The page text: `%page%` and `%pages%`.

```java
new PageText(int, int, int, HAlign, String, String);
int x();
int y();
int width();
HAlign align();
String text();
String font();
```

### CanvasChange

`dialog.handler.CanvasChange` (interface). A change of a value of the canvas state, made by a widget or a `canvas-*` action, before it is written.

```java
Optional<String> element();
String key();
String previous();
String value();
void reject();
boolean isRejected();
```

### CanvasClick

`dialog.handler.CanvasClick` (interface). A click on an element of a canvas: a button, an item, the second click of a confirm.

```java
String element();
Optional<String> list();
Optional<CanvasEntry> entry();
void cancel();
boolean isCancelled();
void refresh();
```

### DialogHandlers

`dialog.handler.DialogHandlers` (interface). The handlers of one plugin: Java code run on clicks, changes and answers of dialogs, bound by the name of the dialog and of its element, key or button.

```java
DialogHandlers onClick(String, String, Consumer<CanvasClick>);
DialogHandlers onChange(String, String, Consumer<CanvasChange>);
DialogHandlers onResponse(String, String, Consumer<DialogResponse>);
void clear();
```

### DialogInteraction

`dialog.handler.DialogInteraction` (interface). Something a player did in a dialog: a click on its canvas, a change of a canvas value, an answer.

```java
Player player();
DialogInventory dialog();
String dialogName();
OpenData data();
String state(String);
```

### DialogResponse

`dialog.handler.DialogResponse` (interface). An answer to a dialog: a click on one of its buttons running zMenu actions (`custom-click`), with the values of its inputs.

```java
String button();
Map<String, String> inputs();
void cancel();
boolean isCancelled();
```

## Animations

### Animation

`animation.slot.Animation` (record). An animation known by a key: a file of the `animations` folder (`zmenu:`), one registered by a plugin, or the animation of an inventory (the key of the inventory).

```java
new Animation(Key, SlotAnimationSettings);
String name();
Key key();
SlotAnimationSettings settings();
```

### AnimationContext

`animation.slot.AnimationContext` (record). What a `SlotAnimation` is being asked to order, and who for.

```java
new AnimationContext(int, List<Integer>, Player, Menu, Random);
new AnimationContext(int, List<Integer>, Player, Menu);
boolean roll(float);
<T> List<T> pickSome(List<T>, int);
AnimationVariant pickVariant(List<AnimationVariant>);
MenuItem pick(List<ItemChoice>);
AnimationContext withSlots(List<Integer>);
int inventorySize();
List<Integer> slots();
Player player();
Menu inventory();
Random random();
```

### AnimationHistory

`animation.slot.AnimationHistory` (interface). Remembers which opening animations a player has already seen, so that an animation played `once` or with a cooldown is not played again too early.

```java
static String key(Menu);
void load(Player);
boolean isLoaded(Player);
void unload(UUID);
boolean hasPlayedThisSession(Player, String);
void markPlayedThisSession(Player, String);
Long getPlayedAt(Player, String);
void markPlayed(Player, String, long);
void forget(UUID, String);
```

### AnimationManager

`animation.slot.AnimationManager` (interface). Holds the named animations, so that an inventory, an action or another plugin can use one by key.

```java
Optional<Animation> getAnimation(Key);
Optional<Animation> findAnimation(String);
Collection<Animation> getAnimations();
void registerAnimation(Plugin, Animation);
void registerAnimation(Plugin, CustomAnimation);
boolean unregisterAnimation(Key);
ReloadReport loadAnimations();
long play(Player, Key, AnimationPlayback);
long play(Player, Animation, AnimationPlayback);
void stop(Player);
AnimationHistory getHistory();
```

### AnimationPlayMode

`animation.slot.AnimationPlayMode` (enum). When the opening animation of an inventory is allowed to play.

Values: `ALWAYS`, `ONCE`, `ONCE_FOREVER`.

```java
boolean isPersistent();
boolean isOnce();
boolean canPlay(Long, long, long);
static AnimationPlayMode parse(String, AnimationPlayMode);
```

### AnimationPlayback

`animation.slot.AnimationPlayback` (enum). How an animation is played on an inventory.

Values: `REVEAL`, `OVERLAY`, `CONCEAL`.

```java
boolean hidesButtons();
static AnimationPlayback parse(String, AnimationPlayback);
```

### AnimationSlots

`animation.slot.AnimationSlots` (class). Maps the slots of the menu and the slots of the player inventory into the one space an animation is laid out over.

```java
static int PLAYER_SIZE;
static int totalSize(int);
static int fromPlayer(int, int);
static int toPlayer(int, int);
static boolean isPlayer(int, int);
```

### CustomAnimation

`animation.slot.CustomAnimation` (abstract class). An animation written in code rather than in a file.

```java
new CustomAnimation(Key);
Key getKey();
SlotAnimation getAnimation();
boolean isReverse();
long getInterval();
int getSlotsPerStep();
long getDelay();
SoundOption getSound();
boolean isFreeze();
AnimationPlayMode getPlayMode();
Map<Integer, SlotAnimationGroup> getGroups();
AnimationSeed getSeed();
List<Action> getStartActions();
List<Action> getEndActions();
Requirement getRequirement();
List<TemporaryItem> getTemporaryItems();
SlotAnimationSettings toSettings();
Animation toAnimation();
SlotAnimationGroup group(SlotAnimation, long, int, long);
Map<Integer, SlotAnimationGroup> groups(int, SlotAnimationGroup...);
TemporaryItem temporaryItem(String, List<Integer>, MenuItem, AnimationAnchor, AnimationAnchor);
TemporaryItem temporaryItem(String, List<Integer>, AnimationKeyframe...);
AnimationKeyframe frame(AnimationAnchor, MenuItem, SoundOption);
AnimationKeyframe removal(AnimationAnchor, SoundOption);
List<Integer> slots(int, int);
```

### SlotAnimation

`animation.slot.SlotAnimation` (interface). Decides in which order the slots of an inventory are revealed when it opens.

```java
List<Integer> order(int, List<Integer>);
List<Integer> order(AnimationContext);
void serialize(ConfigurationSection);
```

### SlotAnimationLoader

`animation.slot.SlotAnimationLoader` (abstract class). Builds a `SlotAnimation` from the options written next to the `type` of a group.

```java
new SlotAnimationLoader(Key, Key...);
Key key();
List<Key> aliases();
SlotAnimation create(Map<String, Object>);
```

### CheckerboardSlotAnimation

`animation.slot.order.CheckerboardSlotAnimation` (class). Reveals one slot out of two first, then fills the gaps, so the inventory appears as a chequered pattern before it completes.

```java
new CheckerboardSlotAnimation();
```

### ColumnsSlotAnimation

`animation.slot.order.ColumnsSlotAnimation` (class). Reveals the slots column by column, from left to right, each column top to bottom.

```java
new ColumnsSlotAnimation();
```

### CustomSlotAnimation

`animation.slot.order.CustomSlotAnimation` (class). Reveals the slots in the order they are listed.

```java
new CustomSlotAnimation(List<Integer>);
```

### FromCenterSlotAnimation

`animation.slot.order.FromCenterSlotAnimation` (class). Reveals the slots closest to the middle of the inventory first, expanding outwards.

```java
new FromCenterSlotAnimation();
```

### HorizontalSnakeSlotAnimation

`animation.slot.order.HorizontalSnakeSlotAnimation` (class). Reveals the slots row by row, alternating the direction of each row, so the reveal snakes from the top left corner down to the bottom of the inventory.

```java
new HorizontalSnakeSlotAnimation();
```

### MatrixSlotAnimation

`animation.slot.order.MatrixSlotAnimation` (class). Reveals the slots in the order drawn in a matrix.

```java
new MatrixSlotAnimation(List<String>);
```

### RandomSlotAnimation

`animation.slot.order.RandomSlotAnimation` (class). Reveals the slots in a random order.

```java
new RandomSlotAnimation();
new RandomSlotAnimation(Random);
```

### SequentialSlotAnimation

`animation.slot.order.SequentialSlotAnimation` (class). Reveals the slots from the first to the last, left to right and row by row.

```java
new SequentialSlotAnimation();
```

### SlotGrid

`animation.slot.order.SlotGrid` (class). Helpers shared by the grid based `SlotAnimation` implementations.

```java
static int CHEST_WIDTH;
static int width(int);
static int height(int);
```

### SpiralSlotAnimation

`animation.slot.order.SpiralSlotAnimation` (class). Reveals the slots by walking the inventory in an inward spiral, starting from the top left corner and turning clockwise.

```java
new SpiralSlotAnimation();
```

### VerticalSnakeSlotAnimation

`animation.slot.order.VerticalSnakeSlotAnimation` (class). Reveals the slots column by column, alternating the direction of each column, so the reveal snakes from the top left corner across to the right of the inventory.

```java
new VerticalSnakeSlotAnimation();
```

### WaveSlotAnimation

`animation.slot.order.WaveSlotAnimation` (class). Reveals the slots as a diagonal sweep running from the top left corner to the bottom right one.

```java
new WaveSlotAnimation();
```

### AnimationAnchor

`animation.slot.settings.AnimationAnchor` (record). A point in time inside an animation, written in whichever unit suits the author.

```java
static AnimationAnchor START;
static AnimationAnchor END;
new AnimationAnchor(AnimationAnchor.Type, long, int);
static AnimationAnchor at(long);
static AnimationAnchor groupStart(int);
static AnimationAnchor groupEnd(int);
Object serialize();
static AnimationAnchor parseValue(Object);
static AnimationAnchor parse(String);
AnimationAnchor.Type type();
long millis();
int group();
```

### AnimationAnchor.Type

`animation.slot.settings.AnimationAnchor.Type` (enum). The kinds of anchor.

Values: `START`, `END`, `MILLIS`, `GROUP_START`, `GROUP_END`.

### AnimationSeed

`animation.slot.settings.AnimationSeed` (record). Where the randomness of an animation comes from.

```java
static AnimationSeed RANDOM;
new AnimationSeed(AnimationSeed.Type, long);
static AnimationSeed parse(String);
Object serialize();
Random create(UUID, String);
AnimationSeed.Type type();
long value();
```

### AnimationSeed.Type

`animation.slot.settings.AnimationSeed.Type` (enum). The kinds of seed.

Values: `RANDOM`, `PLAYER`, `FIXED`.

### AnimationVariant

`animation.slot.settings.AnimationVariant` (record). One of the animations a menu may play, and how likely it is compared to the others.

```java
new AnimationVariant(String, SlotAnimationSettings, int);
void serialize(ConfigurationSection);
String name();
SlotAnimationSettings settings();
int weight();
```

### ButtonAnimationSettings

`animation.slot.settings.ButtonAnimationSettings` (record). How a single button takes part in the opening animation of its inventory.

```java
static ButtonAnimationSettings DEFAULT;
static ButtonAnimationSettings DISABLED;
static ButtonAnimationSettings NOT_COVERABLE;
new ButtonAnimationSettings(boolean, int, long, SoundOption);
new ButtonAnimationSettings(boolean, int, long);
new ButtonAnimationSettings(boolean, int, long, SoundOption, boolean);
void serialize(ConfigurationSection, boolean);
boolean enabled();
int group();
long delay();
SoundOption sound();
boolean allowTemporaryItems();
```

### SlotAnimationGroup

`animation.slot.settings.SlotAnimationGroup` (record). How one group of slots is revealed.

```java
static long DEFAULT_INTERVAL;
new SlotAnimationGroup(SlotAnimation, long, int, long, SoundOption, boolean);
new SlotAnimationGroup(SlotAnimation, long, int, long, SoundOption);
new SlotAnimationGroup(SlotAnimation, long, int, long);
new SlotAnimationGroup(SlotAnimation, long, int, long, SoundOption, boolean, long);
void serialize(ConfigurationSection, SlotAnimationGroup);
SlotAnimation animation();
long interval();
int slotsPerStep();
long delay();
SoundOption sound();
boolean reverse();
long jitter();
```

### SlotAnimationSettings

`animation.slot.settings.SlotAnimationSettings` (record). Settings of the animation played when an inventory opens.

```java
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement, float, List<AnimationVariant>, AnimationSeed, List<Action>, List<Action>, long);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement, float, List<AnimationVariant>, AnimationSeed, List<Action>, List<Action>);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement, float, List<AnimationVariant>, AnimationSeed);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement, float, List<AnimationVariant>);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement, float);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean);
new SlotAnimationSettings(SlotAnimationGroup, boolean);
new SlotAnimationSettings(SlotAnimationGroup, Map<Integer, SlotAnimationGroup>, boolean, AnimationPlayMode, List<TemporaryItem>, Requirement, float, List<AnimationVariant>, AnimationSeed, List<Action>, List<Action>, long, List<String>);
SlotAnimationSettings withFiles(List<String>);
SlotAnimationGroup group(int);
boolean needsPersistence();
SlotAnimationGroup defaults();
Map<Integer, SlotAnimationGroup> groups();
boolean freeze();
AnimationPlayMode play();
List<TemporaryItem> temporaryItems();
Requirement requirement();
float chance();
List<AnimationVariant> variants();
AnimationSeed seed();
List<Action> startActions();
List<Action> endActions();
long cooldown();
List<String> files();
```

### ButtonIdleAnimation

`animation.slot.settings.idle.ButtonIdleAnimation` (record). An animation a button plays on its own slots for as long as the menu stays open.

```java
static long DEFAULT_INTERVAL;
new ButtonIdleAnimation(List<IdleFrame>, long, boolean, boolean);
new ButtonIdleAnimation(List<IdleFrame>, long, boolean);
new ButtonIdleAnimation(List<IdleFrame>, long, boolean, boolean, List<String>);
ButtonIdleAnimation withFiles(List<String>);
void serialize(ConfigurationSection);
static ButtonIdleAnimation of(List<MenuItem>, long, boolean, boolean);
static ButtonIdleAnimation of(List<MenuItem>, long, boolean);
List<MenuItem> items();
IdleFrame frame(int);
IdleFrame frame(int, Random);
MenuItem item(int);
MenuItem item(int, Random);
boolean isOver(int);
List<IdleFrame> frames();
long interval();
boolean loop();
boolean random();
List<String> files();
```

### IdleFrame

`animation.slot.settings.idle.IdleFrame` (record). One step of a `ButtonIdleAnimation`.

```java
new IdleFrame(MenuItem);
new IdleFrame(MenuItem, long, SoundOption);
long duration(long);
void serialize(ConfigurationSection);
MenuItem item();
long duration();
SoundOption sound();
```

### AnimationKeyframe

`animation.slot.settings.item.AnimationKeyframe` (record). One moment in the life of a `TemporaryItem`: what it looks like from then on, or the moment it goes away.

```java
new AnimationKeyframe(AnimationAnchor, MenuItem, SoundOption, float);
new AnimationKeyframe(AnimationAnchor, MenuItem, SoundOption);
new AnimationKeyframe(AnimationAnchor, MenuItem, SoundOption, float, List<ItemChoice>);
boolean isRemoval();
void serialize(ConfigurationSection);
AnimationAnchor at();
MenuItem item();
SoundOption sound();
float chance();
List<ItemChoice> choices();
```

### ItemChoice

`animation.slot.settings.item.ItemChoice` (record). One of the items a keyframe may display, and how likely it is compared to the others.

```java
new ItemChoice(MenuItem);
new ItemChoice(MenuItem, int);
void serialize(ConfigurationSection);
MenuItem item();
int weight();
```

### TemporaryItem

`animation.slot.settings.item.TemporaryItem` (record). An item that exists only while the opening animation plays.

```java
new TemporaryItem(String, List<Integer>, List<AnimationKeyframe>, float, boolean, int);
new TemporaryItem(String, List<Integer>, List<AnimationKeyframe>, float, boolean);
new TemporaryItem(String, List<Integer>, List<AnimationKeyframe>, float);
new TemporaryItem(String, List<Integer>, List<AnimationKeyframe>);
new TemporaryItem(String, List<Integer>, List<AnimationKeyframe>, float, boolean, int, boolean);
void serialize(ConfigurationSection);
String name();
List<Integer> slots();
List<AnimationKeyframe> frames();
float chance();
boolean chancePerSlot();
int count();
boolean useCache();
```

## Commands

### RegisteredCommand

`command.RegisteredCommand` (record). A command registered by the `CommandManager`: a command file's command, or one an addon registered from code.

```java
new RegisteredCommand(Plugin, CommandNodeDefinition, File);
String name();
Plugin plugin();
CommandNodeDefinition definition();
File file();
```

### CommandArgumentType

`command.argument.CommandArgumentType` (interface). A type a command argument can have in a command file (`type: player`, `type: integer`...), registered in `Registries.COMMAND_ARGUMENT_TYPE`.

```java
static CommandArgumentType of(String, Function<ConfigurationSection, ArgumentType<?>>, SimpleCommandArgumentType.Reader);
String getType();
ArgumentType<?> createArgumentType(ConfigurationSection);
CommandArgumentValue read(CommandContext<CommandSourceStack>, String);
Key key();
```

### CommandArgumentValue

`command.argument.CommandArgumentValue` (record). The value of a parsed command argument.

```java
new CommandArgumentValue(Object, String);
static CommandArgumentValue of(String);
Object value();
String text();
```

### SimpleCommandArgumentType

`command.argument.SimpleCommandArgumentType` (class). A `CommandArgumentType` made of a factory and a reader, built with `CommandArgumentType.of(...)`.

```java
new SimpleCommandArgumentType(String, Function<ConfigurationSection, ArgumentType<?>>, SimpleCommandArgumentType.Reader);
```

### SimpleCommandArgumentType.Reader

`command.argument.SimpleCommandArgumentType.Reader` (interface). Reads the value of a parsed argument, see `CommandArgumentType#read`.

```java
CommandArgumentValue read(CommandContext<CommandSourceStack>, String);
```

### CommandArgumentDefinition

`command.node.CommandArgumentDefinition` (record). A positional argument of a command node.

```java
new CommandArgumentDefinition(String, CommandArgumentType, ConfigurationSection, boolean, String, Map<String, String>, CommandExecution, boolean);
new CommandArgumentDefinition(String, CommandArgumentType, ConfigurationSection, boolean, String, Map<String, String>);
String name();
CommandArgumentType type();
ConfigurationSection options();
boolean optional();
String defaultValue();
Map<String, String> suggestions();
CommandExecution executes();
boolean mainExecutes();
```

### CommandExecution

`command.node.CommandExecution` (record). What a command node does when it runs: run `requirements` (each runs its success or deny actions, without stopping the command), run `actions`, then open `inventory`.

```java
new CommandExecution(String, List<Action>, List<Requirement>);
String inventory();
List<Action> actions();
List<Requirement> requirements();
```

### CommandFlagDefinition

`command.node.CommandFlagDefinition` (record). A flag of a command node (`--name`), given after the arguments in any order.

```java
new CommandFlagDefinition(String, List<String>, CommandArgumentType, ConfigurationSection, String, Map<String, String>);
new CommandFlagDefinition(String, List<String>, CommandArgumentType, ConfigurationSection, String);
boolean isSwitch();
String name();
List<String> aliases();
CommandArgumentType type();
ConfigurationSection options();
String defaultValue();
Map<String, String> suggestions();
```

### CommandNodeDefinition

`command.node.CommandNodeDefinition` (record). A YAML command, or one of its sub-commands: every node has the same keys.

```java
new CommandNodeDefinition(String, List<String>, String, String, String, CommandSenderType, List<CommandArgumentDefinition>, List<CommandFlagDefinition>, CommandExecution, String, List<CommandNodeDefinition>);
static CommandNodeDefinition.Builder builder(String);
String name();
List<String> aliases();
String description();
String permission();
String denyMessage();
CommandSenderType sender();
List<CommandArgumentDefinition> arguments();
List<CommandFlagDefinition> flags();
CommandExecution executes();
String usage();
List<CommandNodeDefinition> subCommands();
```

### CommandNodeDefinition.Builder

`command.node.CommandNodeDefinition.Builder` (class). Builds a `CommandNodeDefinition`; see `builder(String)`.

```java
CommandNodeDefinition.Builder alias(String...);
CommandNodeDefinition.Builder description(String);
CommandNodeDefinition.Builder permission(String);
CommandNodeDefinition.Builder permission(String, String);
CommandNodeDefinition.Builder sender(CommandSenderType);
CommandNodeDefinition.Builder argument(CommandArgumentDefinition);
CommandNodeDefinition.Builder argument(String, CommandArgumentType);
CommandNodeDefinition.Builder optionalArgument(String, CommandArgumentType, String);
CommandNodeDefinition.Builder flag(CommandFlagDefinition);
CommandNodeDefinition.Builder switchFlag(String, String...);
CommandNodeDefinition.Builder valueFlag(String, CommandArgumentType, String);
CommandNodeDefinition.Builder executes(CommandExecution);
CommandNodeDefinition.Builder opens(String);
CommandNodeDefinition.Builder usage(String);
CommandNodeDefinition.Builder subCommand(CommandNodeDefinition);
CommandNodeDefinition build();
```

### CommandSenderType

`command.node.CommandSenderType` (enum). Who may run a YAML command node, written `sender: any`, `player` or `console`.

Values: `ANY`, `PLAYER`, `CONSOLE`.

## Text and placeholders

### AbstractTextService

`text.AbstractTextService` (abstract class). A `TextService` over an instance built by a subclass: the extra tags and the configuration applied to it.

```java
new AbstractTextService(MiniMessageFlow);
static NumberStyle numberStyle(String);
```

### TextService

`text.TextService` (interface). The MiniMessageFlow instance zMenu formats all its text with, and what configures it.

```java
static ValueKeys KEYS;
static String ZMENU_PREFIX;
static TextService get();
static void install(TextService);
static void options(MiniMessageFlow.Builder);
static Style itemLineStyle(String);
static Template compileItemLine(String);
static TemplateList compileItemLines(List<String>);
static String legacy(Template, Placeholders, Pointered);
static TextTemplate text(String);
static String render(TextTemplate, Placeholders, Pointered);
static List<TextTemplate> texts(List<String>);
static List<String> sources(List<TextTemplate>);
static List<String> sources(TemplateList);
static String source(TextTemplate);
MiniMessageFlow flow();
void tags(List<TagResolver>);
void configure();
```

### TextTag

`text.TextTag` (record). MiniMessage tags added to zMenu's text engine, an entry of `Registries.TEXT_TAG`.

```java
new TextTag(Key, TagResolver);
static TextTag of(String, Tag);
static TextTag of(String, TagResolver);
Key key();
TagResolver resolver();
```

### PlaceholderContext

`text.placeholder.PlaceholderContext` (record). What a `ZMenuPlaceholder` is resolved for.

```java
new PlaceholderContext(OfflinePlayer, String);
Player onlinePlayer();
OfflinePlayer player();
String argument();
```

### PlaceholderService

`text.placeholder.PlaceholderService` (interface). Resolves the `%zmenu_…%` placeholders of `Registries.PLACEHOLDER`.

```java
static PlaceholderService installed();
static void install(PlaceholderService);
ZMenuPlaceholder find(String);
PlaceholderValue resolve(String, OfflinePlayer);
String parse(String, OfflinePlayer);
```

### PlaceholderValue

`text.placeholder.PlaceholderValue` (interface). What a `ZMenuPlaceholder` gives for a key: formatted text, text shown as written, a component, or nothing.

```java
static PlaceholderValue text(String);
static PlaceholderValue plain(String);
static PlaceholderValue component(Component);
static PlaceholderValue none();
String asText();
```

### PlaceholderValue.ComponentValue

`text.placeholder.PlaceholderValue.ComponentValue` (record). A component, inserted as it is.

```java
new ComponentValue(Component);
Component component();
```

### PlaceholderValue.None

`text.placeholder.PlaceholderValue.None` (class). No value.

### PlaceholderValue.Plain

`text.placeholder.PlaceholderValue.Plain` (record). Plain text, shown as written.

```java
new Plain(String);
String value();
```

### PlaceholderValue.Text

`text.placeholder.PlaceholderValue.Text` (record). Formatted text, read by the text engine.

```java
new Text(String);
String value();
```

### ZMenuPlaceholder

`text.placeholder.ZMenuPlaceholder` (interface). A `%zmenu_<name>%` placeholder, registered in `Registries.PLACEHOLDER`.

```java
String name();
ZMenuPlaceholder.Match match();
boolean needsPlayer();
String withoutPlayer();
PlaceholderValue resolve(PlaceholderContext);
Key key();
static ZMenuPlaceholder.Builder exact(String);
static ZMenuPlaceholder.Builder prefix(String);
```

### ZMenuPlaceholder.Builder

`text.placeholder.ZMenuPlaceholder.Builder` (class). Builds a `ZMenuPlaceholder`: choose whether it needs a player, then give how it is resolved.

```java
ZMenuPlaceholder.Builder withoutPlayer(String);
ZMenuPlaceholder resolve(Function<PlaceholderContext, PlaceholderValue>);
ZMenuPlaceholder text(Function<PlaceholderContext, String>);
ZMenuPlaceholder plain(Function<PlaceholderContext, String>);
ZMenuPlaceholder component(Function<PlaceholderContext, Component>);
```

### ZMenuPlaceholder.Match

`text.placeholder.ZMenuPlaceholder.Match` (enum). How a placeholder matches a key.

Values: `EXACT`, `PREFIX`.

## Registries

### AutoRegistration

`registry.AutoRegistration` (record). What `MenuPlugin#registerAutoClasses(Plugin)` registered for an addon.

```java
new AutoRegistration(Map<String, Integer>, List<String>);
int total();
boolean isSuccessful();
Map<String, Integer> registered();
List<String> failures();
```

### KeyedRegistry

`registry.KeyedRegistry` (interface). A read-only view of a registry: values of type `T` indexed by their `Key`, with optional aliases.

```java
RegistryType<T> type();
Optional<T> get(Key);
T getOrThrow(Key);
boolean contains(Key);
boolean containsValue(T);
Optional<String> owner(Key);
Map<Key, Key> aliases();
Set<Key> keys();
Stream<T> stream();
int size();
Iterator<T> iterator();
```

### OwnedRegistry

`registry.OwnedRegistry` (interface). A `WritableRegistry` seen by one addon, given by `RegistrationContext#registry(RegistryType)`: every entry, alias, replacement and wrapper it adds is owned by the addon, removed (or undone) when the addon disables.

```java
<V extends T> V register(V, Key...);
T replace(T);
<V extends T> V registerOrReplace(V);
T compose(Key, UnaryOperator<T>);
boolean unregister(Key);
```

### RegistrationContext

`registry.RegistrationContext` (interface). What an addon registers with zMenu, given to the callback of `MenuPlugin#registerAddon(Plugin, Consumer)`.

```java
Plugin plugin();
RegistryAccess registries();
<T extends Keyed> OwnedRegistry<T> registry(RegistryType<T>);
<T extends Keyed> void createRegistry(RegistryType<T>);
<T extends Keyed> void reloadable(RegistryType<T>, ReloadableProvider<T>);
<T extends Keyed> void validator(RegistryType<T>, ReloadValidator<T>);
AutoRegistration registerAutoClasses();
```

### RegistrationException

`registry.RegistrationException` (class). Thrown when a value cannot be registered: the registry is frozen, the key is already taken, or the value is not of the type the registry holds.

```java
new RegistrationException(String);
```

### Registries

`registry.Registries` (class). The registries of zMenu, by `RegistryType`.

```java
static RegistryType<SlotAnimationLoader> SLOT_ANIMATION;
static RegistryType<Menu> INVENTORY;
static RegistryType<Animation> ANIMATION;
static RegistryType<PermissibleLoader> PERMISSIBLE;
static RegistryType<ActionLoader> ACTION;
static RegistryType<ButtonLoader> BUTTON;
static RegistryType<RuleLoader> RULE;
static RegistryType<ItemStackSimilar> ITEM_VERIFICATION;
static RegistryType<MaterialLoader> MATERIAL_LOADER;
static RegistryType<ItemComponentLoader> ITEM_COMPONENT;
static RegistryType<CommandArgumentType> COMMAND_ARGUMENT_TYPE;
static RegistryType<MechanicFactory<?>> MECHANIC;
static RegistryType<ButtonOptionType> BUTTON_OPTION;
static RegistryType<MenuOption> MENU_OPTION;
static RegistryType<ClearInventoryMode> CLEAR_INVENTORY_MODE;
static RegistryType<MenuType> MENU_TYPE;
static RegistryType<GlyphProvider> GLYPH_PROVIDER;
static RegistryType<CanvasPackTarget> CANVAS_PACK_TARGET;
static RegistryType<CanvasElementLoader> CANVAS_ELEMENT;
static RegistryType<CanvasSource> CANVAS_SOURCE;
static RegistryType<DialogActionLoader> DIALOG_ACTION;
static RegistryType<StorageProvider> STORAGE_PROVIDER;
static RegistryType<TitleAnimationLoader> TITLE_ANIMATION;
static RegistryType<MaterialTag> MATERIAL_TAG;
static RegistryType<TextTag> TEXT_TAG;
static RegistryType<ZMenuPlaceholder> PLACEHOLDER;
static RegistryType<Pattern> PATTERN;
static RegistryType<ActionPattern> ACTION_PATTERN;
static RegistryType<DialogInventory> DIALOG;
static RegistryType<BedrockInventory<?, ?, ?>> BEDROCK_INVENTORY;
static RegistryType<Settings> SETTINGS;
```

### RegistryAccess

`registry.RegistryAccess` (interface). Read access to every registry, by type or by key.

```java
<T extends Keyed> KeyedRegistry<T> registry(RegistryType<T>);
Optional<KeyedRegistry<?>> find(Key);
Collection<RegistryType<?>> types();
```

### RegistryKey

`registry.RegistryKey` (record). A reference to an entry of a registry, resolved lazily with `resolve(RegistryAccess)`.

```java
new RegistryKey(RegistryType<T>, Key);
static <T extends Keyed> RegistryKey<T> of(RegistryType<T>, Key);
Optional<T> resolve(RegistryAccess);
RegistryType<T> registry();
Key id();
```

### RegistryListener

`registry.RegistryListener` (interface). Told about the changes of one registry, once each change is readable.

```java
void onRegister(Key, T, String);
void onReplace(Key, T, T, String);
void onUnregister(Key, T);
void onReload(ReloadReport);
```

### RegistryManager

`registry.RegistryManager` (interface). Every registry of zMenu.

```java
<T extends Keyed> void create(RegistryType<T>);
<T extends Keyed> Runnable listen(RegistryType<T>, RegistryListener<T>);
<T extends Keyed> WritableRegistry<T> writable(RegistryType<T>);
<T extends Keyed> void provider(RegistryType<T>, String, ReloadableProvider<T>);
<T extends Keyed> void validator(RegistryType<T>, String, ReloadValidator<T>);
ReloadReport reload(RegistryType<?>);
List<ReloadReport> reloadAll();
```

### RegistryType

`registry.RegistryType` (record). Identifies a registry: its key, the type of its values and how it accepts entries.

```java
new RegistryType(Key, Class<? super T>, RegistryType.Kind);
static <T extends Keyed> RegistryType<T> createStatic(Key, Class<? super T>);
static <T extends Keyed> RegistryType<T> createOpen(Key, Class<? super T>);
static <T extends Keyed> RegistryType<T> createReloadable(Key, Class<? super T>);
boolean isReloadable();
boolean isOpen();
Key key();
Class<? super T> valueType();
RegistryType.Kind kind();
```

### RegistryType.Kind

`registry.RegistryType.Kind` (enum). How a registry accepts entries over the server lifetime.

Values: `STATIC`, `RELOADABLE`, `OPEN`.

### WritableRegistry

`registry.WritableRegistry` (interface). The write side of a `KeyedRegistry`, used while plugins register their entries.

```java
RegistryType<T> type();
<V extends T> V register(String, V);
<V extends T> V register(Plugin, V);
<V extends T> V register(String, V, Collection<Key>);
<V extends T> V register(Plugin, V, Collection<Key>);
T replace(String, T);
T replace(Plugin, T);
<V extends T> V registerOrReplace(String, V);
<V extends T> V registerOrReplace(Plugin, V);
<V extends T> V registerOrReplace(String, V, Collection<Key>);
<V extends T> V registerOrReplace(Plugin, V, Collection<Key>);
T compose(String, Key, UnaryOperator<T>);
T compose(Plugin, Key, UnaryOperator<T>);
boolean isAliasOf(Key, Key);
void alias(String, Key, Key);
boolean contains(Key);
boolean unregister(Key);
int unregisterAll(String);
int unregisterAll(Plugin);
```

### ReloadContext

`registry.reload.ReloadContext` (interface). Given to a `ReloadableProvider` while a new snapshot is being built.

```java
String owner();
RegistryAccess registries();
<V extends T> V register(V);
KeyedRegistry<T> previous();
void onPublish(Runnable);
```

### ReloadReport

`registry.reload.ReloadReport` (record). What a reload of a reloadable registry found.

```java
new ReloadReport(RegistryType<?>, List<ReloadReport.Issue>, boolean, long);
boolean hasErrors();
List<ReloadReport.Issue> errors();
List<ReloadReport.Issue> warnings();
List<String> format();
RegistryType<?> type();
List<ReloadReport.Issue> issues();
boolean applied();
long generation();
```

### ReloadReport.Issue

`registry.reload.ReloadReport.Issue` (record). One problem reported during a reload.

```java
new Issue(ReloadReport.Severity, String, Key, String);
ReloadReport.Severity severity();
String owner();
Key subject();
String message();
```

### ReloadReport.Severity

`registry.reload.ReloadReport.Severity` (enum). How serious an `Issue` is.

Values: `WARNING`, `ERROR`.

### ReloadReporter

`registry.reload.ReloadReporter` (interface). Collects what goes wrong while a snapshot is being built.

```java
void report(ReloadReport.Severity, Key, String);
void error(String);
void error(Key, String);
void warn(String);
void warn(Key, String);
```

### ReloadValidator

`registry.reload.ReloadValidator` (interface). Checks a new snapshot once every provider has run, before it replaces the live one.

```java
void validate(KeyedRegistry<T>, RegistryAccess, ReloadReporter);
```

### ReloadableProvider

`registry.reload.ReloadableProvider` (interface). Contributes entries to a reloadable registry, typically by reading files.

```java
void provide(ReloadContext<T>);
```

### ReloadableRegistry

`registry.reload.ReloadableRegistry` (interface). A registry rebuilt from its providers on every reload.

```java
long generation();
```

## Settings

### ApplyMode

`settings.ApplyMode` (enum). When a new value of a `Setting` takes effect.

Values: `LIVE`, `RELOAD`, `RESTART`.

### BooleanSettingBuilder

`settings.BooleanSettingBuilder` (class). Builds a boolean `Setting`.

```java
BooleanSettingBuilder labels(String, String);
```

### ChoiceSettingType

`settings.ChoiceSettingType` (interface). A `SettingType` whose values are a known, finite list, shown as a choice instead of a text field.

```java
List<T> choices();
```

### DurationSettingBuilder

`settings.DurationSettingBuilder` (class). Builds a `Duration` `Setting`.

```java
DurationSettingBuilder min(Duration);
DurationSettingBuilder max(Duration);
DurationSettingBuilder range(Duration, Duration);
```

### DurationSettingType

`settings.DurationSettingType` (class). `Duration`s.

```java
ChronoUnit unit();
Object write(Duration);
String format(Duration);
String format(Object);
Object write(Object);
```

### EnumSettingBuilder

`settings.EnumSettingBuilder` (class). Builds a `Setting` holding one constant of an enum.

```java
EnumSettingBuilder<E> choiceLabel(Function<? super E, String>);
EnumSettingBuilder<E> allowed(E...);
```

### EnumSettingType

`settings.EnumSettingType` (class). The constants of an enum, read by name without case; `-` and spaces are read as `_`.

```java
Class<E> enumClass();
Object write(E);
String format(E);
String format(Object);
Object write(Object);
```

### GenericSettingBuilder

`settings.GenericSettingBuilder` (class). Builds a `Setting` of any `SettingType`, such as an addon's.

### ListSettingBuilder

`settings.ListSettingBuilder` (class). Builds a `Setting` holding a list.

```java
ListSettingBuilder<E> size(int, int);
ListSettingBuilder<E> each(SettingValidator<? super E>);
ListSettingBuilder<E> choiceLabel(Function<? super E, String>);
```

### ListSettingType

`settings.ListSettingType` (class). Immutable lists of another `SettingType`.

```java
SettingType<E> elementType();
Object write(List<E>);
String format(List<E>);
String format(Object);
Object write(Object);
```

### NumberSettingBuilder

`settings.NumberSettingBuilder` (class). Builds a number `Setting`.

```java
NumberSettingBuilder<N> min(N);
NumberSettingBuilder<N> max(N);
NumberSettingBuilder<N> range(N, N);
NumberSettingBuilder<N> step(N);
```

### Setting

`settings.Setting` (class). One option of a plugin, declared once: its key, its place in the file, its type, its default value, how it is checked and how it is shown.

```java
static BooleanSettingBuilder bool(String);
static NumberSettingBuilder<Integer> integer(String);
static NumberSettingBuilder<Long> longNumber(String);
static NumberSettingBuilder<Double> decimal(String);
static TextSettingBuilder text(String);
static <E extends Enum<E>> EnumSettingBuilder<E> enumeration(String, Class<E>);
static <E extends Enum<E>> ListSettingBuilder<E> enumList(String, Class<E>);
static ListSettingBuilder<String> textList(String);
static <E> ListSettingBuilder<E> list(String, SettingType<E>);
static DurationSettingBuilder duration(String, ChronoUnit);
static <T> GenericSettingBuilder<T> of(String, SettingType<T>);
String id();
String path();
SettingType<T> type();
T defaultValue();
SettingCategory category();
String label();
String description();
ApplyMode applyMode();
boolean isSensitive();
boolean isMenuOverridable();
String permission();
List<SettingValidator<? super T>> validators();
<V> Optional<V> attribute(SettingAttribute<V>);
Map<SettingAttribute<?>, Object> attributes();
boolean isVisible(SettingsView);
SettingResult<T> validate(T);
SettingResult<T> read(ConfigurationSection);
void write(ConfigurationSection, T);
SettingResult<T> parse(String);
String format(T);
```

### SettingAttribute

`settings.SettingAttribute` (class). A typed key for the presentation hints of a `Setting`: what an editor (the settings dialog, a Bedrock form, a command) needs to show it, but that is not part of its value.

```java
static SettingAttribute<Number> MIN;
static SettingAttribute<Number> MAX;
static SettingAttribute<Number> STEP;
static SettingAttribute<String> TRUE_LABEL;
static SettingAttribute<String> FALSE_LABEL;
static SettingAttribute<Integer> MAX_LENGTH;
static SettingAttribute<Boolean> MULTILINE;
static SettingAttribute<Function<Object, String>> CHOICE_LABEL;
static <V> SettingAttribute<V> of(String);
String name();
```

### SettingBuilder

`settings.SettingBuilder` (abstract class). What every builder of `Setting` has.

```java
B self();
void complete();
B path(String);
B defaultValue(T);
B category(SettingCategory);
B label(String);
B description(String);
B apply(ApplyMode);
B sensitive();
B menuOverridable();
B permission(String);
B validate(SettingValidator<? super T>);
<V> B attribute(SettingAttribute<V>, V);
B visibleIf(Predicate<SettingsView>);
Setting<T> build();
```

### SettingCategory

`settings.SettingCategory` (class). A group of `Setting`s, shown as one page of the settings editor.

```java
static SettingCategory of(String, String);
static SettingCategory.Builder builder(String);
String id();
String label();
String description();
Material icon();
String permission();
```

### SettingCategory.Builder

`settings.SettingCategory.Builder` (class). Builds a `SettingCategory`.

```java
SettingCategory.Builder label(String);
SettingCategory.Builder description(String);
SettingCategory.Builder icon(Material);
SettingCategory.Builder permission(String);
SettingCategory build();
```

### SettingChange

`settings.SettingChange` (record). A setting whose value differs between two snapshots.

```java
new SettingChange(Setting<T>, T, T);
Setting<T> setting();
T oldValue();
T newValue();
```

### SettingListener

`settings.SettingListener` (interface). Told when the value of one `Setting` changed.

```java
void onChange(T, T);
```

### SettingMessage

`settings.SettingMessage` (class). A message about a setting (a problem, a hint, the outcome of a change) that can be translated: a key, the English text, and the values put in it.

```java
static SettingMessage of(String);
static SettingMessage of(String, String, Object...);
String key();
String fallback();
Map<String, Object> arguments();
String format();
String format(Function<String, String>);
SettingMessage mapArguments(Function<String, String>);
```

### SettingMessages

`settings.SettingMessages` (class). The built-in `SettingMessage`s: problems of the built-in types and validators, hints of the editor and outcomes of a commit.

```java
static String TRUE_OR_FALSE;
static String WHOLE_NUMBER;
static String NUMBER;
static String TOO_LARGE;
static String TEXT;
static String UNKNOWN_CHOICE;
static String DURATION;
static String TOO_LONG;
static String EMPTY_ENTRY;
static String ENTRY;
static String LINE;
static String SECTION;
static String BETWEEN;
static String AT_LEAST;
static String AT_MOST;
static String MAX_LENGTH;
static String NOT_EMPTY;
static String PATTERN;
static String ENTRIES_BETWEEN;
static String ENTRIES_AT_LEAST;
static String ENTRIES_AT_MOST;
static String ONE_OF;
static String NO_VALUE;
static String NOT_ALLOWED;
static String UNREADABLE_FILE;
static String LIST_HINT;
static String LIST_HINT_CHOICES;
static String COMMIT_INVALID;
static String COMMIT_DENIED;
static String COMMIT_CHANGED;
static String COMMIT_FILE_CHANGED;
static String COMMIT_FILE_UNREADABLE;
static String COMMIT_CANCELLED;
static String COMMIT_FAILED;
static String COMMIT_WRITE_FAILED;
static SettingMessage message(String, Object...);
static Map<String, String> defaults();
```

### SettingProblem

`settings.SettingProblem` (record). Something wrong with the value of a setting found while reading a file.

```java
new SettingProblem(Setting<?>, SettingMessage);
Setting<?> setting();
SettingMessage message();
```

### SettingResult

`settings.SettingResult` (class). The outcome of reading, parsing or validating a value: a value, problems, or both.

```java
static <T> SettingResult<T> ok(T);
static <T> SettingResult<T> error(SettingMessage);
static <T> SettingResult<T> partial(T, List<SettingMessage>);
boolean hasValue();
boolean isSuccess();
T value();
T orElse(T);
List<SettingMessage> problems();
List<String> problemTexts();
<R> SettingResult<R> map(Function<? super T, ? extends R>);
SettingResult<T> withProblems(List<SettingMessage>);
```

### SettingType

`settings.SettingType` (interface). How the values of a kind of `Setting` are read from a file, written back, typed by a player and shown.

```java
String id();
SettingResult<T> read(Object);
Object write(T);
SettingResult<T> parse(String);
String format(T);
```

### SettingTypes

`settings.SettingTypes` (class). The built-in `SettingType`s.

```java
static SettingType<Boolean> BOOLEAN;
static SettingType<Integer> INTEGER;
static SettingType<Long> LONG;
static SettingType<Double> DOUBLE;
static SettingType<String> STRING;
static <E extends Enum<E>> EnumSettingType<E> enumeration(Class<E>);
static <E> ListSettingType<E> list(SettingType<E>);
static DurationSettingType duration(ChronoUnit);
```

### SettingValidator

`settings.SettingValidator` (interface). Checks a value of a `Setting`.

```java
SettingMessage check(T);
```

### SettingValidators

`settings.SettingValidators` (class). Common `SettingValidator`s.

```java
static <T extends Comparable<? super T>> SettingValidator<T> range(T, T);
static <T extends Comparable<? super T>> SettingValidator<T> range(T, T, Function<? super T, String>);
static SettingValidator<String> maxLength(int);
static SettingValidator<String> notBlank();
static SettingValidator<String> matches(String, String);
static <C extends Collection<?>> SettingValidator<C> size(int, int);
static <E> SettingValidator<List<E>> each(SettingValidator<? super E>);
static <T> SettingValidator<T> oneOf(Collection<? extends T>);
static <T> SettingValidator<T> all(SettingValidator<? super T>...);
```

### Settings

`settings.Settings` (interface). The live settings of a `SettingsSchema` registered by a plugin with `SettingsService#register`: the current values, how to change them and how to be told when they change.

```java
Key key();
Plugin plugin();
SettingsSchema schema();
SettingsSnapshot snapshot();
List<SettingProblem> problems();
SettingsTransaction edit();
SettingsLoad reload();
<T> Runnable listen(Setting<T>, SettingListener<? super T>);
Runnable listen(SettingsListener);
```

### SettingsChangeCause

`settings.SettingsChangeCause` (enum). Why the values of `Settings` changed.

Values: `EDIT`, `RELOAD`.

### SettingsCommitResult

`settings.SettingsCommitResult` (record). The outcome of `SettingsTransaction#commit`.

```java
new SettingsCommitResult(SettingsCommitStatus, List<SettingChange<?>>, Map<Setting<?>, List<SettingMessage>>, SettingMessage);
boolean isApplied();
List<SettingChange<?>> pendingEffect();
SettingsCommitStatus status();
List<SettingChange<?>> changes();
Map<Setting<?>, List<SettingMessage>> problems();
SettingMessage message();
```

### SettingsCommitStatus

`settings.SettingsCommitStatus` (enum). The outcome of `SettingsTransaction#commit`.

Values: `APPLIED`, `NO_CHANGES`, `INVALID`, `DENIED`, `CONFLICT`, `CANCELLED`, `FAILED`.

### SettingsListener

`settings.SettingsListener` (interface). Told when some values of `Settings` changed.

```java
void onUpdate(SettingsUpdate);
```

### SettingsLoad

`settings.SettingsLoad` (record). What `SettingsSchema#read` found in a file.

```java
new SettingsLoad(SettingsSnapshot, List<SettingProblem>);
SettingsSnapshot snapshot();
List<SettingProblem> problems();
```

### SettingsSchema

`settings.SettingsSchema` (class). The settings of one file of a plugin, with their categories, in display order.

```java
static SettingsSchema.Builder builder(String);
String id();
String title();
String file();
List<SettingCategory> categories();
List<Setting<?>> settings();
List<Setting<?>> settings(SettingCategory);
Optional<Setting<?>> setting(String);
boolean contains(Setting<?>);
SettingsSnapshot defaults();
SettingsLoad read(ConfigurationSection);
void write(ConfigurationSection, SettingsSnapshot, Collection<? extends Setting<?>>);
void writeAll(ConfigurationSection, SettingsSnapshot);
```

### SettingsSchema.Builder

`settings.SettingsSchema.Builder` (class). Builds a `SettingsSchema`.

```java
SettingsSchema.Builder title(String);
SettingsSchema.Builder file(String);
SettingsSchema.Builder categories(SettingCategory...);
SettingsSchema.Builder settings(Setting<?>...);
SettingsSchema.Builder settings(Collection<? extends Setting<?>>);
SettingsSchema build();
```

### SettingsService

`settings.SettingsService` (interface). Registers the `SettingsSchema`s of plugins and gives their live `Settings`.

```java
Settings register(Plugin, SettingsSchema);
Optional<Settings> get(Key);
Optional<Settings> get(Plugin, String);
List<Settings> all();
String permission(Settings);
boolean canView(CommandSender, Settings, SettingCategory);
boolean canEdit(CommandSender, Settings, Setting<?>);
boolean allowsSensitiveInGame();
SettingsTexts texts();
```

### SettingsSnapshot

`settings.SettingsSnapshot` (class). The values of every setting of a `SettingsSchema` at one moment.

```java
SettingsSchema schema();
<T> SettingsSnapshot with(Setting<T>, T);
List<SettingChange<?>> changesSince(SettingsSnapshot);
```

### SettingsTexts

`settings.SettingsTexts` (interface). The texts editors show for settings: the ones of the schema, unless the server overrides them in `lang/<language>/settings-texts.yml` of zMenu.

```java
String title(Settings);
String label(Settings, SettingCategory);
String description(Settings, SettingCategory);
String label(Settings, Setting<?>);
String description(Settings, Setting<?>);
String choice(Settings, Setting<?>, Object);
String format(SettingMessage);
Component render(SettingMessage, Pointered);
```

### SettingsTransaction

`settings.SettingsTransaction` (interface). Pending changes to `Settings`, made on a copy of the values and applied together by `commit`.

```java
Settings settings();
SettingsSnapshot base();
SettingsSnapshot pending();
<T> SettingsTransaction set(Setting<T>, T);
<T> SettingResult<T> setText(Setting<T>, String);
SettingsTransaction revert(Setting<?>);
SettingsTransaction reset(Setting<?>);
List<SettingChange<?>> changes();
Map<Setting<?>, List<SettingMessage>> validate();
CompletableFuture<SettingsCommitResult> commit(CommandSender);
```

### SettingsUpdate

`settings.SettingsUpdate` (record). Values of `Settings` that just changed, given to a `SettingsListener`.

```java
new SettingsUpdate(Settings, SettingsChangeCause, CommandSender, SettingsSnapshot, SettingsSnapshot, List<SettingChange<?>>);
boolean changed(Setting<?>);
Settings settings();
SettingsChangeCause cause();
CommandSender actor();
SettingsSnapshot before();
SettingsSnapshot after();
List<SettingChange<?>> changes();
```

### SettingsView

`settings.SettingsView` (interface). Values of the settings of a schema, read-only.

```java
<T> T get(Setting<T>);
```

### TextSettingBuilder

`settings.TextSettingBuilder` (class). Builds a text `Setting`.

```java
TextSettingBuilder maxLength(int);
TextSettingBuilder notBlank();
TextSettingBuilder matches(String, String);
TextSettingBuilder multiline();
```

## Storage

### StorageReadException

`storage.StorageReadException` (class). A read of the `StorageManager` failed: the data is unknown, which is not the same as missing.

```java
new StorageReadException(String, Throwable);
```

### AnimationStore

`storage.spi.AnimationStore` (interface). When each player last saw the slot animations that remember themselves (played once, or with a cooldown).

```java
CompletableFuture<Map<String, Long>> load(UUID);
CompletableFuture<Void> markPlayed(UUID, String, long);
CompletableFuture<Void> clear(UUID, String);
CompletableFuture<Set<UUID>> players();
```

### InventoryLogStore

`storage.spi.InventoryLogStore` (interface). The log of the inventories players open, kept when `enable-player-open-inventory-logs` is on.

```java
CompletableFuture<Void> append(List<InventoryOpenRecord>);
```

### InventoryOpenRecord

`storage.spi.InventoryOpenRecord` (record). One inventory a player opened.

```java
new InventoryOpenRecord(UUID, String, String, int, List<String>);
UUID playerId();
String plugin();
String inventory();
int page();
List<String> previousInventories();
```

### MessageBroker

`storage.spi.MessageBroker` (interface). Carries `StorageEvent`s between the servers that share a store.

```java
CompletableFuture<Void> publish(List<StorageEvent>);
void subscribe(Consumer<StorageEvent>);
void pollSoon(long);
```

### SavedInventoryStore

`storage.spi.SavedInventoryStore` (interface). The player inventories zMenu takes away while a menu with `clear-inventory` is open, so they can be given back after a crash.

```java
CompletableFuture<Map<UUID, String>> loadAll();
CompletableFuture<Optional<String>> load(UUID);
CompletableFuture<Void> save(UUID, String);
CompletableFuture<Void> delete(UUID);
```

### SessionStore

`storage.spi.SessionStore` (interface). Which server each player is on, and which servers are running, for stores several servers share.

```java
CompletableFuture<Optional<SessionStore.PlayerSession>> load(UUID);
CompletableFuture<Void> claim(UUID, String, long);
CompletableFuture<Void> release(UUID, String);
CompletableFuture<Optional<SessionStore.ServerInstance>> loadServer(String);
CompletableFuture<Void> heartbeat(String, String, long);
```

### SessionStore.PlayerSession

`storage.spi.SessionStore.PlayerSession` (record). The server a player was last claimed by.

```java
new PlayerSession(UUID, String, boolean, long);
UUID playerId();
String serverId();
boolean online();
long heartbeat();
```

### SessionStore.ServerInstance

`storage.spi.SessionStore.ServerInstance` (record). The last heartbeat of a server.

```java
new ServerInstance(String, String, long);
String serverId();
String instanceId();
long heartbeat();
```

### StorageCapability

`storage.spi.StorageCapability` (enum). What a `StorageProvider` can do, so zMenu can adapt to it.

Values: `PERSISTENT`, `SHARED`, `ATOMIC_INCREMENT`, `EXPORT`.

### StorageContext

`storage.spi.StorageContext` (record). What zMenu hands a `StorageProvider` when it opens.

```java
new StorageContext(Plugin, ConfigurationSection, File, Logger, String);
Plugin plugin();
ConfigurationSection configuration();
File dataFolder();
Logger logger();
String serverId();
```

### StorageEvent

`storage.spi.StorageEvent` (interface). A change one server tells the others about through a `MessageBroker`.

```java
String origin();
```

### StorageEvent.NameCleared

`storage.spi.StorageEvent.NameCleared` (record). A name was deleted for every owner of a scope.

```java
new NameCleared(String, VariableScope, String);
VariableScope scope();
String name();
```

### StorageEvent.OwnerCleared

`storage.spi.StorageEvent.OwnerCleared` (record). Every variable of an owner in a scope was deleted.

```java
new OwnerCleared(String, VariableScope, String);
VariableScope scope();
String owner();
```

### StorageEvent.ScopeCleared

`storage.spi.StorageEvent.ScopeCleared` (record). Every variable of a scope was deleted.

```java
new ScopeCleared(String, VariableScope);
VariableScope scope();
```

### StorageEvent.SessionFlushRequested

`storage.spi.StorageEvent.SessionFlushRequested` (record). A server is letting a player in while another server still holds them, as a proxy does on a server switch: the server the player is online on stores what they changed and answers with `SessionFlushed`.

```java
new SessionFlushRequested(String, UUID, UUID);
UUID playerId();
UUID requestId();
```

### StorageEvent.SessionFlushed

`storage.spi.StorageEvent.SessionFlushed` (record). The answer to a `SessionFlushRequested`: everything the player changed on the server that sends it is stored, and the changes they still make there are stored and announced at once.

```java
new SessionFlushed(String, UUID, UUID);
UUID playerId();
UUID requestId();
```

### StorageEvent.SessionReleased

`storage.spi.StorageEvent.SessionReleased` (record). A player left a server and everything they changed there is stored, so the server they join next can read their variables.

```java
new SessionReleased(String, UUID);
UUID playerId();
```

### StorageEvent.VariableChanged

`storage.spi.StorageEvent.VariableChanged` (record). A variable was set, incremented or deleted.

```java
new VariableChanged(String, VariableRef);
VariableRef ref();
```

### StorageProvider

`storage.spi.StorageProvider` (interface). A place where zMenu keeps its data: a SQL database, an in-memory store, or a backend an addon adds.

```java
Set<StorageCapability> capabilities();
CompletableFuture<Void> open(StorageContext);
CompletableFuture<Void> close();
VariableStore variables();
SavedInventoryStore savedInventories();
WorldVisitStore worldVisits();
AnimationStore animations();
Optional<InventoryLogStore> inventoryLogs();
Optional<MessageBroker> broker();
Optional<SessionStore> sessions();
```

### UnappliedMutationsException

`storage.spi.UnappliedMutationsException` (class). Fails `VariableStore#apply(List)` when the store stopped part way through a batch it does not write in one transaction.

```java
new UnappliedMutationsException(List<VariableMutation>, Throwable);
List<VariableMutation> getUnapplied();
```

### VariableMutation

`storage.spi.VariableMutation` (interface). One change to a variable, applied by `VariableStore#apply(List)`.

```java
VariableRef ref();
```

### VariableMutation.Delete

`storage.spi.VariableMutation.Delete` (record). Deletes the value.

```java
new Delete(VariableRef);
```

### VariableMutation.Increment

`storage.spi.VariableMutation.Increment` (record). Adds to the value in the database itself, so concurrent increments from several servers add up.

```java
new Increment(VariableRef, BigDecimal, long);
BigDecimal delta();
long expiresAtIfCreated();
```

### VariableMutation.Set

`storage.spi.VariableMutation.Set` (record). Replaces the value.

```java
new Set(Variable);
Variable variable();
```

### VariableStore

`storage.spi.VariableStore` (interface). The variables of every scope: player data, per-server values and values shared by every server.

```java
CompletableFuture<List<Variable>> loadOwner(VariableScope, String);
CompletableFuture<Optional<Variable>> load(VariableRef);
CompletableFuture<Void> apply(List<VariableMutation>);
CompletableFuture<BigDecimal> incrementAndGet(VariableRef, BigDecimal, long);
CompletableFuture<Void> deleteName(VariableScope, String);
CompletableFuture<Void> deleteOwner(VariableScope, String);
CompletableFuture<Void> deleteScope(VariableScope);
CompletableFuture<Set<String>> owners(VariableScope);
CompletableFuture<Set<String>> names(VariableScope);
CompletableFuture<Void> deleteExpired(long);
```

### WorldVisitStore

`storage.spi.WorldVisitStore` (interface). The worlds each player has entered, for the items given on the first visit of a world.

```java
CompletableFuture<Set<String>> load(UUID);
CompletableFuture<Void> markVisited(UUID, String);
CompletableFuture<Set<UUID>> players();
```

## Variables

### Variable

`variable.Variable` (record). The value of a variable at one moment.

```java
static int MAX_NUMBER_DIGITS;
new Variable(VariableRef, String, BigDecimal, long);
static Variable of(VariableRef, String, long);
static Variable ofNumber(VariableRef, BigDecimal, long);
static BigDecimal parseNumber(String);
static String format(BigDecimal);
Optional<BigDecimal> asNumber();
boolean isExpired();
VariableRef ref();
String text();
BigDecimal number();
long expiresAt();
```

### VariableRef

`variable.VariableRef` (record). Identifies one variable: its scope, its owner within the scope, and its name.

```java
static String GLOBAL_OWNER;
new VariableRef(VariableScope, String, String);
static VariableRef player(UUID, String);
static VariableRef server(String, String);
static VariableRef global(String);
VariableScope scope();
String owner();
String name();
```

### VariableScope

`variable.VariableScope` (enum). Who a variable belongs to.

Values: `PLAYER`, `SERVER`, `GLOBAL`.

```java
static VariableScope parse(String);
String id();
```

### VariableService

`variable.VariableService` (interface). Reads and writes variables of every scope: player data, per-server values and values shared by every server.

```java
String serverId();
String ownerOf(VariableScope, UUID);
VariableRef ref(VariableScope, UUID, String);
Optional<Variable> getCached(VariableRef);
CompletableFuture<Optional<Variable>> get(VariableRef);
CompletableFuture<Collection<Variable>> load(VariableScope, String);
Collection<Variable> getCachedAll(VariableScope, String);
void set(VariableRef, String, Duration);
void set(VariableRef, String, long);
CompletableFuture<BigDecimal> increment(VariableRef, BigDecimal, Duration);
void delete(VariableRef);
CompletableFuture<Void> deleteName(VariableScope, String);
CompletableFuture<Void> deleteOwner(VariableScope, String);
CompletableFuture<Void> deleteScope(VariableScope);
Set<String> names(VariableScope);
```

## Events

### AnimationEndEvent

`event.AnimationEndEvent` (class). Called once an animation is over, whether it played to its end or was finished early because another one started, the inventory closed or the server stopped.

```java
new AnimationEndEvent(Player, MenuView, Animation, AnimationPlayback, boolean);
Player getPlayer();
MenuView getInventory();
Animation getAnimation();
AnimationPlayback getPlayback();
boolean isCompleted();
```

### AnimationStartEvent

`event.AnimationStartEvent` (class). Called before an animation starts playing on an inventory.

```java
new AnimationStartEvent(Player, MenuView, Animation, AnimationPlayback, boolean);
Player getPlayer();
MenuView getInventory();
Animation getAnimation();
AnimationPlayback getPlayback();
boolean isFreeze();
void setFreeze(boolean);
```

### CanvasClickEvent

`event.CanvasClickEvent` (class). Called when a player clicks an element of a dialog canvas (a button, an item, the second click of a confirm), before the click handlers and the YAML actions of the element.

```java
new CanvasClickEvent(CanvasClick);
CanvasClick getClick();
Player getPlayer();
```

### CanvasStateChangeEvent

`event.CanvasStateChangeEvent` (class). Called before a widget or a `canvas-*` action changes a value of the canvas state, before the change handlers.

```java
new CanvasStateChangeEvent(CanvasChange);
CanvasChange getChange();
Player getPlayer();
```

### DialogResponseEvent

`event.DialogResponseEvent` (class). Called when a player clicks a button of a zMenu dialog that runs zMenu actions (`custom-click`), once the values of its inputs are read and checked, before the response handlers.

```java
new DialogResponseEvent(DialogResponse);
DialogResponse getResponse();
Player getPlayer();
```

### MenuCloseEvent

`event.MenuCloseEvent` (class). Called once when the view of a chest-like menu closes, whatever closed it: the player, another menu replacing it, death or quitting.

```java
new MenuCloseEvent(MenuView, CloseReason);
MenuView getView();
CloseReason getReason();
Player getPlayer();
```

### MenuItemRemovedEvent

`event.MenuItemRemovedEvent` (class). Called when zMenu removed a menu item a player used or moved outside its menu: a copy that escaped a menu.

```java
new MenuItemRemovedEvent(Player, ItemStack, RemovalSource, Location, Key);
Player getPlayer();
ItemStack getItemStack();
RemovalSource getSource();
Location getLocation();
Key getMenu();
```

### MenuOpenedEvent

`event.MenuOpenedEvent` (class). Called once a chest-like menu is shown to the player, after its items are placed, for synchronous and asynchronous openings alike.

```java
new MenuOpenedEvent(MenuView);
MenuView getView();
Player getPlayer();
```

### SettingsChangeEvent

`event.SettingsChangeEvent` (class). Called on the global region thread before a `SettingsTransaction` is applied, once its values are valid and its actor allowed.

```java
new SettingsChangeEvent(Settings, CommandSender, SettingsSnapshot, SettingsSnapshot, List<SettingChange<?>>);
Settings getSettings();
CommandSender getActor();
SettingsSnapshot getBefore();
SettingsSnapshot getAfter();
List<SettingChange<?>> getChanges();
String getCancelMessage();
void cancel(String);
```

## File loading

### ButtonDefaults

`config.load.ButtonDefaults` (record). The values a button takes when its section does not set them: the menu's size and matrix, then the defaults a pattern or a parent button gives.

```java
new ButtonDefaults(int, Map<Character, List<Integer>>, File, int, int, List<Integer>, boolean, boolean, boolean, boolean, boolean, boolean, boolean, boolean, String);
static ButtonDefaults of(int, Map<Character, List<Integer>>, File);
static ButtonDefaults from(DefaultButtonValue);
DefaultButtonValue toValue();
int inventorySize();
Map<Character, List<Integer>> matrix();
File file();
int slot();
int page();
List<Integer> slots();
boolean permanent();
boolean updateOnClick();
boolean closeInventory();
boolean update();
boolean updateMasterButton();
boolean refreshOnClick();
boolean refreshOnDrag();
boolean useCache();
String playerHead();
```

### LoadContext

`config.load.LoadContext` (interface). Everything a loader needs to read one section of a file: who the file belongs to, where the section is, the registries, the menu being loaded and the defaults of its buttons, and where to report problems.

```java
MenuPlugin plugin();
Plugin owner();
File file();
YamlConfiguration configuration();
String path();
ConfigurationSection section();
RegistryAccess registries();
Optional<Menu> menu();
Optional<ButtonDefaults> buttonDefaults();
LoadReporter report();
LoadContext child(String);
LoadContext at(String);
LoadContext withMenu(Menu);
LoadContext withButtonDefaults(ButtonDefaults);
```

### LoadReporter

`config.load.LoadReporter` (interface). Collects what goes wrong while a file loads, with the file and the path of the section it comes from, instead of each loader logging or throwing on its own.

```java
void warn(String);
void error(String);
boolean hasErrors();
```

### LegacyBooleanSchema

`config.yaml.LegacyBooleanSchema` (class). YAML 1.2 core schema that still reads the YAML 1.1 booleans Bukkit accepted (`yes/no/on/off` in lower, capitalized or upper case), so files written for Bukkit keep their meaning.

```java
static LegacyBooleanSchema INSTANCE;
static Boolean parse(String);
static LoaderSettings loaderSettings();
static DumperSettings dumperSettings();
ScalarResolver getScalarResolver();
Map<Tag, ConstructNode> getSchemaTagConstructors();
```

### YamlSections

`config.yaml.YamlSections` (class). Documents of zMenu read with BoostedYAML, and the few reads where BoostedYAML and Bukkit's configuration API do not give the same result.

```java
static GeneralSettings GENERAL_SETTINGS;
static <T extends Section> T link(T);
static YamlDocument load(File);
static YamlDocument loadStrict(File);
static YamlDocument load(String);
static YamlDocument load(InputStream);
static YamlDocument empty();
static YamlConfiguration toBukkit(Section);
static ConfigurationSection toBukkit(YamlConfiguration, Section);
static YamlDocument toDocument(ConfigurationSection);
static Section toSection(YamlDocument, ConfigurationSection);
static void copy(Section, ConfigurationSection);
static void copy(ConfigurationSection, Section);
static Section createSection(Section, String, Map<?, ?>);
static void setHeader(YamlDocument, List<String>);
static void write(Section, Consumer<ConfigurationSection>);
static void write(ConfigurationSection, Consumer<Section>);
static void removeNulls(Section);
static List<String> getStringList(Section, String);
static List<?> getList(Section, String);
static List<?> getList(Section, String, List<?>);
static String getCurrentPath(Section);
static String getName(Section);
```

## Configuration

### Feature

`configuration.Feature` (enum). An optional part of zMenu that a server can turn off in the `features` section of `config.yml`.

Values: `CUSTOM_ITEMS`.

```java
String getPath();
boolean isEnabledByDefault();
```

### ZMenuSettings

`configuration.ZMenuSettings` (class). The options of zMenu's `config.yml`, declared once.

```java
static SettingCategory FEATURES;
static SettingCategory GENERAL;
static SettingCategory DEBUG_LOGS;
static SettingCategory STORAGE;
static SettingCategory MENUS;
static SettingCategory CLICKS;
static SettingCategory SECURITY;
static SettingCategory PERFORMANCE;
static SettingCategory DIALOGS;
static SettingCategory WEBSITE;
static Map<Feature, Setting<Boolean>> FEATURE_SETTINGS;
static Setting<String> LANGUAGE;
static Setting<Boolean> INFORMATION_MESSAGE;
static Setting<Boolean> SKIP_UPDATE_CHECK;
static Setting<Boolean> GENERATE_DEFAULT_FILE;
static Setting<Boolean> MINI_MESSAGE_FORMAT;
static Setting<Boolean> DEBUG;
static Setting<Boolean> DEBUG_TIME;
static Setting<Boolean> PERFORMANCE_DEBUG;
static Setting<Long> PERFORMANCE_THRESHOLD;
static Setting<PerformanceFilterMode> PERFORMANCE_FILTER_MODE;
static Setting<List<String>> PERFORMANCE_FILTER_OPERATIONS;
static Setting<Boolean> LOG_STORAGE_FILE;
static Setting<Long> CLICK_ERROR_LOG_COOLDOWN;
static Setting<Boolean> FLUSH_STORAGE_ON_QUIT;
static Setting<Integer> SECONDS_SAVE_PLAYER_DATA;
static Setting<Integer> SECONDS_SAVE_PLAYER_INVENTORIES;
static Setting<Boolean> PLAYER_OPEN_INVENTORY_LOGS;
static Setting<String> MAIN_MENU;
static Setting<Boolean> SWAP_KEY_OPENS_MAIN_MENU;
static Setting<Boolean> SWAP_KEY_NEEDS_SHIFT;
static Setting<List<String>> SPECIFY_PATH_MENUS;
static Setting<Boolean> INVENTORY_PATHS;
static Setting<Boolean> OPEN_MESSAGE;
static Setting<List<String>> SKIP_CLOSE_ACTIONS;
static Setting<Integer> MAX_ANIMATION_DURATION;
static Setting<Integer> SHARED_IDLE_TIMER_THRESHOLD;
static Setting<Boolean> HOT_RELOAD;
static Setting<Duration> HOT_RELOAD_DELAY;
static Setting<Boolean> TOAST;
static Setting<Boolean> ENFORCE_CLICK_TYPES;
static Setting<List<ClickType>> ALL_CLICKS_TYPE;
static Setting<Boolean> DISABLE_DOUBLE_CLICK;
static Setting<Boolean> COOLDOWN_CLICK;
static Setting<Long> COOLDOWN_CLICK_MILLISECONDS;
static Setting<Boolean> PACKET_CLICK_LIMITER;
static Setting<Long> PACKET_CLICK_LIMITER_MILLISECONDS;
static Setting<Boolean> ANTI_DUPE;
static Setting<Integer> ANTI_DUPE_ACTIONS_COOLDOWN;
static Setting<Boolean> CLOSE_ON_MOVE;
static Setting<Double> MAX_MOVE_DISTANCE;
static Setting<Boolean> CLOSE_ON_DAMAGE;
static Setting<Boolean> PLAYER_COMMAND_IN_CHAT;
static Setting<Boolean> PLAYER_COMMANDS_AS_OP;
static Setting<OpGrantMethod> OP_GRANT_METHOD;
static Setting<Boolean> ALLOW_SENSITIVE_IN_GAME;
static Setting<Boolean> CACHE_ITEM_STACK;
static Setting<Integer> COMPONENT_CACHE_MAX_SIZE;
static Setting<Long> COMPONENT_CACHE_EXPIRE_MINUTES;
static Setting<Boolean> FIX_COMPONENT_CACHE_KEY_COLLISIONS;
static Setting<String> NUMBER_STYLE;
static Setting<Boolean> CACHE_PLACEHOLDER_API;
static Setting<Long> CACHE_PLACEHOLDER_API_MILLISECONDS;
static Setting<Integer> DIALOG_LIST_MAX_DEPTH;
static Setting<Integer> DIALOG_CANVAS_WIDTH_MARKER_ALPHA;
static Setting<Boolean> DOWNLOAD_COMMAND;
static Setting<List<String>> ALLOWED_DOWNLOADABLE_WEBSITE;
static Setting<Boolean> WEBSITE_AUTO_CONNECT;
static SettingsSchema SCHEMA;
static Setting<Boolean> feature(Feature);
```

## Annotations

### AutoCanvasPackTarget

`annotation.AutoCanvasPackTarget` (annotation). Registers a `CanvasPackTarget` of zMenu automatically when the canvas manager starts.

### AutoCommandArgumentType

`annotation.AutoCommandArgumentType` (annotation). Marks a command argument type of the YAML commands that is registered automatically at startup, or through `MenuPlugin#registerAutoClasses` for an addon.

### AutoGlyphProvider

`annotation.AutoGlyphProvider` (annotation). Registers a `GlyphProvider` of zMenu automatically when `CanvasManager` starts.

### AutoHook

`annotation.AutoHook` (annotation). Marks an integration with another plugin that zMenu finds and runs at each phase of its startup.

### AutoSlotAnimationLoader

`annotation.AutoSlotAnimationLoader` (annotation). Marks a `SlotAnimationLoader` of zMenu that is registered at startup.

## Requirements

### DataPermissible

`requirement.type.DataPermissible` (abstract class). Checks a value written by the `data` action: that it exists, or how it compares to another value.

```java
new DataPermissible(List<Action>, List<Action>);
String getKey();
PlaceholderAction getAction();
String getValue();
VariableScope getScope();
boolean isNegated();
```

## Item rules

### MaterialTag

`rule.MaterialTag` (record). A tag of materials the `tag` rule can check, by the name written in a menu.

```java
new MaterialTag(Key, Tag<Material>);
static MaterialTag of(String, Tag<Material>);
Key key();
Tag<Material> tag();
```

## Scheduler

### MenuScheduler

`scheduler.MenuScheduler` (interface). Schedules zMenu's tasks on Paper's schedulers, so they run on the right thread on Paper and on Folia: the global region for server-wide work, the entity's scheduler for a player, the region's for a location, or asynchronously.

```java
boolean isFolia();
void run(Consumer<MenuTask>);
void runNextTick(Consumer<MenuTask>);
MenuTask runLater(Runnable, long);
MenuTask runLater(Consumer<MenuTask>, long);
MenuTask runLater(Runnable, long, TimeUnit);
MenuTask runTimer(Runnable, long, long);
MenuTask runTimer(Runnable, long, long, TimeUnit);
void runAsync(Consumer<MenuTask>);
MenuTask runLaterAsync(Runnable, long);
MenuTask runLaterAsync(Runnable, long, TimeUnit);
MenuTask runTimerAsync(Runnable, long, long);
MenuTask runTimerAsync(Runnable, long, long, TimeUnit);
void runAtEntity(Entity, Consumer<MenuTask>);
MenuTask runAtEntityLater(Entity, Runnable, long);
MenuTask runAtEntityLater(Entity, Consumer<MenuTask>, long);
MenuTask runAtEntityTimer(Entity, Runnable, long, long);
MenuTask runAtEntityTimer(Entity, Consumer<MenuTask>, long, long);
MenuTask runAtEntityTimer(Entity, Runnable, long, long, TimeUnit);
void runAtLocation(Location, Consumer<MenuTask>);
MenuTask runAtLocationLater(Location, Runnable, long);
CompletableFuture<Boolean> teleportAsync(Entity, Location);
void cancelAllTasks();
```

### MenuTask

`scheduler.MenuTask` (interface). A task scheduled through the `MenuScheduler`.

```java
void cancel();
boolean isCancelled();
```

## Sounds

### SoundService

`sound.SoundService` (interface). Creates the sounds zMenu plays, and reads them from configuration files.

```java
SoundOption create(String, String, float, float);
SoundOption createRandomPitch(String, String, float, float, float);
SoundOption load(YamlConfiguration, String);
```

## General

### ZMenuKeys

`ZMenuKeys` (class). A class that provides utility methods for creating namespaced keys with zmenu as the namespace.

```java
static String PLUGIN_NAME;
static String NAMESPACE;
static Key key(String);
static Key fileKey(String, String);
static Key inventoryKey(String);
static Key inventoryPathKey(String);
static String inventoryPath(File, File);
static String inventoryReference(Menu, String);
static boolean matches(Key, String);
static Key parse(String);
static Key tryParse(String);
```
