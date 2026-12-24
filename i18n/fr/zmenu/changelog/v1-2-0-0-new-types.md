---
title: "Nouveaux types d'API de la 1.2.0.0"
description: "Tous les types ajoutés à l'API de zMenu dans la 1.2.0.0, avec leur description et leurs membres publics"
---

# Nouveaux types d'API de la 1.2.0.0

Les 259 types ajoutés à l'API dans la 1.2.0.0, par domaine. Chacun liste les membres publics et protégés qu'il déclare, sans ceux dont il hérite ; `new Type(...)` est un constructeur. Les changements des types déjà existants sont dans [Changements d'API](./v1-2-0-0-api).

Tous les noms sont relatifs à `fr.maxlego08.menu.api`.

## Menus

### MenuAttribute

`menu.MenuAttribute` (record). Une valeur typée qu'un addon garde sur un menu, définie pendant son chargement (par une `MenuOption` par exemple) et lue avec `Menu#attribute(MenuAttribute)`.

```java
new MenuAttribute(Key, Class<T>);
static <T> MenuAttribute<T> of(Key, Class<T>);
T cast(Object);
Key key();
Class<T> type();
```

### MenuOptionTarget

`menu.MenuOptionTarget` (interface). Ce qu'une `MenuOption` peut ajouter à un menu pendant son chargement, pour tous les types de menus (coffres, dialogues, formulaires Bedrock).

```java
MenuOptionTarget conditionalName(ConditionalName);
<T> MenuOptionTarget attribute(MenuAttribute<T>, T);
```

### MenuContext

`menu.context.MenuContext` (interface). Où s'exécutent les actions et les conditions : le joueur, le menu et la vue ouverte s'il y en a une, le bouton, les placeholders et la raison de l'exécution.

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

`menu.context.MenuContext.Builder` (classe). Construit un `MenuContext`.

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

`menu.context.MenuTrigger` (enum). Ce qui a déclenché les actions ou les conditions.

Valeurs : `CLICK`, `OPEN`, `CLOSE`, `RENDER`, `DIALOG`, `BEDROCK`, `COMMAND`, `ITEM`, `ANIMATION`, `ANVIL_TEXT`, `ANTI_DUPE`, `OTHER`.

### MenuOpenRequest

`menu.open.MenuOpenRequest` (record). Tout ce qu'il faut pour ouvrir un menu : qui, quel menu, quelle page, l'historique du menu, la raison de l'ouverture et les valeurs données à cette ouverture (`OpenData`).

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

`menu.open.MenuOpenRequest.Builder` (classe). Construit une `MenuOpenRequest`.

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

`menu.open.OpenCause` (record). Pourquoi un menu est ouvert.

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

`menu.open.OpenData` (record). Valeurs données à une ouverture d'un menu, comme le joueur cible ou le home choisi.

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

`menu.open.OpenData.Builder` (classe). Construit un `OpenData`.

```java
OpenData.Builder value(String, String);
OpenData.Builder state(String, String);
OpenData build();
```

### OpenResult

`menu.open.OpenResult` (enum). Le résultat d'une `MenuOpenRequest`.

Valeurs : `OPENED`, `OPENING`, `DENIED`, `CANCELLED`, `FAILED`.

```java
boolean isSuccess();
```

### MenuSettings

`menu.option.MenuSettings` (classe). Les réglages qu'un menu change pour lui-même, écrits dans la section `settings` de son fichier avec les chemins de `config.yml` ; ceux d'un addon vont dans une section au nom de son plugin, en minuscules.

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

`menu.saved.ClearedInventory` (record). L'inventaire d'un joueur vidé par un menu `clear-inventory`, gardé dans les données du joueur jusqu'à sa restitution.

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

`menu.saved.LeaveReason` (enum). Pourquoi l'inventaire d'un joueur est rendu, voir `ClearedInventoryService#leave`.

Valeurs : `CLOSED`, `SWITCH`, `OPEN_FAILED`, `QUIT`, `DEATH`, `SHUTDOWN`, `RECOVERY`.

### MenuHistory

`menu.session.MenuHistory` (classe). Les menus traversés par un joueur avant celui qu'il voit, du plus ancien au plus récent.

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

`menu.session.MenuHistory.Entry` (record). Un menu traversé par le joueur, la page où il était et les valeurs avec lesquelles il avait été ouvert.

```java
new Entry(Menu, int, OpenData);
new Entry(Menu, int);
Menu menu();
int page();
OpenData data();
```

### MenuSession

`menu.session.MenuSession` (interface). Tout ce que zMenu retient des menus d'un joueur : le menu affiché, sa page et les menus traversés.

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

`menu.type.ContainerMenu.Builder` (interface). Construit un `ContainerMenu`.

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

`menu.type.FillItem` (record). L'item placé dans tous les slots d'un menu coffre avant ses boutons.

```java
new FillItem(MenuItem, boolean);
void serialize(ConfigurationSection);
MenuItem item();
boolean useCache();
```

### MenuType

`menu.type.MenuType` (interface). Un type de menu de la famille des coffres, enregistré dans `Registries.MENU_TYPE`.

```java
InventoryType inventoryType();
void load(LoadContext, ContainerMenu.Builder);
```

### CloseReason

`menu.view.CloseReason` (enum). Pourquoi une `MenuView` s'est fermée.

Valeurs : `CLOSED`, `SWITCH`, `DEATH`, `QUIT`, `OPEN_FAILED`.

```java
boolean leavesTheMenus();
```

### SlotRef

`menu.view.SlotRef` (record). Un slot d'une vue : dans le menu, ou dans l'inventaire du joueur en dessous.

```java
new SlotRef(boolean, int);
static SlotRef menu(int);
static SlotRef player(int);
static SlotRef of(boolean, int);
boolean playerInventory();
int index();
```

### ViewState

`menu.view.ViewState` (enum). Où en est une `MenuView` dans son cycle de vie.

Valeurs : `OPENING`, `OPEN`, `CLOSED`.

## Boutons

### ButtonOptionType

`button.ButtonOptionType` (record). Une `ButtonOption` enregistrée dans `Registries.BUTTON_OPTION`.

```java
new ButtonOptionType(Key, Plugin, Class<? extends ButtonOption>);
static ButtonOptionType of(Plugin, Class<? extends ButtonOption>);
Key key();
Plugin plugin();
Class<? extends ButtonOption> optionClass();
```

## Items

### ItemStackService

`item.ItemStackService` (interface). Lit, convertit et compare les items de zMenu.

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

`item.MenuItemBuilder` (interface). Construit un `MenuItem` : depuis `ItemStackService#newItem()` pour un nouvel item, ou `MenuItem#toBuilder()` pour la copie d'un item existant.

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

`item.StaticCheck` (classe). Indique si le contenu d'un item construit est le même pour tous les joueurs et toutes les constructions : pas de placeholder, de balise de valeur ni d'item imbriqué dépendant du joueur.

```java
static boolean fieldsStatic(Object);
static boolean isStatic(Object);
```

### RemovalSource

`item.dupe.RemovalSource` (enum). Ce qu'un joueur a fait d'un item de menu hors de son menu, quand zMenu l'a retiré.

Valeurs : `INTERACT`, `INTERACT_ENTITY`, `PLACE`, `CONSUME`, `DROP`, `PICKUP`, `SWAP`, `CLICK`.

```java
String id();
```

## Dialogues et canvas

### DialogActionLoader

`dialog.DialogActionLoader` (interface). Lit une action d'un bouton de dialogue depuis sa configuration ; sa clé est le `type` avec lequel l'action est écrite.

```java
ZDialogAction load(MenuPlugin, YamlConfiguration, String, File);
```

### Canvas

`dialog.builder.Canvas` (classe). Point de départ des éléments d'un canvas, pour `CanvasBodyBuilder#add(CanvasElementBuilder)`.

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

`dialog.builder.CanvasBodyBuilder` (classe). Un canvas dans le corps d'un dialogue (`type: dialog-canvas`) : sa taille, son texte de repli et ses éléments, construits avec `Canvas`.

```java
static CanvasBodyBuilder builder(int, int);
CanvasBodyBuilder fallback(String...);
CanvasBodyBuilder add(CanvasElementBuilder);
```

### CanvasElementBuilder

`dialog.builder.CanvasElementBuilder` (classe). Un élément de canvas créé par `Canvas` : son nom, son `type` et ses clés.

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

`dialog.builder.DialogBuilder` (classe). Un dialogue écrit en code, sous la forme de la section YAML d'un fichier de dialogue.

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

`dialog.builder.DialogButtonBuilder` (classe). Un bouton du pied d'un dialogue (`notice`, `confirmation.yes`, une entrée de `multi-actions`, `exit-button`) : un label, une infobulle, une largeur et des actions zMenu lancées au clic (`custom-click`).

```java
static DialogButtonBuilder builder();
DialogButtonBuilder label(String);
DialogButtonBuilder tooltip(String);
DialogButtonBuilder width(int);
DialogButtonBuilder actions(List<? extends Map<String, ?>>);
```

### SectionBuilder

`dialog.builder.SectionBuilder` (classe abstraite). Écrit une section YAML clé par clé, dans l'ordre où les clés sont définies.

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

`dialog.button.body.DialogCanvasBody` (classe). Un corps de dialogue dessinant images et textes à des positions en pixels, type `dialog-canvas`.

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

`dialog.button.body.DialogCanvasBody.RealItem` (record). Un élément dessiné comme un vrai item.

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

`dialog.canvas.CanvasBuilder` (interface). Dessine images et textes à des positions en pixels, puis les transforme en composant d'un corps `plain_message` de dialogue.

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

`dialog.canvas.CanvasCondition` (interface). Une condition d'un canvas, comme la clé `visible` d'un élément ou `enabled` d'un widget, lue avec `CanvasManager#condition(String)`.

```java
String raw();
boolean test(CanvasRenderContext);
```

### CanvasElement

`dialog.canvas.CanvasElement` (interface). Une chose dessinée sur un canvas : une image, un texte, un bouton...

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

`dialog.canvas.CanvasElementLoader` (interface). Lit un type d'élément de canvas, choisi par la clé `type` de l'élément.

```java
CanvasElement load(MenuPlugin, String, ConfigurationSection, String);
```

### CanvasLayoutable

`dialog.canvas.CanvasLayoutable` (interface). Un élément de canvas qu'une disposition `row` ou `column` peut placer.

```java
int preferredWidth(Function<String, Optional<ResolvedGlyph>>);
int preferredHeight(Function<String, Optional<ResolvedGlyph>>);
CanvasElement placed(int, int, int, int);
```

### CanvasManager

`dialog.canvas.CanvasManager` (interface). Dessine les canvas de dialogue : images, textes et zones cliquables placés en pixels dans un corps `plain_message`, avec des polices que zMenu génère dans un pack de ressources.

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

`dialog.canvas.CanvasPackTarget` (interface). Livre aux joueurs les fichiers de canvas générés, en général en les ajoutant au pack de ressources d'un autre plugin (Nexo, ItemsAdder, CraftEngine).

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

`dialog.canvas.CanvasRenderContext` (record). Ce dont un élément a besoin pour se dessiner pour un joueur.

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

`dialog.canvas.CanvasScope` (classe). Ce que les éléments partagent pendant un dessin du canvas : un cache des valeurs calculées une fois par dessin, et l'entrée de liste pour laquelle un élément est dessiné.

```java
static CanvasScope create();
CanvasScope withEntry(String, CanvasEntry);
<T> T cached(Object, Supplier<T>);
Optional<String> list();
Optional<CanvasEntry> entry();
```

### CanvasSections

`dialog.canvas.CanvasSections` (classe). Vérifications partagées par les loaders d'éléments de canvas, avec les messages d'erreur des éléments intégrés.

```java
static void rejectUnknownKeys(ConfigurationSection, Set<String>, String, String);
static int requireInt(ConfigurationSection, String, String, String);
static String requireString(ConfigurationSection, String, String, String);
static String texture(String);
static DialogException error(String, String, String);
```

### CanvasStateService

`dialog.canvas.CanvasStateService` (interface). L'état des widgets des canvas de dialogue : des valeurs par joueur, nom de fichier de dialogue et clé, gardées en mémoire uniquement.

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

`dialog.canvas.CanvasStateService.Keep` (enum). Combien de temps une valeur est gardée.

Valeurs : `OPEN`, `SESSION`.

```java
static CanvasStateService.Keep parse(String);
```

### CanvasValue

`dialog.canvas.CanvasValue` (classe). Une valeur d'une clé de canvas pouvant contenir des placeholders : ceux de zMenu puis de PlaceholderAPI sont résolus pour chaque joueur au dessin, et le résultat est lu dans le type de la clé.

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

`dialog.canvas.CanvasVariants` (interface). Rassemble ce que le pack de ressources doit contenir pour qu'un canvas soit dessiné.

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

`dialog.canvas.GeneratedPack` (interface). Les fichiers générés par le gestionnaire de canvas pour les canvas des dialogues chargés.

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

`dialog.canvas.GlyphCell` (record). Une case d'une texture bitmap qu'un canvas peut dessiner : une image entière, ou une case d'une grille d'images partageant une texture.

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

`dialog.canvas.GlyphProvider` (interface). Résout les images d'une source pour les canvas : textures de zMenu, textures vanilla, ou glyphes d'un plugin comme Nexo, ItemsAdder ou CraftEngine.

```java
boolean isAvailable();
Optional<ResolvedGlyph> resolve(String);
Optional<BufferedImage> readTexture(Key);
void reload();
```

### HAlign

`dialog.canvas.HAlign` (enum). L'alignement horizontal d'un texte dans sa boîte.

Valeurs : `LEFT`, `CENTER`, `RIGHT`.

```java
double offset(double, double);
static HAlign parse(String);
```

### PackOverlay

`dialog.canvas.PackOverlay` (record). Un overlay du pack généré : des fichiers chargés seulement par les clients de certains formats de pack, par-dessus les fichiers de base.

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

`dialog.canvas.RealItemElement` (interface). Un élément de canvas pouvant être dessiné comme un vrai item : le client dessine l'item lui-même, exact et animé, au lieu d'une icône générée.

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

`dialog.canvas.RealItemPose` (record). Comment un vrai item est dessiné : sa taille et l'angle de vue.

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

`dialog.canvas.ResolvedGlyph` (record). Une image qu'un canvas peut dessiner, résolue par son `GlyphProvider` à partir d'une référence comme `nexo:menu_items`.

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

`dialog.canvas.source.CanvasEntry` (record). Une entrée d'une `CanvasSource`.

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

`dialog.canvas.source.CanvasEntry.Builder` (classe). Construit une `CanvasEntry`.

```java
CanvasEntry.Builder field(String, String);
CanvasEntry.Builder field(String, Object);
CanvasEntry.Builder item(ItemStack);
CanvasEntry.Builder icon(String);
CanvasEntry build();
```

### CanvasIcons

`dialog.canvas.source.CanvasIcons` (record). Les icônes que les items d'une `CanvasSource` peuvent dessiner.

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

`dialog.canvas.source.CanvasListQuery` (record). Ce qui est demandé à une `CanvasSource`.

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

`dialog.canvas.source.CanvasListSource` (interface). Une source donnant toutes ses entrées : zMenu garde celles qui correspondent au `filter` de la liste et les affiche page par page.

```java
List<CanvasEntry> entries(CanvasListQuery);
```

### CanvasPage

`dialog.canvas.source.CanvasPage` (record). Une page d'une `CanvasPagedSource`.

```java
new CanvasPage(List<CanvasEntry>, int);
List<CanvasEntry> entries();
int total();
```

### CanvasPagedSource

`dialog.canvas.source.CanvasPagedSource` (interface). Une source donnant une page à la fois, pour les listes trop grandes pour être construites entièrement à chaque dessin.

```java
CanvasPage page(CanvasListQuery);
```

### CanvasSource

`dialog.canvas.source.CanvasSource` (interface). Les entrées qu'un plugin donne, par une clé, au widget `list` d'un canvas (`source: "myhomes:homes"`).

```java
CanvasIcons icons();
```

### AbstractCanvasWidget

`dialog.canvas.widget.AbstractCanvasWidget` (classe abstraite). Un élément de canvas avec un état : un ensemble de valeurs, des zones de clic qui changent la valeur, et des visuels choisis selon la valeur.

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

`dialog.canvas.widget.AbstractPagedCanvasWidget` (classe abstraite). Un widget affichant une page parmi plusieurs, avec des boutons précédent et suivant.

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

`dialog.canvas.widget.CanvasTextureValues` (record). Les valeurs qu'un placeholder peut donner dans les textures d'un widget, pour changer d'apparence selon un état, comme `texture-values` d'un panneau.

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

`dialog.canvas.widget.CanvasWidget` (interface). Un élément de canvas qui garde une valeur dans l'état du canvas (`%canvas_<key>%`) et la change au clic.

```java
String key();
CanvasStateService.Keep keep();
String value(CanvasRenderContext);
List<String> problems(int, int);
List<CanvasElement> children();
```

### CanvasWidgetPart

`dialog.canvas.widget.CanvasWidgetPart` (record). Un texte ou un glyphe dessiné par un widget, comme le label d'un toggle ou le bouton moins d'un stepper.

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

`dialog.canvas.widget.CanvasWidgetSettings` (record). Les clés acceptées par tous les widgets : `key`, `default`, `keep`, `x`, `y`, `enabled`, `hover`, `escape-placeholders`, `on-change`, `texture-values` et `texture-default`.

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

`dialog.canvas.widget.PageNavigation` (record). Les boutons précédent et suivant et le texte de page d'un widget paginé (`previous`, `next`, `page-text`).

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

`dialog.canvas.widget.PageNavigation.Button` (record). Un bouton de la navigation.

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

`dialog.canvas.widget.PageNavigation.PageText` (record). Le texte de page : `%page%` et `%pages%`.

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

`dialog.handler.CanvasChange` (interface). Un changement d'une valeur de l'état du canvas, fait par un widget ou une action `canvas-*`, avant son écriture.

```java
Optional<String> element();
String key();
String previous();
String value();
void reject();
boolean isRejected();
```

### CanvasClick

`dialog.handler.CanvasClick` (interface). Un clic sur un élément de canvas : un bouton, un item, le second clic d'un confirm.

```java
String element();
Optional<String> list();
Optional<CanvasEntry> entry();
void cancel();
boolean isCancelled();
void refresh();
```

### DialogHandlers

`dialog.handler.DialogHandlers` (interface). Les handlers d'un plugin : du code Java lancé sur les clics, changements et réponses des dialogues, lié par le nom du dialogue et de son élément, de sa clé ou de son bouton.

```java
DialogHandlers onClick(String, String, Consumer<CanvasClick>);
DialogHandlers onChange(String, String, Consumer<CanvasChange>);
DialogHandlers onResponse(String, String, Consumer<DialogResponse>);
void clear();
```

### DialogInteraction

`dialog.handler.DialogInteraction` (interface). Une action d'un joueur dans un dialogue : un clic sur son canvas, un changement d'une valeur, une réponse.

```java
Player player();
DialogInventory dialog();
String dialogName();
OpenData data();
String state(String);
```

### DialogResponse

`dialog.handler.DialogResponse` (interface). Une réponse à un dialogue : un clic sur un bouton lançant des actions zMenu (`custom-click`), avec les valeurs de ses champs.

```java
String button();
Map<String, String> inputs();
void cancel();
boolean isCancelled();
```

## Animations

### Animation

`animation.slot.Animation` (record). Une animation connue par une clé : un fichier du dossier `animations` (`zmenu:`), une animation enregistrée par un plugin, ou l'animation d'un inventaire (la clé de l'inventaire).

```java
new Animation(Key, SlotAnimationSettings);
String name();
Key key();
SlotAnimationSettings settings();
```

### AnimationContext

`animation.slot.AnimationContext` (record). Ce qu'une `SlotAnimation` doit ordonner, et pour qui.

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

`animation.slot.AnimationHistory` (interface). Retient les animations d'ouverture qu'un joueur a déjà vues, pour ne pas rejouer trop tôt une animation jouée une seule fois (`once`) ou avec un délai.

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

`animation.slot.AnimationManager` (interface). Contient les animations nommées, pour qu'un inventaire, une action ou un autre plugin en utilise une par sa clé.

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

`animation.slot.AnimationPlayMode` (enum). Quand l'animation d'ouverture d'un inventaire peut être jouée.

Valeurs : `ALWAYS`, `ONCE`, `ONCE_FOREVER`.

```java
boolean isPersistent();
boolean isOnce();
boolean canPlay(Long, long, long);
static AnimationPlayMode parse(String, AnimationPlayMode);
```

### AnimationPlayback

`animation.slot.AnimationPlayback` (enum). Comment une animation est jouée sur un inventaire.

Valeurs : `REVEAL`, `OVERLAY`, `CONCEAL`.

```java
boolean hidesButtons();
static AnimationPlayback parse(String, AnimationPlayback);
```

### AnimationSlots

`animation.slot.AnimationSlots` (classe). Réunit les slots du menu et ceux de l'inventaire du joueur dans l'espace unique où une animation est disposée.

```java
static int PLAYER_SIZE;
static int totalSize(int);
static int fromPlayer(int, int);
static int toPlayer(int, int);
static boolean isPlayer(int, int);
```

### CustomAnimation

`animation.slot.CustomAnimation` (classe abstraite). Une animation écrite en code plutôt que dans un fichier.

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

`animation.slot.SlotAnimation` (interface). Décide de l'ordre dans lequel les slots d'un inventaire apparaissent à l'ouverture.

```java
List<Integer> order(int, List<Integer>);
List<Integer> order(AnimationContext);
void serialize(ConfigurationSection);
```

### SlotAnimationLoader

`animation.slot.SlotAnimationLoader` (classe abstraite). Construit une `SlotAnimation` à partir des options écrites à côté du `type` d'un groupe.

```java
new SlotAnimationLoader(Key, Key...);
Key key();
List<Key> aliases();
SlotAnimation create(Map<String, Object>);
```

### CheckerboardSlotAnimation

`animation.slot.order.CheckerboardSlotAnimation` (classe). Affiche d'abord un slot sur deux puis comble les trous : l'inventaire apparaît en damier avant d'être complet.

```java
new CheckerboardSlotAnimation();
```

### ColumnsSlotAnimation

`animation.slot.order.ColumnsSlotAnimation` (classe). Affiche les slots colonne par colonne, de gauche à droite, chaque colonne de haut en bas.

```java
new ColumnsSlotAnimation();
```

### CustomSlotAnimation

`animation.slot.order.CustomSlotAnimation` (classe). Affiche les slots dans l'ordre où ils sont listés.

```java
new CustomSlotAnimation(List<Integer>);
```

### FromCenterSlotAnimation

`animation.slot.order.FromCenterSlotAnimation` (classe). Affiche d'abord les slots les plus proches du centre, puis s'étend vers l'extérieur.

```java
new FromCenterSlotAnimation();
```

### HorizontalSnakeSlotAnimation

`animation.slot.order.HorizontalSnakeSlotAnimation` (classe). Affiche les slots ligne par ligne en alternant le sens de chaque ligne, comme un serpent partant du coin supérieur gauche.

```java
new HorizontalSnakeSlotAnimation();
```

### MatrixSlotAnimation

`animation.slot.order.MatrixSlotAnimation` (classe). Affiche les slots dans l'ordre dessiné dans une matrice.

```java
new MatrixSlotAnimation(List<String>);
```

### RandomSlotAnimation

`animation.slot.order.RandomSlotAnimation` (classe). Affiche les slots dans un ordre aléatoire.

```java
new RandomSlotAnimation();
new RandomSlotAnimation(Random);
```

### SequentialSlotAnimation

`animation.slot.order.SequentialSlotAnimation` (classe). Affiche les slots du premier au dernier, de gauche à droite et ligne par ligne.

```java
new SequentialSlotAnimation();
```

### SlotGrid

`animation.slot.order.SlotGrid` (classe). Méthodes partagées par les implémentations de `SlotAnimation` basées sur une grille.

```java
static int CHEST_WIDTH;
static int width(int);
static int height(int);
```

### SpiralSlotAnimation

`animation.slot.order.SpiralSlotAnimation` (classe). Affiche les slots en spirale vers l'intérieur, depuis le coin supérieur gauche, dans le sens horaire.

```java
new SpiralSlotAnimation();
```

### VerticalSnakeSlotAnimation

`animation.slot.order.VerticalSnakeSlotAnimation` (classe). Affiche les slots colonne par colonne en alternant le sens de chaque colonne, comme un serpent partant du coin supérieur gauche.

```java
new VerticalSnakeSlotAnimation();
```

### WaveSlotAnimation

`animation.slot.order.WaveSlotAnimation` (classe). Affiche les slots en balayage diagonal, du coin supérieur gauche au coin inférieur droit.

```java
new WaveSlotAnimation();
```

### AnimationAnchor

`animation.slot.settings.AnimationAnchor` (record). Un instant d'une animation, écrit dans l'unité qui convient à l'auteur.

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

`animation.slot.settings.AnimationAnchor.Type` (enum). Les types d'ancre.

Valeurs : `START`, `END`, `MILLIS`, `GROUP_START`, `GROUP_END`.

### AnimationSeed

`animation.slot.settings.AnimationSeed` (record). D'où vient l'aléatoire d'une animation.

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

`animation.slot.settings.AnimationSeed.Type` (enum). Les types de graine.

Valeurs : `RANDOM`, `PLAYER`, `FIXED`.

### AnimationVariant

`animation.slot.settings.AnimationVariant` (record). Une des animations qu'un menu peut jouer, et sa probabilité par rapport aux autres.

```java
new AnimationVariant(String, SlotAnimationSettings, int);
void serialize(ConfigurationSection);
String name();
SlotAnimationSettings settings();
int weight();
```

### ButtonAnimationSettings

`animation.slot.settings.ButtonAnimationSettings` (record). Comment un bouton participe à l'animation d'ouverture de son inventaire.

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

`animation.slot.settings.SlotAnimationGroup` (record). Comment un groupe de slots apparaît.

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

`animation.slot.settings.SlotAnimationSettings` (record). Réglages de l'animation jouée à l'ouverture d'un inventaire.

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

`animation.slot.settings.idle.ButtonIdleAnimation` (record). Une animation qu'un bouton joue sur ses propres slots tant que le menu reste ouvert.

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

`animation.slot.settings.idle.IdleFrame` (record). Une étape d'une `ButtonIdleAnimation`.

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

`animation.slot.settings.item.AnimationKeyframe` (record). Un moment de la vie d'un `TemporaryItem` : son apparence à partir de là, ou le moment où il disparaît.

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

`animation.slot.settings.item.ItemChoice` (record). Un des items qu'une image clé peut afficher, et sa probabilité par rapport aux autres.

```java
new ItemChoice(MenuItem);
new ItemChoice(MenuItem, int);
void serialize(ConfigurationSection);
MenuItem item();
int weight();
```

### TemporaryItem

`animation.slot.settings.item.TemporaryItem` (record). Un item qui n'existe que pendant l'animation d'ouverture.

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

## Commandes

### RegisteredCommand

`command.RegisteredCommand` (record). Une commande enregistrée par le `CommandManager` : celle d'un fichier de commande, ou d'un addon depuis le code.

```java
new RegisteredCommand(Plugin, CommandNodeDefinition, File);
String name();
Plugin plugin();
CommandNodeDefinition definition();
File file();
```

### CommandArgumentType

`command.argument.CommandArgumentType` (interface). Un type qu'un argument peut avoir dans un fichier de commande (`type: player`, `type: integer`...), enregistré dans `Registries.COMMAND_ARGUMENT_TYPE`.

```java
static CommandArgumentType of(String, Function<ConfigurationSection, ArgumentType<?>>, SimpleCommandArgumentType.Reader);
String getType();
ArgumentType<?> createArgumentType(ConfigurationSection);
CommandArgumentValue read(CommandContext<CommandSourceStack>, String);
Key key();
```

### CommandArgumentValue

`command.argument.CommandArgumentValue` (record). La valeur d'un argument de commande analysé.

```java
new CommandArgumentValue(Object, String);
static CommandArgumentValue of(String);
Object value();
String text();
```

### SimpleCommandArgumentType

`command.argument.SimpleCommandArgumentType` (classe). Un `CommandArgumentType` fait d'une fabrique et d'un lecteur, construit avec `CommandArgumentType.of(...)`.

```java
new SimpleCommandArgumentType(String, Function<ConfigurationSection, ArgumentType<?>>, SimpleCommandArgumentType.Reader);
```

### SimpleCommandArgumentType.Reader

`command.argument.SimpleCommandArgumentType.Reader` (interface). Lit la valeur d'un argument analysé, voir `CommandArgumentType#read`.

```java
CommandArgumentValue read(CommandContext<CommandSourceStack>, String);
```

### CommandArgumentDefinition

`command.node.CommandArgumentDefinition` (record). Un argument positionnel d'un nœud de commande.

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

`command.node.CommandExecution` (record). Ce que fait un nœud de commande : exécuter les `requirements` (chacun lance ses actions de succès ou de refus, sans arrêter la commande), puis les `actions`, puis ouvrir `inventory`.

```java
new CommandExecution(String, List<Action>, List<Requirement>);
String inventory();
List<Action> actions();
List<Requirement> requirements();
```

### CommandFlagDefinition

`command.node.CommandFlagDefinition` (record). Un flag d'un nœud de commande (`--name`), donné après les arguments dans n'importe quel ordre.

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

`command.node.CommandNodeDefinition` (record). Une commande YAML, ou l'une de ses sous-commandes : tous les nœuds ont les mêmes clés.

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

`command.node.CommandNodeDefinition.Builder` (classe). Construit une `CommandNodeDefinition` ; voir `builder(String)`.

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

`command.node.CommandSenderType` (enum). Qui peut lancer un nœud de commande YAML, écrit `sender: any`, `player` ou `console`.

Valeurs : `ANY`, `PLAYER`, `CONSOLE`.

## Textes et placeholders

### AbstractTextService

`text.AbstractTextService` (classe abstraite). Un `TextService` autour d'une instance construite par une sous-classe : les balises supplémentaires et la configuration qui lui sont appliquées.

```java
new AbstractTextService(MiniMessageFlow);
static NumberStyle numberStyle(String);
```

### TextService

`text.TextService` (interface). L'instance MiniMessageFlow avec laquelle zMenu formate tous ses textes, et ce qui la configure.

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

`text.TextTag` (record). Des balises MiniMessage ajoutées au moteur de texte de zMenu, une entrée de `Registries.TEXT_TAG`.

```java
new TextTag(Key, TagResolver);
static TextTag of(String, Tag);
static TextTag of(String, TagResolver);
Key key();
TagResolver resolver();
```

### PlaceholderContext

`text.placeholder.PlaceholderContext` (record). Ce pour quoi un `ZMenuPlaceholder` est résolu.

```java
new PlaceholderContext(OfflinePlayer, String);
Player onlinePlayer();
OfflinePlayer player();
String argument();
```

### PlaceholderService

`text.placeholder.PlaceholderService` (interface). Résout les placeholders `%zmenu_…%` de `Registries.PLACEHOLDER`.

```java
static PlaceholderService installed();
static void install(PlaceholderService);
ZMenuPlaceholder find(String);
PlaceholderValue resolve(String, OfflinePlayer);
String parse(String, OfflinePlayer);
```

### PlaceholderValue

`text.placeholder.PlaceholderValue` (interface). Ce qu'un `ZMenuPlaceholder` donne pour une clé : un texte formaté, un texte affiché tel quel, un composant, ou rien.

```java
static PlaceholderValue text(String);
static PlaceholderValue plain(String);
static PlaceholderValue component(Component);
static PlaceholderValue none();
String asText();
```

### PlaceholderValue.ComponentValue

`text.placeholder.PlaceholderValue.ComponentValue` (record). Un composant, inséré tel quel.

```java
new ComponentValue(Component);
Component component();
```

### PlaceholderValue.None

`text.placeholder.PlaceholderValue.None` (classe). Aucune valeur.

### PlaceholderValue.Plain

`text.placeholder.PlaceholderValue.Plain` (record). Un texte brut, affiché tel quel.

```java
new Plain(String);
String value();
```

### PlaceholderValue.Text

`text.placeholder.PlaceholderValue.Text` (record). Un texte formaté, lu par le moteur de texte.

```java
new Text(String);
String value();
```

### ZMenuPlaceholder

`text.placeholder.ZMenuPlaceholder` (interface). Un placeholder `%zmenu_<name>%`, enregistré dans `Registries.PLACEHOLDER`.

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

`text.placeholder.ZMenuPlaceholder.Builder` (classe). Construit un `ZMenuPlaceholder` : indiquer s'il a besoin d'un joueur, puis comment il est résolu.

```java
ZMenuPlaceholder.Builder withoutPlayer(String);
ZMenuPlaceholder resolve(Function<PlaceholderContext, PlaceholderValue>);
ZMenuPlaceholder text(Function<PlaceholderContext, String>);
ZMenuPlaceholder plain(Function<PlaceholderContext, String>);
ZMenuPlaceholder component(Function<PlaceholderContext, Component>);
```

### ZMenuPlaceholder.Match

`text.placeholder.ZMenuPlaceholder.Match` (enum). Comment un placeholder correspond à une clé.

Valeurs : `EXACT`, `PREFIX`.

## Registres

### AutoRegistration

`registry.AutoRegistration` (record). Ce que `MenuPlugin#registerAutoClasses(Plugin)` a enregistré pour un addon.

```java
new AutoRegistration(Map<String, Integer>, List<String>);
int total();
boolean isSuccessful();
Map<String, Integer> registered();
List<String> failures();
```

### KeyedRegistry

`registry.KeyedRegistry` (interface). Une vue en lecture seule d'un registre : des valeurs de type `T` indexées par leur `Key`, avec des alias optionnels.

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

`registry.OwnedRegistry` (interface). Un `WritableRegistry` vu par un addon, donné par `RegistrationContext#registry(RegistryType)` : tout ce qu'il ajoute lui appartient et est retiré (ou annulé) quand l'addon est désactivé.

```java
<V extends T> V register(V, Key...);
T replace(T);
<V extends T> V registerOrReplace(V);
T compose(Key, UnaryOperator<T>);
boolean unregister(Key);
```

### RegistrationContext

`registry.RegistrationContext` (interface). Ce qu'un addon enregistre auprès de zMenu, donné au callback de `MenuPlugin#registerAddon(Plugin, Consumer)`.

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

`registry.RegistrationException` (classe). Lancée quand une valeur ne peut pas être enregistrée : registre gelé, clé déjà prise, ou valeur d'un autre type que celui du registre.

```java
new RegistrationException(String);
```

### Registries

`registry.Registries` (classe). Les registres de zMenu, par `RegistryType`.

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

`registry.RegistryAccess` (interface). Accès en lecture à tous les registres, par type ou par clé.

```java
<T extends Keyed> KeyedRegistry<T> registry(RegistryType<T>);
Optional<KeyedRegistry<?>> find(Key);
Collection<RegistryType<?>> types();
```

### RegistryKey

`registry.RegistryKey` (record). Une référence à une entrée d'un registre, résolue à la demande avec `resolve(RegistryAccess)`.

```java
new RegistryKey(RegistryType<T>, Key);
static <T extends Keyed> RegistryKey<T> of(RegistryType<T>, Key);
Optional<T> resolve(RegistryAccess);
RegistryType<T> registry();
Key id();
```

### RegistryListener

`registry.RegistryListener` (interface). Prévenu des changements d'un registre, une fois chaque changement lisible.

```java
void onRegister(Key, T, String);
void onReplace(Key, T, T, String);
void onUnregister(Key, T);
void onReload(ReloadReport);
```

### RegistryManager

`registry.RegistryManager` (interface). Tous les registres de zMenu.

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

`registry.RegistryType` (record). Identifie un registre : sa clé, le type de ses valeurs et comment il accepte des entrées.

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

`registry.RegistryType.Kind` (enum). Comment un registre accepte des entrées pendant la vie du serveur.

Valeurs : `STATIC`, `RELOADABLE`, `OPEN`.

### WritableRegistry

`registry.WritableRegistry` (interface). Le côté écriture d'un `KeyedRegistry`, utilisé quand les plugins enregistrent leurs entrées.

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

`registry.reload.ReloadContext` (interface). Donné à un `ReloadableProvider` pendant la construction d'un nouveau snapshot.

```java
String owner();
RegistryAccess registries();
<V extends T> V register(V);
KeyedRegistry<T> previous();
void onPublish(Runnable);
```

### ReloadReport

`registry.reload.ReloadReport` (record). Ce qu'un rechargement d'un registre rechargeable a trouvé.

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

`registry.reload.ReloadReport.Issue` (record). Un problème signalé pendant un rechargement.

```java
new Issue(ReloadReport.Severity, String, Key, String);
ReloadReport.Severity severity();
String owner();
Key subject();
String message();
```

### ReloadReport.Severity

`registry.reload.ReloadReport.Severity` (enum). La gravité d'une `Issue`.

Valeurs : `WARNING`, `ERROR`.

### ReloadReporter

`registry.reload.ReloadReporter` (interface). Rassemble les problèmes rencontrés pendant la construction d'un snapshot.

```java
void report(ReloadReport.Severity, Key, String);
void error(String);
void error(Key, String);
void warn(String);
void warn(Key, String);
```

### ReloadValidator

`registry.reload.ReloadValidator` (interface). Vérifie un nouveau snapshot une fois tous les fournisseurs passés, avant qu'il remplace l'actuel.

```java
void validate(KeyedRegistry<T>, RegistryAccess, ReloadReporter);
```

### ReloadableProvider

`registry.reload.ReloadableProvider` (interface). Fournit des entrées à un registre rechargeable, en général en lisant des fichiers.

```java
void provide(ReloadContext<T>);
```

### ReloadableRegistry

`registry.reload.ReloadableRegistry` (interface). Un registre reconstruit par ses fournisseurs à chaque rechargement.

```java
long generation();
```

## Réglages

### ApplyMode

`settings.ApplyMode` (enum). Quand la nouvelle valeur d'un `Setting` prend effet.

Valeurs : `LIVE`, `RELOAD`, `RESTART`.

### BooleanSettingBuilder

`settings.BooleanSettingBuilder` (classe). Construit un `Setting` booléen.

```java
BooleanSettingBuilder labels(String, String);
```

### ChoiceSettingType

`settings.ChoiceSettingType` (interface). Un `SettingType` dont les valeurs forment une liste finie connue, affichée comme un choix et non un champ de texte.

```java
List<T> choices();
```

### DurationSettingBuilder

`settings.DurationSettingBuilder` (classe). Construit un `Setting` de `Duration`.

```java
DurationSettingBuilder min(Duration);
DurationSettingBuilder max(Duration);
DurationSettingBuilder range(Duration, Duration);
```

### DurationSettingType

`settings.DurationSettingType` (classe). Des `Duration`.

```java
ChronoUnit unit();
Object write(Duration);
String format(Duration);
String format(Object);
Object write(Object);
```

### EnumSettingBuilder

`settings.EnumSettingBuilder` (classe). Construit un `Setting` contenant une constante d'un enum.

```java
EnumSettingBuilder<E> choiceLabel(Function<? super E, String>);
EnumSettingBuilder<E> allowed(E...);
```

### EnumSettingType

`settings.EnumSettingType` (classe). Les constantes d'un enum, lues par leur nom sans tenir compte de la casse ; `-` et les espaces sont lus comme `_`.

```java
Class<E> enumClass();
Object write(E);
String format(E);
String format(Object);
Object write(Object);
```

### GenericSettingBuilder

`settings.GenericSettingBuilder` (classe). Construit un `Setting` de n'importe quel `SettingType`, comme celui d'un addon.

### ListSettingBuilder

`settings.ListSettingBuilder` (classe). Construit un `Setting` contenant une liste.

```java
ListSettingBuilder<E> size(int, int);
ListSettingBuilder<E> each(SettingValidator<? super E>);
ListSettingBuilder<E> choiceLabel(Function<? super E, String>);
```

### ListSettingType

`settings.ListSettingType` (classe). Des listes immuables d'un autre `SettingType`.

```java
SettingType<E> elementType();
Object write(List<E>);
String format(List<E>);
String format(Object);
Object write(Object);
```

### NumberSettingBuilder

`settings.NumberSettingBuilder` (classe). Construit un `Setting` numérique.

```java
NumberSettingBuilder<N> min(N);
NumberSettingBuilder<N> max(N);
NumberSettingBuilder<N> range(N, N);
NumberSettingBuilder<N> step(N);
```

### Setting

`settings.Setting` (classe). Une option d'un plugin, déclarée une seule fois : sa clé, sa place dans le fichier, son type, sa valeur par défaut, sa vérification et son affichage.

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

`settings.SettingAttribute` (classe). Une clé typée pour les indications d'affichage d'un `Setting` : ce dont un éditeur (dialogue, formulaire Bedrock, commande) a besoin pour le montrer, sans faire partie de sa valeur.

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

`settings.SettingBuilder` (classe abstraite). Ce que tous les constructeurs de `Setting` ont en commun.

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

`settings.SettingCategory` (classe). Un groupe de `Setting`, affiché comme une page de l'éditeur de réglages.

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

`settings.SettingCategory.Builder` (classe). Construit une `SettingCategory`.

```java
SettingCategory.Builder label(String);
SettingCategory.Builder description(String);
SettingCategory.Builder icon(Material);
SettingCategory.Builder permission(String);
SettingCategory build();
```

### SettingChange

`settings.SettingChange` (record). Un réglage dont la valeur diffère entre deux snapshots.

```java
new SettingChange(Setting<T>, T, T);
Setting<T> setting();
T oldValue();
T newValue();
```

### SettingListener

`settings.SettingListener` (interface). Prévenu quand la valeur d'un `Setting` a changé.

```java
void onChange(T, T);
```

### SettingMessage

`settings.SettingMessage` (classe). Un message traduisible sur un réglage (un problème, une aide, le résultat d'un changement) : une clé, le texte anglais et ses valeurs.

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

`settings.SettingMessages` (classe). Les `SettingMessage` intégrés : problèmes des types et validateurs, aides de l'éditeur et résultats d'une validation.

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

`settings.SettingProblem` (record). Un problème avec la valeur d'un réglage, trouvé en lisant un fichier.

```java
new SettingProblem(Setting<?>, SettingMessage);
Setting<?> setting();
SettingMessage message();
```

### SettingResult

`settings.SettingResult` (classe). Le résultat de la lecture, de l'analyse ou de la validation d'une valeur : une valeur, des problèmes, ou les deux.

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

`settings.SettingType` (interface). Comment les valeurs d'un type de `Setting` sont lues d'un fichier, réécrites, saisies par un joueur et affichées.

```java
String id();
SettingResult<T> read(Object);
Object write(T);
SettingResult<T> parse(String);
String format(T);
```

### SettingTypes

`settings.SettingTypes` (classe). Les `SettingType` intégrés.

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

`settings.SettingValidator` (interface). Vérifie une valeur d'un `Setting`.

```java
SettingMessage check(T);
```

### SettingValidators

`settings.SettingValidators` (classe). Les `SettingValidator` courants.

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

`settings.Settings` (interface). Les réglages actifs d'un `SettingsSchema` enregistré par un plugin avec `SettingsService#register` : les valeurs actuelles, comment les changer et être prévenu de leurs changements.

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

`settings.SettingsChangeCause` (enum). Pourquoi les valeurs de `Settings` ont changé.

Valeurs : `EDIT`, `RELOAD`.

### SettingsCommitResult

`settings.SettingsCommitResult` (record). Le résultat de `SettingsTransaction#commit`.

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

`settings.SettingsCommitStatus` (enum). Le statut du résultat de `SettingsTransaction#commit`.

Valeurs : `APPLIED`, `NO_CHANGES`, `INVALID`, `DENIED`, `CONFLICT`, `CANCELLED`, `FAILED`.

### SettingsListener

`settings.SettingsListener` (interface). Prévenu quand des valeurs de `Settings` ont changé.

```java
void onUpdate(SettingsUpdate);
```

### SettingsLoad

`settings.SettingsLoad` (record). Ce que `SettingsSchema#read` a trouvé dans un fichier.

```java
new SettingsLoad(SettingsSnapshot, List<SettingProblem>);
SettingsSnapshot snapshot();
List<SettingProblem> problems();
```

### SettingsSchema

`settings.SettingsSchema` (classe). Les réglages d'un fichier d'un plugin, avec leurs catégories, dans l'ordre d'affichage.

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

`settings.SettingsSchema.Builder` (classe). Construit un `SettingsSchema`.

```java
SettingsSchema.Builder title(String);
SettingsSchema.Builder file(String);
SettingsSchema.Builder categories(SettingCategory...);
SettingsSchema.Builder settings(Setting<?>...);
SettingsSchema.Builder settings(Collection<? extends Setting<?>>);
SettingsSchema build();
```

### SettingsService

`settings.SettingsService` (interface). Enregistre les `SettingsSchema` des plugins et donne leurs `Settings` actifs.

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

`settings.SettingsSnapshot` (classe). Les valeurs de tous les réglages d'un `SettingsSchema` à un instant donné.

```java
SettingsSchema schema();
<T> SettingsSnapshot with(Setting<T>, T);
List<SettingChange<?>> changesSince(SettingsSnapshot);
```

### SettingsTexts

`settings.SettingsTexts` (interface). Les textes que les éditeurs affichent pour les réglages : ceux du schéma, sauf si le serveur les remplace dans `lang/<language>/settings-texts.yml` de zMenu.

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

`settings.SettingsTransaction` (interface). Des changements en attente sur des `Settings`, faits sur une copie des valeurs et appliqués ensemble par `commit`.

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

`settings.SettingsUpdate` (record). Des valeurs de `Settings` qui viennent de changer, données à un `SettingsListener`.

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

`settings.SettingsView` (interface). Les valeurs des réglages d'un schéma, en lecture seule.

```java
<T> T get(Setting<T>);
```

### TextSettingBuilder

`settings.TextSettingBuilder` (classe). Construit un `Setting` de texte.

```java
TextSettingBuilder maxLength(int);
TextSettingBuilder notBlank();
TextSettingBuilder matches(String, String);
TextSettingBuilder multiline();
```

## Stockage

### StorageReadException

`storage.StorageReadException` (classe). Une lecture du `StorageManager` a échoué : les données sont inconnues, ce qui est différent d'absentes.

```java
new StorageReadException(String, Throwable);
```

### AnimationStore

`storage.spi.AnimationStore` (interface). Quand chaque joueur a vu pour la dernière fois les animations de slots qui s'en souviennent (jouées une fois, ou avec un délai).

```java
CompletableFuture<Map<String, Long>> load(UUID);
CompletableFuture<Void> markPlayed(UUID, String, long);
CompletableFuture<Void> clear(UUID, String);
CompletableFuture<Set<UUID>> players();
```

### InventoryLogStore

`storage.spi.InventoryLogStore` (interface). Le journal des inventaires ouverts par les joueurs, tenu quand `enable-player-open-inventory-logs` est activé.

```java
CompletableFuture<Void> append(List<InventoryOpenRecord>);
```

### InventoryOpenRecord

`storage.spi.InventoryOpenRecord` (record). Un inventaire ouvert par un joueur.

```java
new InventoryOpenRecord(UUID, String, String, int, List<String>);
UUID playerId();
String plugin();
String inventory();
int page();
List<String> previousInventories();
```

### MessageBroker

`storage.spi.MessageBroker` (interface). Transporte les `StorageEvent` entre les serveurs qui partagent un stockage.

```java
CompletableFuture<Void> publish(List<StorageEvent>);
void subscribe(Consumer<StorageEvent>);
void pollSoon(long);
```

### SavedInventoryStore

`storage.spi.SavedInventoryStore` (interface). Les inventaires de joueurs que zMenu retire pendant qu'un menu `clear-inventory` est ouvert, pour les rendre après un crash.

```java
CompletableFuture<Map<UUID, String>> loadAll();
CompletableFuture<Optional<String>> load(UUID);
CompletableFuture<Void> save(UUID, String);
CompletableFuture<Void> delete(UUID);
```

### SessionStore

`storage.spi.SessionStore` (interface). Sur quel serveur est chaque joueur, et quels serveurs tournent, pour les stockages partagés.

```java
CompletableFuture<Optional<SessionStore.PlayerSession>> load(UUID);
CompletableFuture<Void> claim(UUID, String, long);
CompletableFuture<Void> release(UUID, String);
CompletableFuture<Optional<SessionStore.ServerInstance>> loadServer(String);
CompletableFuture<Void> heartbeat(String, String, long);
```

### SessionStore.PlayerSession

`storage.spi.SessionStore.PlayerSession` (record). Le dernier serveur à avoir pris en charge un joueur.

```java
new PlayerSession(UUID, String, boolean, long);
UUID playerId();
String serverId();
boolean online();
long heartbeat();
```

### SessionStore.ServerInstance

`storage.spi.SessionStore.ServerInstance` (record). Le dernier signe de vie d'un serveur.

```java
new ServerInstance(String, String, long);
String serverId();
String instanceId();
long heartbeat();
```

### StorageCapability

`storage.spi.StorageCapability` (enum). Ce qu'un `StorageProvider` sait faire, pour que zMenu s'y adapte.

Valeurs : `PERSISTENT`, `SHARED`, `ATOMIC_INCREMENT`, `EXPORT`.

### StorageContext

`storage.spi.StorageContext` (record). Ce que zMenu donne à un `StorageProvider` à son ouverture.

```java
new StorageContext(Plugin, ConfigurationSection, File, Logger, String);
Plugin plugin();
ConfigurationSection configuration();
File dataFolder();
Logger logger();
String serverId();
```

### StorageEvent

`storage.spi.StorageEvent` (interface). Un changement qu'un serveur annonce aux autres par un `MessageBroker`.

```java
String origin();
```

### StorageEvent.NameCleared

`storage.spi.StorageEvent.NameCleared` (record). Un nom a été supprimé pour tous les propriétaires d'une portée.

```java
new NameCleared(String, VariableScope, String);
VariableScope scope();
String name();
```

### StorageEvent.OwnerCleared

`storage.spi.StorageEvent.OwnerCleared` (record). Toutes les variables d'un propriétaire dans une portée ont été supprimées.

```java
new OwnerCleared(String, VariableScope, String);
VariableScope scope();
String owner();
```

### StorageEvent.ScopeCleared

`storage.spi.StorageEvent.ScopeCleared` (record). Toutes les variables d'une portée ont été supprimées.

```java
new ScopeCleared(String, VariableScope);
VariableScope scope();
```

### StorageEvent.SessionFlushRequested

`storage.spi.StorageEvent.SessionFlushRequested` (record). Un serveur accueille un joueur encore tenu par un autre, comme lors d'un changement de serveur derrière un proxy : ce dernier enregistre ses changements et répond avec `SessionFlushed`.

```java
new SessionFlushRequested(String, UUID, UUID);
UUID playerId();
UUID requestId();
```

### StorageEvent.SessionFlushed

`storage.spi.StorageEvent.SessionFlushed` (record). La réponse à un `SessionFlushRequested` : tout ce que le joueur a changé sur le serveur émetteur est enregistré, et ses changements suivants y sont enregistrés et annoncés aussitôt.

```java
new SessionFlushed(String, UUID, UUID);
UUID playerId();
UUID requestId();
```

### StorageEvent.SessionReleased

`storage.spi.StorageEvent.SessionReleased` (record). Un joueur a quitté un serveur et tous ses changements y sont enregistrés : le serveur suivant peut lire ses variables.

```java
new SessionReleased(String, UUID);
UUID playerId();
```

### StorageEvent.VariableChanged

`storage.spi.StorageEvent.VariableChanged` (record). Une variable a été définie, incrémentée ou supprimée.

```java
new VariableChanged(String, VariableRef);
VariableRef ref();
```

### StorageProvider

`storage.spi.StorageProvider` (interface). Un endroit où zMenu garde ses données : une base SQL, un stockage en mémoire, ou celui ajouté par un addon.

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

`storage.spi.UnappliedMutationsException` (classe). Fait échouer `VariableStore#apply(List)` quand le stockage s'est arrêté au milieu d'un lot qu'il n'écrit pas en une transaction.

```java
new UnappliedMutationsException(List<VariableMutation>, Throwable);
List<VariableMutation> getUnapplied();
```

### VariableMutation

`storage.spi.VariableMutation` (interface). Un changement d'une variable, appliqué par `VariableStore#apply(List)`.

```java
VariableRef ref();
```

### VariableMutation.Delete

`storage.spi.VariableMutation.Delete` (record). Supprime la valeur.

```java
new Delete(VariableRef);
```

### VariableMutation.Increment

`storage.spi.VariableMutation.Increment` (record). Ajoute à la valeur directement dans la base, pour que les incréments simultanés de plusieurs serveurs s'additionnent.

```java
new Increment(VariableRef, BigDecimal, long);
BigDecimal delta();
long expiresAtIfCreated();
```

### VariableMutation.Set

`storage.spi.VariableMutation.Set` (record). Remplace la valeur.

```java
new Set(Variable);
Variable variable();
```

### VariableStore

`storage.spi.VariableStore` (interface). Les variables de toutes les portées : données de joueur, valeurs par serveur et valeurs partagées par tous les serveurs.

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

`storage.spi.WorldVisitStore` (interface). Les mondes visités par chaque joueur, pour les items donnés à la première visite d'un monde.

```java
CompletableFuture<Set<String>> load(UUID);
CompletableFuture<Void> markVisited(UUID, String);
CompletableFuture<Set<UUID>> players();
```

## Variables

### Variable

`variable.Variable` (record). La valeur d'une variable à un instant donné.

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

`variable.VariableRef` (record). Identifie une variable : sa portée, son propriétaire dans la portée, et son nom.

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

`variable.VariableScope` (enum). À qui appartient une variable.

Valeurs : `PLAYER`, `SERVER`, `GLOBAL`.

```java
static VariableScope parse(String);
String id();
```

### VariableService

`variable.VariableService` (interface). Lit et écrit les variables de toutes les portées : données de joueur, valeurs par serveur et valeurs partagées par tous les serveurs.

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

## Événements

### AnimationEndEvent

`event.AnimationEndEvent` (classe). Appelé quand une animation est finie, qu'elle soit allée au bout ou ait été écourtée par une autre animation, la fermeture de l'inventaire ou l'arrêt du serveur.

```java
new AnimationEndEvent(Player, MenuView, Animation, AnimationPlayback, boolean);
Player getPlayer();
MenuView getInventory();
Animation getAnimation();
AnimationPlayback getPlayback();
boolean isCompleted();
```

### AnimationStartEvent

`event.AnimationStartEvent` (classe). Appelé avant qu'une animation commence sur un inventaire.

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

`event.CanvasClickEvent` (classe). Appelé quand un joueur clique sur un élément de canvas (un bouton, un item, le second clic d'un confirm), avant les handlers et les actions YAML de l'élément.

```java
new CanvasClickEvent(CanvasClick);
CanvasClick getClick();
Player getPlayer();
```

### CanvasStateChangeEvent

`event.CanvasStateChangeEvent` (classe). Appelé avant qu'un widget ou une action `canvas-*` change une valeur de l'état du canvas, avant les handlers de changement.

```java
new CanvasStateChangeEvent(CanvasChange);
CanvasChange getChange();
Player getPlayer();
```

### DialogResponseEvent

`event.DialogResponseEvent` (classe). Appelé quand un joueur clique sur un bouton de dialogue lançant des actions zMenu (`custom-click`), une fois les valeurs des champs lues et vérifiées, avant les handlers de réponse.

```java
new DialogResponseEvent(DialogResponse);
DialogResponse getResponse();
Player getPlayer();
```

### MenuCloseEvent

`event.MenuCloseEvent` (classe). Appelé une seule fois quand la vue d'un menu de type coffre se ferme, quelle qu'en soit la cause : le joueur, un autre menu, la mort ou la déconnexion.

```java
new MenuCloseEvent(MenuView, CloseReason);
MenuView getView();
CloseReason getReason();
Player getPlayer();
```

### MenuItemRemovedEvent

`event.MenuItemRemovedEvent` (classe). Appelé quand zMenu a retiré un item de menu utilisé ou déplacé par un joueur hors de son menu : une copie échappée d'un menu.

```java
new MenuItemRemovedEvent(Player, ItemStack, RemovalSource, Location, Key);
Player getPlayer();
ItemStack getItemStack();
RemovalSource getSource();
Location getLocation();
Key getMenu();
```

### MenuOpenedEvent

`event.MenuOpenedEvent` (classe). Appelé quand un menu de type coffre est affiché au joueur, après le placement de ses items, pour les ouvertures synchrones et asynchrones.

```java
new MenuOpenedEvent(MenuView);
MenuView getView();
Player getPlayer();
```

### SettingsChangeEvent

`event.SettingsChangeEvent` (classe). Appelé sur le thread de la région globale avant l'application d'une `SettingsTransaction`, une fois ses valeurs valides et son auteur autorisé.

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

## Chargement des fichiers

### ButtonDefaults

`config.load.ButtonDefaults` (record). Les valeurs d'un bouton quand sa section ne les définit pas : la taille et la matrice du menu, puis les valeurs données par un pattern ou un bouton parent.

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

`config.load.LoadContext` (interface). Tout ce qu'il faut à un loader pour lire une section : le propriétaire du fichier, l'emplacement de la section, les registres, le menu en cours de chargement, les valeurs par défaut de ses boutons, et où signaler les problèmes.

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

`config.load.LoadReporter` (interface). Rassemble les problèmes de chargement d'un fichier, avec le fichier et le chemin de la section concernée, au lieu que chaque loader écrive ou lance ses propres erreurs.

```java
void warn(String);
void error(String);
boolean hasErrors();
```

### LegacyBooleanSchema

`config.yaml.LegacyBooleanSchema` (classe). Schéma YAML 1.2 qui lit encore les booléens YAML 1.1 acceptés par Bukkit (`yes/no/on/off`, en minuscules, capitalisés ou en majuscules), pour que les anciens fichiers gardent leur sens.

```java
static LegacyBooleanSchema INSTANCE;
static Boolean parse(String);
static LoaderSettings loaderSettings();
static DumperSettings dumperSettings();
ScalarResolver getScalarResolver();
Map<Tag, ConstructNode> getSchemaTagConstructors();
```

### YamlSections

`config.yaml.YamlSections` (classe). Documents de zMenu lus avec BoostedYAML, et les quelques lectures où BoostedYAML et l'API de configuration de Bukkit ne donnent pas le même résultat.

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

`configuration.Feature` (enum). Une partie optionnelle de zMenu qu'un serveur peut désactiver dans la section `features` de `config.yml`.

Valeurs : `CUSTOM_ITEMS`.

```java
String getPath();
boolean isEnabledByDefault();
```

### ZMenuSettings

`configuration.ZMenuSettings` (classe). Les options du `config.yml` de zMenu, déclarées une seule fois.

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

`annotation.AutoCanvasPackTarget` (annotation). Enregistre automatiquement un `CanvasPackTarget` de zMenu au démarrage du gestionnaire de canvas.

### AutoCommandArgumentType

`annotation.AutoCommandArgumentType` (annotation). Marque un type d'argument des commandes YAML enregistré automatiquement au démarrage, ou par `MenuPlugin#registerAutoClasses` pour un addon.

### AutoGlyphProvider

`annotation.AutoGlyphProvider` (annotation). Enregistre automatiquement un `GlyphProvider` de zMenu au démarrage du `CanvasManager`.

### AutoHook

`annotation.AutoHook` (annotation). Marque une intégration avec un autre plugin, que zMenu trouve et lance à chaque phase de son démarrage.

### AutoSlotAnimationLoader

`annotation.AutoSlotAnimationLoader` (annotation). Marque un `SlotAnimationLoader` de zMenu enregistré au démarrage.

## Conditions

### DataPermissible

`requirement.type.DataPermissible` (classe abstraite). Vérifie une valeur écrite par l'action `data` : qu'elle existe, ou comment elle se compare à une autre valeur.

```java
new DataPermissible(List<Action>, List<Action>);
String getKey();
PlaceholderAction getAction();
String getValue();
VariableScope getScope();
boolean isNegated();
```

## Règles d'items

### MaterialTag

`rule.MaterialTag` (record). Un tag de matériaux que la règle `tag` peut vérifier, par le nom écrit dans un menu.

```java
new MaterialTag(Key, Tag<Material>);
static MaterialTag of(String, Tag<Material>);
Key key();
Tag<Material> tag();
```

## Planificateur

### MenuScheduler

`scheduler.MenuScheduler` (interface). Planifie les tâches de zMenu sur les schedulers de Paper, pour qu'elles tournent sur le bon thread avec Paper et Folia : région globale, entité, région d'une position, ou asynchrone.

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

`scheduler.MenuTask` (interface). Une tâche planifiée par le `MenuScheduler`.

```java
void cancel();
boolean isCancelled();
```

## Sons

### SoundService

`sound.SoundService` (interface). Crée les sons joués par zMenu, et les lit depuis les fichiers de configuration.

```java
SoundOption create(String, String, float, float);
SoundOption createRandomPitch(String, String, float, float, float);
SoundOption load(YamlConfiguration, String);
```

## Général

### ZMenuKeys

`ZMenuKeys` (classe). Méthodes utilitaires pour créer des clés avec `zmenu` comme namespace.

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
