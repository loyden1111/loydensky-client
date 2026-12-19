
package dev.ui.clickgui;

import dev.features.browser.BrowserPanel;
import dev.features.bots.ui.BotsPanel;
import dev.features.music.MusicPanel;
import dev.features.recorder.RecorderPanel;
import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.GuiPrefs;
import dev.ui.kit.Icons;
import dev.ui.kit.Keys;
import dev.ui.kit.Lang;
import dev.ui.kit.Particles;
import dev.ui.kit.Sakura;
import dev.ui.kit.Spring;
import dev.ui.kit.Theme;
import dev.ui.kit.Notifier;
import com.mojang.blaze3d.platform.InputConstants;
import dev.boot.Alive;
import dev.core.event.render.RenderOverlayEvent;
import dev.core.module.Category;
import dev.core.module.Module;
import dev.features.visuals.screen.ClickGui;
import dev.core.event.bus.EventHandler;
import dev.core.event.bus.EventPriority;
import dev.gfx.canvas.Icon;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;
import dev.gfx.canvas.font.IconFont;
import dev.core.config.Profile;
import net.minecraft.client.gui.GuiGraphicsExtractor;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.CharacterEvent;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.network.chat.Component;
import org.joml.Matrix3x2f;
import org.joml.Vector2f;
import org.jspecify.annotations.Nullable;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.concurrent.ThreadLocalRandom;

public final class ClickGuiScreen extends Screen implements Notifier, PopoverHost {
    private static final int PANEL_INK = Theme.WINDOW;
    private static final int ICE = 0xFF7DCBFF;
    private static final int SECONDARY = Theme.LABEL;

    private static final float SIDEBAR_COLLAPSED = 63;
    private static final float SIDEBAR_EXPANDED = 172;
    private static final float ICON_X = SIDEBAR_COLLAPSED / 2;
    private static final float LABEL_X = 54;
    private static final float MAIN_WIDTH = 665;
    private static final float WINDOW_HEIGHT = 491;
    private static final float RADIUS = 10;
    private static final float CULL_MARGIN = 30;
    private static final float CONTENT_X = 24;
    private static final float CONTENT_TOP = 74;
    private static final float COLUMN_WIDTH = 303;
    private static final float COLUMN_GAP = 12;
    private static final float CARD_GAP = 6;
    private static final float SEARCH_X = 452;
    private static final float SEARCH_Y = 25;
    private static final float SEARCH_WIDTH = 190;
    private static final float SEARCH_HEIGHT = 32;
    private static final float ICON_TOP = 143;
    private static final float ICON_STEP = 46;
    private static final float ICON_SIZE = 14;
    private static final float ICON_CENTER = ICON_TOP + 2 * ICON_STEP;
    private static final float ICON_MIN = 76;
    private static final float ICON_MAX = 388;
    private static final float AVATAR_Y = 459;
    private static final float AVATAR_RADIUS = 16;
    private static final int MAX_SEARCH_LENGTH = 24;
    private static final long NOTICE_MS = 2200;

    private enum Kind { CATEGORY, FAVORITES, RECENT, SKINS, SCRIPTS, COSMETICS, SETTINGS }

    private record Page(@Nullable Category category, String title, Kind kind) {
        boolean isSettings() {
            return kind == Kind.SETTINGS;
        }

        boolean cosmetics() {
            return kind == Kind.COSMETICS;
        }

        boolean skins() {
            return kind == Kind.SKINS;
        }

        boolean custom() {
            return kind == Kind.COSMETICS || kind == Kind.SKINS;
        }

        boolean isList() {
            return kind == Kind.FAVORITES || kind == Kind.RECENT;
        }
    }

    private final ClickGui module;
    private final Theme theme = new Theme();
    private final GuiContext context = new GuiContext();
    private final Particles particles = new Particles();
    private final List<Page> pages = new ArrayList<>();
    private final Map<Module, ModuleCard> cards = new HashMap<>();
    private final ConfigCard configCard;
    private final ThemeCard themeCard;
    private final RotationCard rotationCard = new RotationCard();
    private final CosmeticsPage cosmeticsPage = new CosmeticsPage();
    private final SkinsPage skinsPage = new SkinsPage();
    private final dev.ui.clickgui.scripts.ScriptEditorOverlay scriptEditor = new dev.ui.clickgui.scripts.ScriptEditorOverlay();
    private final Map<String, ModuleCard> scriptPlaceholders = new HashMap<>();
    private final dev.ui.clickgui.scripts.ScriptConsole scriptConsole = new dev.ui.clickgui.scripts.ScriptConsole();
    private final Animation consoleHover = new Animation(0);
    private final Animation consoleShown = new Animation(0);
    private final Animation folderHover = new Animation(0);
    private final Animation folderShown = new Animation(0);
    private List<String> scriptNames = new ArrayList<>();
    private long scriptNamesAt;
    private final Animation searchClearHover = new Animation(0);
    private final Matrix3x2f transform = new Matrix3x2f();
    private final Matrix3x2f inverse = new Matrix3x2f();
    private final Vector2f mouse = new Vector2f();

    private final Animation closeProgress = new Animation(0);
    private final Animation searchFocus = new Animation(0);
    private final Animation searchHover = new Animation(0);
    private final Animation tooltipAnimation = new Animation(0);
    private final Animation noticeAnimation = new Animation(0);
    private final Animation scroll = new Animation(0);
    private final Animation scrollbar = new Animation(0);
    private final Animation avatarHover = new Animation(0);
    private final Spring indicatorTop = new Spring(0);
    private final dev.ui.kit.SantaHat logoHat = new dev.ui.kit.SantaHat();
    private final dev.ui.kit.SantaHat avatarHat = new dev.ui.kit.SantaHat();
    private final Spring indicatorBottom = new Spring(0);
    private final Spring iconBounce = new Spring(0);
    private final Spring avatarSpin = new Spring(0);
    private final Spring searchWiggle = new Spring(0);
    private final Spring noticePop = new Spring(0);
    private final List<Animation> iconHovers = new ArrayList<>();
    private final List<Integer> sidebar = new ArrayList<>();
    private final Animation listFlip = new Animation(0);
    private final Animation avatarSelected = new Animation(0);
    private final Animation listTabsShown = new Animation(0);
    private final Animation listTabsSlide = new Animation(0);
    private final Animation listTabsHover = new Animation(0);
    private float sidebarWidth = GuiPrefs.sidebarExpanded() ? SIDEBAR_EXPANDED : SIDEBAR_COLLAPSED;
    private final Animation sidebarExpand = new Animation(GuiPrefs.sidebarExpanded() ? 1 : 0);
    private final Spring sidebarSpring = new Spring(GuiPrefs.sidebarExpanded() ? 1 : 0);
    private final Animation handleRipple = new Animation(0);
    private float languageTime = -1;
    private boolean languagePending;
    private static final float LANGUAGE_SWAP = 0.16f;
    private static final float LANGUAGE_END = 0.5f;
    private final Animation sidebarHover = new Animation(0);
    private final Animation logoHover = new Animation(0);
    private final List<Animation> rowHovers = new ArrayList<>();
    private float iconTop = ICON_TOP;
    private float iconStep = ICON_STEP;

    private static final float FILTER_GAP = 8;
    private boolean onlyEnabled;
    private final java.util.Set<ModuleCard> kept = new java.util.HashSet<>();
    private final Animation filterShown = new Animation(0);
    private final Animation filterHover = new Animation(0);
    private final Animation filterOn = new Animation(0);
    private final Spring filterPop = new Spring(0);
    private final Animation foldHover = new Animation(0);
    private final Animation foldShown = new Animation(0);
    private final Animation foldFlip = new Animation(0);
    private final Spring foldPop = new Spring(0);
    private final Animation langHover = new Animation(0);
    private final Animation langSlot = new Animation(2);
    private final Animation langRoll = new Animation(1);
    private final Spring langPop = new Spring(0);
    private String langPrevious = "";
    private float langX = foldX(-(FILTER_GAP + SEARCH_HEIGHT));
    private boolean shadowElsewhere;
    private List<Module> recentSnapshot = new ArrayList<>();
    private List<Module> favoritesSnapshot = new ArrayList<>();

    private final Sakura backgroundPetals = new Sakura();
    private final Sakura effectPetals = new Sakura();
    private boolean prewarmed;
    private float glassFade = 1;

    private final MusicPanel music = new MusicPanel((message, error) -> notify(message, error));
    private final RecorderPanel recorder = new RecorderPanel();
    private float recorderTime;
    private final Spring musicShift = new Spring(0);
    private float musicTarget;
    private float shownShift;
    private float musicTime;
    private boolean gesturing;
    private float gestureStartX;
    private float gestureBase;
    private float gestureValue;
    private final BrowserPanel browser = new BrowserPanel();
    private final BotsPanel bots = new BotsPanel();
    private final Spring verticalShift = new Spring(0);
    private float verticalTarget;
    private float browserTime;
    private float botsTime;
    private float gestureStartY;
    private float verticalBase;
    private float verticalValue;
    private int gestureAxis;
    private boolean overview;
    private final Animation overviewShown = new Animation(0);
    private final Animation[] cardHovers = { new Animation(0), new Animation(0), new Animation(0), new Animation(0), new Animation(0) };
    private final Spring[] cardPops = { new Spring(0), new Spring(0), new Spring(0), new Spring(0), new Spring(0) };
    private static final int CARD_MENU = 0, CARD_MUSIC = 1, CARD_RECORDER = 2, CARD_BOTS = 3, CARD_BROWSER = 4;
    private static final String[] CARD_NAMES = { "Modules", "Music", "Recorder", "Bots", "Browser" };
    private final float[][] cardRects = new float[5][4];

    private static final String[][] TUTORIAL = {
        { "Pages", "Categories, your favorites, the modules used last and the settings" },
        { "Search", "Ctrl F finds any module. The dot next to it shows only the enabled ones" },
        { "Module card", "Left click turns it on, right click opens its menu, the arrow shows the settings" },
        { "Binds", "Click the key and press a new one, right click for hold or toggle" },
    };
    private boolean tutorialPending;
    private int tutorialStep = -1;
    private int tutorialShownStep;
    private boolean tutorialPlaced;
    private final Animation tutorialAlpha = new Animation(0);
    private final Animation ringX = new Animation(0);
    private final Animation ringY = new Animation(0);
    private final Animation ringWidth = new Animation(0);
    private final Animation ringHeight = new Animation(0);
    private final Animation tutorialNextHover = new Animation(0);
    private final Animation tutorialSkipHover = new Animation(0);
    private final Spring tutorialPop = new Spring(0);
    private final float[] bubble = new float[4];
    private final float[] nextButton = new float[4];
    private final float[] skipButton = new float[4];
    private int gestureHintsSeen;
    private int musicHintsSeen;
    private boolean gestureHintCounted;
    private boolean musicHintCounted;
    private float gestureHintClock;
    private float musicHintClock;
    private final Animation gestureHint = new Animation(0);
    private final Animation musicHint = new Animation(0);

    private float openTime;
    private float unrollTime;
    private float pageTime = 10;
    private float time;
    private float sparkleTimer;
    private boolean closing;
    private boolean closeRequested;
    private boolean justOpened;
    private long lastFrame;

    private int page;
    private int previousPage = -1;
    private String search = "";
    private String shownTitle = "";
    private String previousTitle = "";
    private String previousSubtitle = "";
    private String subtitle = "";
    private String subtitleBefore = "";
    private final Animation subtitleSwap = new Animation(1);
    private float titleTime = 10;
    private float scrollTarget;
    private float contentHeight;
    private float windowX = Float.NaN;
    private float windowY = Float.NaN;
    private boolean dragging;
    private float dragX;
    private float dragY;
    private boolean searchFocused;

    private final List<ModuleCard> shown = new ArrayList<>();
    private final List<ModuleCard> leaving = new ArrayList<>();
    private final Map<ModuleCard, Integer> columns = new HashMap<>();
    private String layoutKey = "";

    private @Nullable Popover popover;
    private @Nullable Popover closingPopover;
    private final Animation popoverOpen = new Animation(0);
    private final Animation closingPopoverOpen = new Animation(0);

    private @Nullable String tooltipTitle;
    private @Nullable String tooltipText;
    private float tooltipTime;
    private String notice = "";
    private boolean noticeError;
    private long noticeAt;

    public ClickGuiScreen(ClickGui module) {
        super(Component.literal("ClickGUI"));
        this.module = module;

        boolean pizza = module.mode.is("CherryPizza");
        for (Category category : Category.values()) {
            boolean pizzaPage = category == Category.LEGITBOT || category == Category.RAGEBOT;
            if (pizza ? category == Category.COMBAT : pizzaPage) continue;
            if (pizza && (category == Category.MOVEMENT || category == Category.PLAYER)) continue;
            if (Icons.category(category) == null && pageModules(category, pizza).isEmpty()) continue;
            pages.add(new Page(category, category.displayName, Kind.CATEGORY));
        }
        pages.add(new Page(null, "Favorites", Kind.FAVORITES));
        pages.add(new Page(null, "Recent", Kind.RECENT));
        if (pizza) pages.add(new Page(null, "Skins", Kind.SKINS));
        pages.add(new Page(null, "Scripts", Kind.SCRIPTS));
        pages.add(new Page(null, "Cosmetics", Kind.COSMETICS));
        pages.add(new Page(null, "Settings", Kind.SETTINGS));
        for (int i = 0; i < pages.size(); i++) {
            Kind kind = pages.get(i).kind();
            if (kind != Kind.RECENT && kind != Kind.SETTINGS) sidebar.add(i);
        }
        for (int i = 0; i < sidebar.size(); i++) {
            iconHovers.add(new Animation(0));
            rowHovers.add(new Animation(0));
        }

        float span = (sidebar.size() - 1) * ICON_STEP;
        float top = ICON_CENTER - span / 2;
        if (top >= ICON_MIN && top + span <= ICON_MAX) {
            iconTop = top;
            iconStep = ICON_STEP;
        } else {
            iconTop = ICON_MIN;
            iconStep = (ICON_MAX - ICON_MIN) / Math.max(1, sidebar.size() - 1);
        }

        configCard = new ConfigCard(Alive.CONFIGS, this, this);
        themeCard = new ThemeCard(module);
        indicatorTop.set(iconY(0) - 18);
        indicatorBottom.set(iconY(0) + 18);
        shownTitle = Lang.tr(pages.get(0).title());
    }

    private ModuleCard cardFor(Module module) {
        return cards.computeIfAbsent(module, key -> {
            ModuleCard card = new ModuleCard(key);
            card.openModule = this::openModule;
            card.notifier = this;
            return card;
        });
    }

    private boolean hasCard(Module candidate) {
        if (candidate instanceof dev.scripting.ScriptModule) return true;
        Category category = candidate.category;
        return module.mode.is("CherryPizza") ? category != Category.COMBAT : category != Category.LEGITBOT && category != Category.RAGEBOT;
    }

    @Override
    public void notify(String message, boolean error) {
        notice = message;
        noticeError = error;
        noticeAt = System.currentTimeMillis();
        noticePop.kick(8);
        dev.features.visuals.world.Sounds.notification(error);
    }

    @Override
    public void added() {
        closing = false;
        closeRequested = false;
        justOpened = true;
        lastFrame = 0;
        openTime = 0;
        pageTime = 0;
        titleTime = 0;
        previousTitle = "";
        closeProgress.set(0);
        dragging = false;
        gesturing = false;
        musicTarget = 0;
        musicShift.set(0);
        shownShift = 0;
        verticalTarget = 0;
        verticalShift.set(0);
        prewarmed = false;
        effectPetals.clear();
        recentSnapshot = GuiPrefs.recent();
        favoritesSnapshot = GuiPrefs.favorites();
        tutorialPending = !GuiPrefs.tutorialDone();
        tutorialStep = -1;
        tutorialAlpha.set(0);
        gestureHintsSeen = GuiPrefs.gestureHints();
        musicHintsSeen = GuiPrefs.musicHints();
        gestureHintCounted = false;
        musicHintCounted = false;
        gestureHintClock = 0;
        musicHintClock = 0;
        gestureHint.set(0);
        musicHint.set(0);
        Alive.EVENT_BUS.subscribe(this);
        dev.features.visuals.world.Sounds.guiOpened();
        minecraft.textInputManager().startTextInput(this);
        if (openBotsNext) {
            openBotsNext = false;
            setVertical(-1);
        }
    }

    /** Set before opening the menu to land on the bots card (the .bot command). */
    public static boolean openBotsNext;

    /** Slides an open menu to the bots card. */
    public void showBots() {
        setVertical(-1);
    }

    @Override
    public void removed() {
        closing = true;
        popover = null;
        closingPopover = null;
        particles.clear();
        backgroundPetals.clear();
        effectPetals.clear();
        for (ModuleCard card : cards.values()) card.cancelInput();
        Alive.EVENT_BUS.unsubscribe(this);
        minecraft.textInputManager().stopTextInput(this);
        module.setEnabled(false);
        Alive.CONFIGS.saveIfDirty();
    }

    public void requestClose() {
        if (!closing) dev.features.visuals.world.Sounds.guiClosed();
        closing = true;
        close();
    }

    @Override
    public void onClose() {
        requestClose();
    }

    @Override
    public void tick() {
        justOpened = false;
        if (closeRequested) minecraft.gui.setScreen(null);
    }

    @Override
    public boolean isPauseScreen() {
        return false;
    }

    @Override
    public void extractBackground(GuiGraphicsExtractor graphics, int mouseX, int mouseY, float a) {
        if (minecraft.level == null) extractPanorama(graphics, a);
    }

    @Override
    public void extractRenderState(GuiGraphicsExtractor graphics, int mouseX, int mouseY, float a) {
        dev.gfx.world.PlayerPreview.extract(graphics);
        dev.gfx.world.WeaponPreview.extract(graphics);
    }

    private static List<Module> pageModules(Category category, boolean pizza) {
        return GuiPrefs.sorted(category.name(), pageModulesUnsorted(category, pizza));
    }

    private static List<Module> pageModulesUnsorted(Category category, boolean pizza) {
        if (!pizza) return Alive.MODULES.get(category);
        Module backtrack = Alive.MODULES.get(dev.features.player.Backtrack.class);
        if (category == Category.RAGEBOT) {
            List<Module> list = new ArrayList<>(Alive.MODULES.get(Category.RAGEBOT));
            list.add(backtrack);
            return list;
        }
        if (category != Category.MISC) return Alive.MODULES.get(category);
        List<Module> list = new ArrayList<>(Alive.MODULES.get(Category.MISC));
        list.addAll(Alive.MODULES.get(Category.MOVEMENT));
        list.addAll(Alive.MODULES.get(Category.PLAYER));
        list.remove(backtrack);
        list.removeIf(m -> !Alive.MODULES.available(m));
        return list;
    }

    public boolean typing() {
        if (searchFocused || configCard.isCapturingKeys()) return true;
        if (popover instanceof SettingsPopover panel && panel.isCapturingKeys()) return true;
        if (popover instanceof PresetsPopover presets && presets.isCapturingKeys()) return true;
        if (popover instanceof TextPromptPopover) return true;
        if (scriptEditor.visible()) return true;
        for (ModuleCard card : cards.values()) {
            if (card.isCapturingKeys()) return true;
        }
        return false;
    }

    public void openSettings() {
        select(pages.size() - 1);
    }

    private boolean showsRotations() {
        return !module.mode.is("CherryPizza");
    }

    private float rotationSpace() {
        return showsRotations() ? rotationCard.height() + CARD_GAP : 0;
    }

    private @org.jspecify.annotations.Nullable ModuleCard soundsCard() {
        return cardFor(Alive.MODULES.get(dev.features.visuals.world.Sounds.class));
    }

    /** Performance belongs where people look for it, not buried in Misc, so it sits on the settings page too. */
    private @org.jspecify.annotations.Nullable ModuleCard performanceCard() {
        return cardFor(Alive.MODULES.get(dev.features.misc.Optimization.class));
    }

    @Override
    public void toggle(Popover next) {
        if (popover != null && popover.owner() == next.owner()) {
            close();
            return;
        }

        close();
        popover = next;
        popoverOpen.set(0);
    }

    @Override
    public void close() {
        if (popover == null) return;
        closingPopover = popover;
        closingPopoverOpen.set(popoverOpen.get());
        popover = null;
    }

    @Override
    public @Nullable Popover current() {
        return popover;
    }

    public void showCategory(Category category) {
        for (int i = 0; i < pages.size(); i++) {
            if (pages.get(i).category() == category) select(i);
        }
    }

    public void showCosmetics() {
        for (int i = 0; i < pages.size(); i++) {
            if (pages.get(i).cosmetics()) select(i);
        }
    }

    public void focusSearch() {
        if (!searchFocused) dev.features.visuals.world.Sounds.ui(dev.game.ClientSounds.Sound.SEARCH);
        searchFocused = true;
        searchWiggle.kick(6);
    }

    public void showMusic(int page) {
        setMusic(true);
        music.selectTab(page);
    }

    public void showSettings() {
        select(pages.size() - 1);
    }

    public void showBrowser() {
        setMusic(false);
        setVertical(1);
    }

    private static final float DRAG_START = 4;
    private static final float SETTLE_SECONDS = 0.6f;
    private @Nullable ModuleCard pressCard;
    private float pressX;
    private float pressY;
    private @Nullable ModuleCard dragCard;
    private float dragOffsetX;
    private float dragOffsetY;
    private float dragDrawX;
    private float dragDrawY;
    private float dragSlotX;
    private float dragSlotY;
    private float settleTime = 10;
    private final Animation dragLift = new Animation(0);

    private boolean canDrag() {
        return currentPage().kind() == Kind.CATEGORY && search.isEmpty() && !onlyEnabled && !closing && !inMusic();
    }

    private static float[] masonry(List<ModuleCard> order) {
        float[] slots = new float[order.size() * 2];
        float left = 0;
        float right = 0;
        for (int i = 0; i < order.size(); i++) {
            float h = order.get(i).height();
            if (right < left - 0.5f) {
                slots[i * 2] = COLUMN_WIDTH + COLUMN_GAP;
                slots[i * 2 + 1] = right;
                right += h + CARD_GAP;
            } else {
                slots[i * 2] = 0;
                slots[i * 2 + 1] = left;
                left += h + CARD_GAP;
            }
        }
        return slots;
    }

    private void reorderForDrag(float wantX, float wantY) {
        List<ModuleCard> others = new ArrayList<>(shown);
        others.remove(dragCard);
        float best = Float.MAX_VALUE;
        List<ModuleCard> bestOrder = shown;
        for (int i = 0; i <= others.size(); i++) {
            List<ModuleCard> order = new ArrayList<>(others);
            order.add(i, dragCard);
            float[] slots = masonry(order);
            float dx = slots[i * 2] - wantX;
            float dy = slots[i * 2 + 1] - wantY;
            float distance = dx * dx + dy * dy;
            if (distance < best) {
                best = distance;
                bestOrder = order;
            }
        }
        if (!bestOrder.equals(shown)) {
            shown.clear();
            shown.addAll(bestOrder);
        }
    }

    private void dropCard() {
        ModuleCard card = dragCard;
        dragCard = null;
        if (card == null) return;
        card.slotX.set(dragDrawX);
        card.slotY.set(dragDrawY);
        settleTime = 0;
        columns.clear();
        Page page = currentPage();
        if (page.category() != null) {
            List<String> names = new ArrayList<>();
            for (ModuleCard shownCard : shown) names.add(shownCard.module.name);
            GuiPrefs.setOrder(page.category().name(), names);
        }
    }

    private @Nullable ModuleCard scrollTo;

    private void openModule(Module target) {
        if (!hasCard(target) || !Alive.MODULES.available(target)) return;
        ModuleCard card = cardFor(target);
        boolean pizza = module.mode.is("CherryPizza");
        for (int i = 0; i < pages.size(); i++) {
            Page p = pages.get(i);
            if (p.kind() == Kind.CATEGORY && pageModules(p.category(), pizza).contains(target)) {
                select(i);
                break;
            }
        }
        scrollTo = card;
    }

    private void select(int index) {
        if (index == page && search.isEmpty()) return;
        search = "";
        searchFocused = false;
        close();
        for (ModuleCard card : cards.values()) card.cancelInput();
        leaving.clear();
        leaving.addAll(shown);
        kept.clear();
        if (pages.get(index).kind() == Kind.RECENT) recentSnapshot = GuiPrefs.recent();
        if (pages.get(index).kind() == Kind.FAVORITES) favoritesSnapshot = GuiPrefs.favorites();
        dev.features.visuals.world.Sounds.ui(index > page ? dev.game.ClientSounds.Sound.CATEGORY : dev.game.ClientSounds.Sound.CATEGORY_BACK);
        previousPage = page;
        page = index;
        pageTime = 0;
        scrollTarget = 0;
        iconBounce.set(0);
        iconBounce.kick(10);
    }

    private Page currentPage() {
        return pages.get(page);
    }

    private float iconY(int index) {
        return iconTop + index * iconStep;
    }

    private float windowWidth() {
        return sidebarWidth + MAIN_WIDTH;
    }

    private void toggleSidebar() {
        GuiPrefs.setSidebarExpanded(!GuiPrefs.sidebarExpanded());
        iconBounce.kick(6);
    }

    private int slotOf(int pageIndex) {
        Kind kind = pages.get(pageIndex).kind();
        if (kind == Kind.SETTINGS) return -1;
        if (kind == Kind.RECENT) return slotOf(pageOf(Kind.FAVORITES));
        return sidebar.indexOf(pageIndex);
    }

    private int pageOf(Kind kind) {
        for (int i = 0; i < pages.size(); i++) {
            if (pages.get(i).kind() == kind) return i;
        }
        return 0;
    }

    private void selectSlot(int slot) {
        int index = sidebar.get(slot);
        Kind kind = pages.get(index).kind();
        if (kind == Kind.FAVORITES && currentPage().isList() && search.isEmpty()) {
            select(pageOf(currentPage().kind() == Kind.FAVORITES ? Kind.RECENT : Kind.FAVORITES));
            return;
        }
        select(index);
    }

    private float indicatorHalf() {
        return Math.min(18, iconStep / 2 - 2);
    }

    private float iconHalf() {
        return Math.min(20, iconStep / 2);
    }

    @EventHandler(priority = EventPriority.LOWEST)
    private void onRender(RenderOverlayEvent event) {
        Renderer2D r = event.renderer;
        long now = System.nanoTime();
        float delta = lastFrame == 0 ? 0 : Math.min((now - lastFrame) / 1.0e9f, 0.1f);
        lastFrame = now;
        justOpened = false;
        theme.update(module);

        float rate = theme.speed / 14;
        openTime += delta * rate;
        pageTime += delta * rate;
        titleTime += delta * rate;
        time += delta;
        String style = theme.openAnimation;
        boolean sakura = style.equals("Sakura");

        float closed = 0;
        if (closing) {
            closed = Math.min(1, closeProgress.get() + delta * rate * (sakura ? 2.2f : 4.2f));
            closeProgress.set(closed);
            if (closed >= 1 && (!sakura || effectPetals.edgeDone())) {
                closeRequested = true;
                return;
            }
        }

        float targetWidth = (GuiPrefs.sidebarExpanded() ? SIDEBAR_EXPANDED : SIDEBAR_COLLAPSED) + MAIN_WIDTH;
        float fit = Math.min((r.width() - 16) / targetWidth, (r.height() - 16) / WINDOW_HEIGHT);
        float scale = Math.min(theme.scale * 1.25f / Math.max(1, r.scale()), fit);
        float width = r.width() / scale;
        float height = r.height() / scale;
        if (Float.isNaN(windowX)) {
            windowX = (width - windowWidth()) / 2;
            windowY = (height - WINDOW_HEIGHT) / 2;
        }
        sidebarExpand.update(GuiPrefs.sidebarExpanded() ? 1 : 0, delta, theme.speed * 1.1f);
        float spring = Math.max(0, sidebarSpring.update(GuiPrefs.sidebarExpanded() ? 1 : 0, delta * theme.speed / 14, 230, 21));
        float nextWidth = SIDEBAR_COLLAPSED + (SIDEBAR_EXPANDED - SIDEBAR_COLLAPSED) * spring;
        updateLanguageSwitch(delta);
        windowX -= nextWidth - sidebarWidth;
        sidebarWidth = nextWidth;

        float closeEased = Animation.easeInOutCubic(closed);
        float shrink = 1 - 0.07f * closeEased;
        float centerX = (windowX + windowWidth() / 2) * scale;
        float centerY = (windowY + WINDOW_HEIGHT / 2) * scale;
        transform.identity().translate(centerX, centerY).scale(shrink).translate(-centerX, -centerY).scale(scale);
        transform.invert(inverse);
        inverse.transformPosition((float) event.mouseX, (float) event.mouseY, mouse);

        if (dragging) {
            float follow = 1 - (float) Math.exp(-delta * 22);
            windowX += (mouse.x - dragX - windowX) * follow;
            windowY += (mouse.y - dragY - windowY) * follow;
        }
        windowX = Math.clamp(windowX, -windowWidth() + 80, width - 80);
        windowY = Math.clamp(windowY, -20, height - 60);

        context.renderer = r;
        context.theme = theme;
        context.particles = particles;
        context.popovers = this;
        context.mouseX = mouse.x;
        context.mouseY = mouse.y;
        context.delta = delta;
        context.time = time;
        context.screenWidth = width;
        context.screenHeight = height;
        context.tooltipTitle = null;
        context.tooltipText = null;

        float shift = updateShift(width);
        float vshift = updateVerticalShift(height);
        shownShift = Math.max(Math.abs(shift), Math.abs(vshift));
        context.hoverAllowed = !closing && !dragging && !gesturing && Math.abs(shift) < 0.02f && Math.abs(vshift) < 0.02f;
        if (popover != null && popover.isOver(mouse.x, mouse.y)) context.hoverAllowed = false;
        if (scriptEditor.visible() && scriptEditor.covers(mouse.x, mouse.y)) context.hoverAllowed = false;

        float backdrop = Animation.easeOutCubic(openTime * 2.5f) * (1 - closeEased);
        renderBackdrop(r, backdrop, width, height, scale, delta);
        renderSnow(r, false, backdrop, width, height, scale, delta, (float) event.mouseX / scale, (float) event.mouseY / scale);

        float styleAlpha = 1;
        float offsetY = 0;
        float styleScale = 1;
        float wipeFrom = Float.NEGATIVE_INFINITY;
        float wipeTo = Float.POSITIVE_INFINITY;
        float sakuraShown = 1;
        switch (style) {
            case "Slide" -> {
                float in = Animation.easeOutCubic(Animation.clamp01(openTime / 0.5f));
                offsetY = (1 - in) * 26 + Animation.easeInOutCubic(closed) * 18;
                styleAlpha = Animation.easeOutCubic(Animation.clamp01(openTime / 0.3f));
            }
            case "Fade" -> {
                float in = Animation.clamp01(openTime / 0.42f);
                styleAlpha = Animation.easeInOutCubic(in);
                styleScale = 0.96f + 0.04f * Animation.easeOutCubic(in);
            }
            case "Sakura" -> {
                float open = Animation.easeInOutCubic(Animation.clamp01(openTime / 0.55f));
                float edgeX = windowX - 12 + (windowWidth() + 24) * (closing ? Animation.easeInOutCubic(closed) : open);
                boolean sweeping = closing ? closed < 1 : open < 1;
                sakuraShown = closing ? 1 - Animation.easeInOutCubic(closed) : open;
                if (sweeping) effectPetals.edge(edgeX, windowY + 4, WINDOW_HEIGHT - 8, delta * 150);
                if (closing) wipeFrom = edgeX;
                else if (sweeping) wipeTo = edgeX;
            }
            default -> {
            }
        }
        unrollTime = style.equals("Unroll") ? openTime : openTime + 1;
        glassFade = styleAlpha * (1 - closeEased);

        r.push();
        r.translate(centerX, centerY);
        r.scale(shrink, shrink);
        r.translate(-centerX, -centerY);
        r.scale(scale, scale);
        boolean wiping = wipeFrom != Float.NEGATIVE_INFINITY || wipeTo != Float.POSITIVE_INFINITY;
        r.pushAlpha(wiping ? 1 : 1 - closeEased);
        shadowElsewhere = wiping;
        if (wiping) {
            r.outerShadow(windowX, windowY + offsetY, windowWidth(), WINDOW_HEIGHT, RADIUS, Theme.GLASS_SHADOW_SIZE, Color.multiplyAlpha(Theme.GLASS_SHADOW, sakuraShown));
            float clipFrom = Math.max(wipeFrom, -10000);
            float clipTo = Math.min(wipeTo, 10000);
            r.pushClip(clipFrom, -10000, Math.max(0, clipTo - clipFrom), 20000);
        }

        float overviewIn = Animation.easeInOutCubic(context.animate(overviewShown, overview ? 1 : 0, 1.1f));
        boolean cards = overviewIn > 0.001f;
        if (cards) renderOverview(r, width, height, overviewIn, closeEased, styleAlpha, delta);

        if (!cards && Math.abs(shift) < 0.999f && Math.abs(vshift) < 0.999f) {
            r.push();
            float leaveY = vshift > 0 ? -vshift * (windowY + WINDOW_HEIGHT + 40) : -vshift * (height - windowY + 40);
            float leaveX = shift > 0 ? shift * (width - windowX + 40) : shift * (windowX + windowWidth() + 40);
            r.translate(leaveX, offsetY + leaveY);
            if (styleScale != 1) {
                float pivotX = windowX + windowWidth() / 2;
                float pivotY = windowY + WINDOW_HEIGHT / 2;
                r.translate(pivotX, pivotY);
                r.scale(styleScale, styleScale);
                r.translate(-pivotX, -pivotY);
            }
            r.pushAlpha(styleAlpha);
            renderWindow(r, wiping ? 0 : closeEased);
            renderSnowCap(r, leaveX, offsetY + leaveY, styleAlpha * (1 - closeEased));
            r.popAlpha();
            r.pop();
        }

        if (!cards && shift > 0.001f) {
            musicTime += delta * rate;
            float musicX = windowX - (1 - shift) * (windowX + MusicPanel.WIDTH + 40);
            boolean allowed = context.hoverAllowed;
            context.hoverAllowed = !closing && !gesturing && !dragging && shift > 0.98f;
            r.push();
            r.translate(0, offsetY);
            if (styleScale != 1) {
                float pivotX = windowX + windowWidth() / 2;
                float pivotY = windowY + WINDOW_HEIGHT / 2;
                r.translate(pivotX, pivotY);
                r.scale(styleScale, styleScale);
                r.translate(-pivotX, -pivotY);
            }
            r.pushAlpha(styleAlpha);
            music.render(context, musicX, windowY, Animation.clamp01(musicTime * 1.4f), glassFade * Animation.clamp01(shift * 3));
            r.popAlpha();
            r.pop();
            context.hoverAllowed = allowed;
        } else {
            musicTime = 0;
        }

        if (!cards && shift < -0.001f) {
            recorderTime += delta * rate;
            float recorderX = windowX + (1 + shift) * (width - windowX + 40);
            boolean allowed = context.hoverAllowed;
            context.hoverAllowed = !closing && !gesturing && !dragging && shift < -0.98f;
            r.push();
            r.translate(0, offsetY);
            if (styleScale != 1) {
                float pivotX = windowX + windowWidth() / 2;
                float pivotY = windowY + WINDOW_HEIGHT / 2;
                r.translate(pivotX, pivotY);
                r.scale(styleScale, styleScale);
                r.translate(-pivotX, -pivotY);
            }
            r.pushAlpha(styleAlpha);
            recorder.render(context, recorderX, windowY, Animation.clamp01(recorderTime * 1.4f), glassFade * Animation.clamp01(-shift * 3));
            r.popAlpha();
            r.pop();
            context.hoverAllowed = allowed;
        } else {
            recorderTime = 0;
        }

        if (!cards && vshift > 0.001f) {
            browserTime += delta * rate;
            float browserY = windowY + (1 - vshift) * (height - windowY + 40);
            boolean allowed = context.hoverAllowed;
            context.hoverAllowed = !closing && !gesturing && !dragging && vshift > 0.98f;
            r.push();
            r.translate(0, offsetY);
            r.pushAlpha(styleAlpha);
            browser.render(context, windowX, browserY, Animation.clamp01(browserTime * 1.4f), glassFade * Animation.clamp01(vshift * 3));
            r.popAlpha();
            r.pop();
            context.hoverAllowed = allowed;
        } else {
            browserTime = 0;
        }
        if (!cards && vshift < -0.001f) {
            botsTime += delta * rate;
            float botsY = windowY - (1 + vshift) * (windowY + WINDOW_HEIGHT + 40);
            boolean allowed = context.hoverAllowed;
            context.hoverAllowed = !closing && !gesturing && !dragging && vshift < -0.98f;
            r.push();
            r.translate(0, offsetY);
            r.pushAlpha(styleAlpha);
            bots.render(context, windowX, botsY, Animation.clamp01(botsTime * 1.4f), glassFade * Animation.clamp01(-vshift * 3));
            r.popAlpha();
            r.pop();
            context.hoverAllowed = allowed;
        } else {
            botsTime = 0;
        }
        if (wiping) r.popClip();

        renderTutorial(r, width, height, styleAlpha * (1 - Animation.clamp01(Math.max(Math.abs(shift), Math.abs(vshift)))));
        renderGestureHints(r, width, height, shift, styleAlpha);

        context.hoverAllowed = !closing && popover == null;
        scriptEditor.notifier(this);
        if (scriptEditor.visible()) {
            context.tooltipTitle = null;
            context.tooltipText = null;
        }
        context.hoverAllowed = !closing;
        renderPopovers(r, delta);
        renderTooltip(r, width, height, delta);
        if (theme.particles) particles.render(r, delta);
        else particles.clear();

        r.popAlpha();
        r.pop();

        renderSnow(r, true, backdrop, width, height, scale, delta, 0, 0);

        if (!effectPetals.isEmpty()) {
            r.push();
            r.scale(scale, scale);
            effectPetals.render(r, delta, theme.accent, 1);
            r.pop();
        }
    }

    private void renderSnow(Renderer2D r, boolean front, float backdrop, float width, float height, float scale, float delta, float mouseX, float mouseY) {
        dev.features.visuals.newyear.NewYear newYear = dev.features.visuals.newyear.NewYear.get();
        dev.ui.kit.Snow snow = dev.features.visuals.newyear.NewYear.MENU;
        if (newYear == null || !newYear.menuSnow.isEnabled()) {
            if (!front) snow.clear();
            return;
        }
        if (!front) {
            newYear.configure(snow);
            snow.frame(width, height, delta, mouseX, mouseY, !closing, newYear.density.getFloat(), newYear.wind.getFloat(), !closing);
        }
        r.push();
        r.scale(scale, scale);
        if (front) snow.renderFront(r, backdrop);
        else snow.renderBack(r, backdrop);
        r.pop();
    }

    private void renderSnowCap(Renderer2D r, float offsetX, float offsetY, float alpha) {
        dev.features.visuals.newyear.NewYear newYear = dev.features.visuals.newyear.NewYear.get();
        if (newYear == null || !newYear.menuSnow.isEnabled() || !newYear.piles.isEnabled()) return;
        float reveal = Animation.easeOutCubic(Animation.stagger(unrollTime, 0.12f, 0.55f));
        float shown = alpha * reveal * reveal;
        dev.ui.kit.Snow.Cap cap = dev.features.visuals.newyear.NewYear.MENU.cap("window");
        cap.place(windowX, windowY, windowWidth(), RADIUS, offsetX, offsetY, 6.5f, shown);
        cap.render(r, time);
    }

    private void renderBackdrop(Renderer2D r, float backdrop, float width, float height, float scale, float delta) {
        switch (theme.background) {
            case "Blur" -> {
                float blur = theme.blurStrength * backdrop;
                if (blur > 0.05f) r.blur(0, 0, r.width(), r.height(), 0, blur);
                r.verticalGradient(0, 0, r.width(), r.height(), 0, Color.withAlpha(Color.BLACK, 0.25f * backdrop), Color.withAlpha(Color.BLACK, 0.6f * backdrop));
            }
            case "Dim" -> r.verticalGradient(0, 0, r.width(), r.height(), 0, Color.withAlpha(Color.BLACK, 0.42f * backdrop), Color.withAlpha(Color.BLACK, 0.72f * backdrop));
            case "Sakura" -> r.verticalGradient(0, 0, r.width(), r.height(), 0, Color.withAlpha(Color.BLACK, 0.3f * backdrop), Color.withAlpha(Color.BLACK, 0.62f * backdrop));
            default -> {
            }
        }

        if (!theme.background.equals("Sakura")) {
            backgroundPetals.clear();
            prewarmed = false;
            return;
        }
        if (!prewarmed) {
            prewarmed = true;
            backgroundPetals.prewarm(width, height, 26);
        }
        if (!closing) backgroundPetals.fall(width, height, delta, 7);
        r.push();
        r.scale(scale, scale);
        backgroundPetals.render(r, delta, theme.accent, backdrop);
        r.pop();
    }

    private float updateShift(float width) {
        if (gesturing) {
            decideAxis();
            if (gestureAxis != 1) return context.spring(musicShift, musicTarget, 170, 24);
            float dx = mouse.x - gestureStartX;
            float travel = Math.min(260, width * 0.35f);
            float low = gestureBase > 0.5f ? 0 : -1;
            float high = gestureBase < -0.5f ? 0 : 1;
            gestureValue = Math.clamp(gestureBase - dx / travel, low, high);
            musicShift.set(gestureValue);
            return gestureValue;
        }
        return context.spring(musicShift, musicTarget, 170, 24);
    }

    private float updateVerticalShift(float height) {
        if (gesturing && gestureAxis == 2) {
            float dy = mouse.y - gestureStartY;
            float travel = Math.min(220, height * 0.35f);
            float low = verticalBase > 0.5f ? 0 : -1;
            float high = verticalBase < -0.5f ? 0 : 1;
            verticalValue = Math.clamp(verticalBase - dy / travel, low, high);
            verticalShift.set(verticalValue);
            return verticalValue;
        }
        return context.spring(verticalShift, verticalTarget, 170, 24);
    }

    private void decideAxis() {
        if (gestureAxis != 0) return;
        float dx = mouse.x - gestureStartX;
        float dy = mouse.y - gestureStartY;
        if (Math.max(Math.abs(dx), Math.abs(dy)) < 8) return;
        if (musicTarget != 0) gestureAxis = 1;
        else if (verticalTarget != 0) gestureAxis = 2;
        else gestureAxis = Math.abs(dx) >= Math.abs(dy) ? 1 : 2;
    }

    private boolean inBrowser() {
        return verticalTarget > 0.5f;
    }

    private boolean inBots() {
        return verticalTarget < -0.5f;
    }

    private void setVertical(int target) {
        if (target == Math.round(verticalTarget)) return;
        dev.lib.Trace.log("gui", "page " + (target == 1 ? "browser" : target == -1 ? "bots" : "menu"));
        if (inBrowser()) browser.cancelInput();
        if (inBots()) bots.cancelInput();
        verticalTarget = target;
        if (target == 1) browser.popIcon();
        if (target == -1) bots.popIcon();
        if (target != 0) {
            close();
            searchFocused = false;
            dragging = false;
            for (ModuleCard card : cards.values()) card.cancelInput();
        }
    }

    private boolean inMusic() {
        return musicTarget > 0.5f;
    }

    private boolean inRecorder() {
        return musicTarget < -0.5f;
    }

    private void startGesture(float mx) {
        gesturing = true;
        gestureStartX = mx;
        gestureStartY = mouse.y;
        gestureAxis = 0;
        gestureBase = musicTarget;
        gestureValue = musicTarget;
        verticalBase = verticalTarget;
        verticalValue = verticalTarget;
        searchFocused = false;
    }

    private void endGesture() {
        gesturing = false;
        if (gestureAxis == 2) {
            int target;
            if (verticalBase > 0.5f) target = verticalValue > 0.78f ? 1 : 0;
            else if (verticalBase < -0.5f) target = verticalValue < -0.78f ? -1 : 0;
            else target = verticalValue > 0.22f ? 1 : verticalValue < -0.22f ? -1 : 0;
            setVertical(target);
            return;
        }
        if (gestureAxis == 0) return;
        int target;
        if (gestureBase > 0.5f) target = gestureValue > 0.78f ? 1 : 0;
        else if (gestureBase < -0.5f) target = gestureValue < -0.78f ? -1 : 0;
        else target = gestureValue > 0.22f ? 1 : gestureValue < -0.22f ? -1 : 0;
        setSide(target);
    }

    private void setMusic(boolean shown) {
        setSide(shown ? 1 : 0);
    }

    private void setSide(int target) {
        if (target == Math.round(musicTarget)) return;
        dev.lib.Trace.log("gui", "page " + (target == 1 ? "music" : target == -1 ? "recorder" : "menu"));
        if (inRecorder()) recorder.cancelInput();
        musicTarget = target;
        if (target == 1) music.popIcon();
        if (target == -1) recorder.popIcon();
        if (target != 0) {
            close();
            searchFocused = false;
            dragging = false;
            for (ModuleCard card : cards.values()) card.cancelInput();
        }
    }

    private int currentCard() {
        if (inMusic()) return CARD_MUSIC;
        if (inRecorder()) return CARD_RECORDER;
        if (inBrowser()) return CARD_BROWSER;
        if (inBots()) return CARD_BOTS;
        return CARD_MENU;
    }

    private void toggleOverview() {
        overview = !overview;
        gesturing = false;
        dragging = false;
        close();
        searchFocused = false;
        for (ModuleCard card : cards.values()) card.cancelInput();
        recorder.cancelInput();
        browser.cancelInput();
        bots.cancelInput();
    }

    private void moveWindow(int key) {
        int side = Math.round(musicTarget);
        int vertical = Math.round(verticalTarget);
        int x = -side, y = vertical;
        int dx = key == InputConstants.KEY_LEFT ? -1 : key == InputConstants.KEY_RIGHT ? 1 : 0;
        int dy = key == InputConstants.KEY_UP ? -1 : key == InputConstants.KEY_DOWN ? 1 : 0;
        int nx = x + dx, ny = y + dy;
        if (nx != 0 && ny != 0) {
            nx = dx;
            ny = dy;
        }
        if (Math.abs(nx) > 1 || Math.abs(ny) > 1) return;
        if (ny != vertical) setVertical(0);
        if (-nx != side) setSide(0);
        if (nx != 0) setSide(-nx);
        if (ny != 0) setVertical(ny);
    }

    private void openCard(int card) {
        int horizontal = card == CARD_MUSIC ? 1 : card == CARD_RECORDER ? -1 : 0;
        int vertical = card == CARD_BROWSER ? 1 : card == CARD_BOTS ? -1 : 0;
        musicTarget = horizontal;
        musicShift.set(horizontal);
        verticalTarget = vertical;
        verticalShift.set(vertical);
        if (card == CARD_MUSIC) music.popIcon();
        if (card == CARD_RECORDER) recorder.popIcon();
        if (card == CARD_BROWSER) browser.popIcon();
        if (card == CARD_BOTS) bots.popIcon();
        cardPops[card].kick(8);
        overview = false;
    }

    private void renderOverview(Renderer2D r, float width, float height, float in, float closeEased, float styleAlpha, float delta) {
        float menuWidth = windowWidth();
        float sideWidth = MusicPanel.WIDTH;
        float scale = Math.min(height * 0.27f / WINDOW_HEIGHT, width * 0.26f / Math.max(menuWidth, sideWidth));
        float centerX = width / 2;
        float centerY = height / 2;
        float stepX = Math.max(menuWidth, sideWidth) * scale + 26;
        float stepY = WINDOW_HEIGHT * scale + 34;
        float[][] grid = {
            { centerX, centerY }, { centerX - stepX, centerY }, { centerX + stepX, centerY },
            { centerX, centerY - stepY }, { centerX, centerY + stepY },
        };
        float homeX = windowX + menuWidth / 2;
        float homeY = windowY + WINDOW_HEIGHT / 2;
        int current = currentCard();
        float[][] away = {
            { 0, 0 }, { -(width + 200), 0 }, { width + 200, 0 }, { 0, -(height + 200) }, { 0, height + 200 },
        };

        r.rect(0, 0, width, height, 0, Color.withAlpha(Color.BLACK, 0.35f * in));
        boolean allowed = context.hoverAllowed;
        int hovered = -1;
        for (int card = 0; card < 5; card++) {
            float fromX = homeX + (card == current ? 0 : away[card][0] - away[current][0]);
            float fromY = homeY + (card == current ? 0 : away[card][1] - away[current][1]);
            float cx = fromX + (grid[card][0] - fromX) * in;
            float cy = fromY + (grid[card][1] - fromY) * in;
            float cardScale = 1 + (scale - 1) * in;
            float halfWidth = (card == CARD_MENU ? menuWidth : sideWidth) * cardScale / 2;
            float halfHeight = WINDOW_HEIGHT * cardScale / 2;
            cardRects[card] = new float[] { cx, cy, halfWidth, halfHeight };
            boolean over = overview && in > 0.95f && Math.abs(mouse.x - cx) < halfWidth && Math.abs(mouse.y - cy) < halfHeight;
            if (over) hovered = card;
            float hover = context.animate(cardHovers[card], over ? 1 : 0, 1.4f);
            float pop = context.spring(cardPops[card], 0, 420, 13);
            float lift = 1 + 0.05f * hover * in + pop * 0.02f;
            float alpha = card == current ? 1 : Animation.clamp01(in * 1.3f);
            if (alpha <= 0.01f) continue;

            if (hover > 0.01f) r.shadow(cx - halfWidth * lift, cy - halfHeight * lift, halfWidth * 2 * lift, halfHeight * 2 * lift, 15 * cardScale * lift, 22, Color.multiplyAlpha(theme.accent, 0.35f * hover));
            r.push();
            r.translate(cx, cy);
            r.scale(cardScale * lift, cardScale * lift);
            context.hoverAllowed = false;
            r.pushAlpha(alpha * styleAlpha);
            switch (card) {
                case CARD_MENU -> {
                    r.translate(-homeX, -homeY);
                    renderWindow(r, closeEased);
                }
                case CARD_MUSIC -> {
                    r.translate(-(windowX + sideWidth / 2), -homeY);
                    music.render(context, windowX, windowY, 1, 0);
                }
                case CARD_RECORDER -> {
                    r.translate(-(windowX + sideWidth / 2), -homeY);
                    recorder.render(context, windowX, windowY, 1, 0);
                }
                case CARD_BOTS -> {
                    r.translate(-(windowX + sideWidth / 2), -homeY);
                    bots.render(context, windowX, windowY, 1, 0);
                }
                default -> {
                    r.translate(-(windowX + sideWidth / 2), -homeY);
                    browser.renderPreview(context, windowX, windowY);
                }
            }
            r.popAlpha();
            r.pop();

            float labelIn = Animation.clamp01(in * 1.5f - 0.5f);
            if (labelIn > 0.01f) {
                String name = Lang.tr(CARD_NAMES[card]);
                float size = 10;
                r.pushAlpha(labelIn * styleAlpha);
                r.text(Theme.MEDIUM, name, cx - Theme.MEDIUM.width(name, size) / 2, Theme.textY(Theme.MEDIUM, size, cy + halfHeight * lift + 11), size,
                    Color.lerp(Theme.MUTED, Theme.TEXT, Math.max(hover, card == current ? 0.6f : 0)));
                r.popAlpha();
            }
        }
        context.hoverAllowed = allowed;
        if (hovered >= 0) context.tooltip(Lang.tr(CARD_NAMES[hovered]), Lang.tr("Click to open, Ctrl Alt or Esc to go back"));
    }

    private float[] tutorialTarget(int step) {
        float mainX = windowX + sidebarWidth;
        ModuleCard card = null;
        for (ModuleCard candidate : shown) {
            if (candidate.y() >= windowY + CONTENT_TOP - 2 && candidate.y() + ModuleCard.HEADER_HEIGHT < windowY + WINDOW_HEIGHT) {
                card = candidate;
                break;
            }
        }
        float[] content = { mainX + CONTENT_X, windowY + CONTENT_TOP, MAIN_WIDTH - CONTENT_X * 2, 60 };
        return switch (step) {
            case 0 -> new float[] { windowX + 8, windowY + iconY(0) - iconHalf() - 4, sidebarWidth - 16, iconY(sidebar.size() - 1) - iconY(0) + iconHalf() * 2 + 8 };
            case 1 -> new float[] { mainX + SEARCH_X - FILTER_GAP - SEARCH_HEIGHT, windowY + SEARCH_Y, SEARCH_WIDTH + FILTER_GAP + SEARCH_HEIGHT, SEARCH_HEIGHT };
            case 2 -> card != null ? new float[] { card.x(), card.y(), card.width(), ModuleCard.HEADER_HEIGHT } : content;
            default -> card != null ? card.chipBounds() : content;
        };
    }

    private void finishTutorial() {
        tutorialStep = -1;
        tutorialPending = false;
        GuiPrefs.finishTutorial();
    }

    private void nextTutorialStep() {
        tutorialStep++;
        if (tutorialStep >= TUTORIAL.length) {
            finishTutorial();
            return;
        }
        tutorialShownStep = tutorialStep;
        tutorialPop.kick(6);
    }

    private static List<String> wrap(String text, float width) {
        List<String> lines = new ArrayList<>();
        StringBuilder line = new StringBuilder();
        for (String word : text.split(" ")) {
            String tried = line.isEmpty() ? word : line + " " + word;
            if (!line.isEmpty() && Theme.REGULAR.width(tried, Theme.DESCRIPTION_SIZE) > width) {
                lines.add(line.toString());
                line = new StringBuilder(word);
            } else {
                line = new StringBuilder(tried);
            }
        }
        if (!line.isEmpty()) lines.add(line.toString());
        return lines;
    }

    private static boolean inside(float[] box, float x, float y) {
        return x >= box[0] && x < box[0] + box[2] && y >= box[1] && y < box[1] + box[3];
    }

    private void renderTutorial(Renderer2D r, float width, float height, float alpha) {
        if (tutorialPending && tutorialStep < 0 && openTime > 1.05f && !closing && popover == null && !inMusic() && !gesturing) {
            tutorialStep = 0;
            tutorialShownStep = 0;
            tutorialPlaced = false;
        }
        float shown = context.animate(tutorialAlpha, tutorialStep >= 0 ? 1 : 0, 0.8f) * alpha;
        if (shown <= 0.01f) return;

        float[] target = tutorialTarget(tutorialShownStep);
        if (!tutorialPlaced) {
            tutorialPlaced = true;
            ringX.set(target[0]);
            ringY.set(target[1]);
            ringWidth.set(target[2]);
            ringHeight.set(target[3]);
        }
        float tx = context.animate(ringX, target[0], 0.7f);
        float ty = context.animate(ringY, target[1], 0.7f);
        float tw = context.animate(ringWidth, target[2], 0.7f);
        float th = context.animate(ringHeight, target[3], 0.7f);
        Theme theme = context.theme;

        r.pushAlpha(shown);
        float pulse = 0.5f + 0.5f * (float) Math.sin(time * 3.2f);
        float pad = 4 + pulse * 1.5f;
        float ringRadius = Math.min(th / 2 + pad, 14);
        r.outline(tx - pad, ty - pad, tw + pad * 2, th + pad * 2, ringRadius, 1.2f, Color.multiplyAlpha(theme.accent, 0.45f + 0.3f * pulse));

        String[] step = TUTORIAL[tutorialShownStep];
        float boxWidth = 214;
        List<String> lines = wrap(Lang.tr(step[1]), boxWidth - 24);
        float boxHeight = 36 + lines.size() * 13 + 34;
        float boxX;
        float boxY;
        if (tutorialShownStep == 0) {
            boxX = tx + tw + 16;
            boxY = ty + 6;
        } else {
            boxX = tx + tw / 2 - boxWidth / 2;
            boxY = ty + th + 14;
            if (boxY + boxHeight > height - 8) boxY = ty - boxHeight - 14;
        }
        boxX = Math.clamp(boxX, 8, Math.max(8, width - boxWidth - 8));
        boxY = Math.clamp(boxY, 8, Math.max(8, height - boxHeight - 8));
        bubble[0] = boxX;
        bubble[1] = boxY;
        bubble[2] = boxWidth;
        bubble[3] = boxHeight;

        float pop = context.spring(tutorialPop, 0, 400, 14);
        r.push();
        float popScale = 1 + pop * 0.02f;
        r.translate(boxX + boxWidth / 2, boxY + boxHeight / 2);
        r.scale(popScale, popScale);
        r.translate(-(boxX + boxWidth / 2), -(boxY + boxHeight / 2));
        r.shadow(boxX, boxY + 3, boxWidth, boxHeight, 10, 14, 0x99000000);
        r.rect(boxX, boxY, boxWidth, boxHeight, 10, Theme.POPOVER);
        r.outline(boxX, boxY, boxWidth, boxHeight, 10, 1, Theme.FIELD_BORDER);

        r.text(Theme.MEDIUM, Lang.tr(step[0]), boxX + 12, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, boxY + 18), Theme.LABEL_SIZE, Theme.TEXT);
        for (int i = 0; i < lines.size(); i++) {
            r.text(Theme.REGULAR, lines.get(i), boxX + 12, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, boxY + 34 + i * 13), Theme.DESCRIPTION_SIZE, Theme.MUTED);
        }

        float footerY = boxY + boxHeight - 18;
        String counter = (tutorialShownStep + 1) + " / " + TUTORIAL.length;
        r.text(Theme.MEDIUM, counter, boxX + 12, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, footerY), Theme.HINT_SIZE, Theme.MUTED);

        String next = Lang.tr(tutorialShownStep == TUTORIAL.length - 1 ? "Done" : "Next");
        float nextWidth = Theme.MEDIUM.width(next, Theme.HINT_SIZE) + 20;
        float nextX = boxX + boxWidth - 12 - nextWidth;
        nextButton[0] = nextX;
        nextButton[1] = footerY - 10;
        nextButton[2] = nextWidth;
        nextButton[3] = 20;
        float nextHover = context.animate(tutorialNextHover, inside(nextButton, mouse.x, mouse.y) ? 1 : 0, 1.4f);
        r.rect(nextX, footerY - 10, nextWidth, 20, 10, Color.multiplyAlpha(theme.accent, 0.85f + 0.15f * nextHover));
        r.text(Theme.MEDIUM, next, nextX + 10, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, footerY), Theme.HINT_SIZE, theme.onAccent());

        if (tutorialShownStep < TUTORIAL.length - 1) {
            String skip = Lang.tr("Skip");
            float skipWidth = Theme.MEDIUM.width(skip, Theme.HINT_SIZE) + 12;
            float skipX = nextX - 6 - skipWidth;
            skipButton[0] = skipX;
            skipButton[1] = footerY - 10;
            skipButton[2] = skipWidth;
            skipButton[3] = 20;
            float skipHover = context.animate(tutorialSkipHover, inside(skipButton, mouse.x, mouse.y) ? 1 : 0, 1.4f);
            r.text(Theme.MEDIUM, skip, skipX + 6, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, footerY), Theme.HINT_SIZE, Color.lerp(Theme.MUTED, Theme.TEXT, skipHover));
        } else {
            skipButton[2] = 0;
        }
        r.pop();
        r.popAlpha();
    }

    private boolean tutorialClicked(float mx, float my) {
        if (tutorialStep < 0) return false;
        if (inside(nextButton, mx, my)) {
            nextTutorialStep();
            return true;
        }
        if (skipButton[2] > 0 && inside(skipButton, mx, my)) {
            finishTutorial();
            return true;
        }
        return inside(bubble, mx, my);
    }

    private void renderGestureHints(Renderer2D r, float width, float height, float shift, float alpha) {
        boolean calm = !closing && !gesturing && popover == null && tutorialStep < 0 && !tutorialPending;
        if (gestureHintsSeen < 2 && calm && Math.abs(shift) < 0.02f && Math.abs(verticalShift.get()) < 0.02f && !inMusic() && !inRecorder() && !inBrowser() && !inBots() && openTime > 1.1f) gestureHintClock += context.delta;
        boolean showGesture = gestureHintsSeen < 2 && gestureHintClock > 0.3f && gestureHintClock < 6.5f && calm && shift < 0.02f;
        if (showGesture && !gestureHintCounted) {
            gestureHintCounted = true;
            GuiPrefs.gestureHintShown();
        }
        float gesture = context.animate(gestureHint, showGesture ? 1 : 0, 0.7f);
        if (gesture > 0.01f) {
            float y = Math.min(windowY + WINDOW_HEIGHT + 12, height - 34);
            drawHint(r, Lang.tr("Hold the left button outside the menu: left music, right recorder, up browser, down bots"), windowX + windowWidth() / 2, y, gesture * alpha, true);
        }

        if (musicHintsSeen < 2 && !closing && !gesturing && shift > 0.98f) musicHintClock += context.delta;
        boolean showMusic = musicHintsSeen < 2 && musicHintClock > 0.5f && musicHintClock < 5.5f && !gesturing && shift > 0.98f && !closing;
        if (showMusic && !musicHintCounted) {
            musicHintCounted = true;
            GuiPrefs.musicHintShown();
        }
        float back = context.animate(musicHint, showMusic ? 1 : 0, 0.7f);
        if (back > 0.01f) {
            float y = Math.min(music.y() + MusicPanel.HEIGHT + 12, height - 34);
            drawHint(r, Lang.tr("Swipe right outside the window to get back to the modules"), music.x() + MusicPanel.WIDTH / 2, y, back * alpha, false);
        }
    }

    private void drawHint(Renderer2D r, String text, float centerX, float y, float alpha, boolean left) {
        float textWidth = Theme.REGULAR.width(text, Theme.DESCRIPTION_SIZE);
        float boxWidth = textWidth + 44;
        float boxHeight = 26;
        float boxX = centerX - boxWidth / 2;
        float boxY = y + (1 - Animation.easeOutBack(alpha)) * 8;
        r.pushAlpha(alpha);
        r.shadow(boxX, boxY + 3, boxWidth, boxHeight, boxHeight / 2, 12, 0x88000000);
        r.rect(boxX, boxY, boxWidth, boxHeight, boxHeight / 2, Theme.POPOVER);
        r.outline(boxX, boxY, boxWidth, boxHeight, boxHeight / 2, 1, Theme.FIELD_BORDER);
        float direction = left ? -1 : 1;
        float nudge = (float) Math.max(0, Math.sin(time * 4)) * 2.5f * direction;
        float arrowX = boxX + 18 + nudge;
        float arrowY = boxY + boxHeight / 2;
        int color = Color.multiplyAlpha(context.theme.accent, 0.9f);
        Icons.arrow(r, arrowX, arrowY, 9, left, color);
        r.text(Theme.REGULAR, text, boxX + 32, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, arrowY), Theme.DESCRIPTION_SIZE, Theme.LABEL);
        r.popAlpha();
    }

    private void renderWindow(Renderer2D r, float closeEased) {
        float x = windowX;
        float y = windowY;

        float sidebarIn = Animation.easeOutBack(Animation.stagger(unrollTime, 0, 0.45f));
        float reveal = Animation.easeOutCubic(Animation.stagger(unrollTime, 0.12f, 0.55f)) * (1 - closeEased * 0.92f);
        float mainWidth = MAIN_WIDTH * reveal;

        float shadowAlpha = Animation.clamp01(unrollTime * 2.5f) * (1 - closeEased);
        if (!shadowElsewhere) r.outerShadow(x, y, sidebarWidth + mainWidth, WINDOW_HEIGHT, RADIUS, Theme.GLASS_SHADOW_SIZE, Color.multiplyAlpha(Theme.GLASS_SHADOW, shadowAlpha));

        float sidebarSlide = (1 - sidebarIn) * -24;
        if (theme.glass) {
            r.push();
            r.translate(sidebarSlide, 0);
            float glass = Theme.GLASS_BLUR * glassFade * Animation.clamp01(unrollTime * 3.5f);
            if (glass > 0.05f) r.blur(x, y, sidebarWidth + Math.min(RADIUS, mainWidth), WINDOW_HEIGHT, RADIUS, glass);
            r.pop();
        }

        if (mainWidth > 1) {
            float mainX = x + sidebarWidth;
            float vertical = 0.96f + 0.04f * reveal;
            float mainHeight = WINDOW_HEIGHT * vertical;
            float mainY = y + (WINDOW_HEIGHT - mainHeight) / 2;
            r.rect(mainX - 1, mainY, mainWidth + 1, mainHeight, 0, RADIUS, RADIUS, 0, PANEL_INK);
            if (!dev.ui.hud.HudStyle.classic()) pageTint(r, mainX - 1, mainY, mainWidth + 1, mainHeight);

            r.pushClip(mainX, y, mainWidth, WINDOW_HEIGHT, 0, RADIUS, RADIUS, 0);
            renderAmbient(r, mainX, y);
            float dip = languageDip();
            r.push();
            r.translate(0, dip * 5);
            r.pushAlpha(languageAlpha());
            renderPage(r, mainX, y);
            r.popAlpha();
            r.pop();
            boolean pageHover = context.hoverAllowed;
            context.hoverAllowed = !closing && popover == null;
            scriptEditor.notifier(this);
            scriptEditor.consoleToggle(scriptConsole::toggle);
            scriptEditor.render(context, mainX, y, MAIN_WIDTH, WINDOW_HEIGHT);
            if (scriptEditor.visible()) renderNotice(r, mainX, y);
            r.popClip();
            scriptConsole.notifier(this);
            scriptConsole.selectedScript(scriptEditor::script);
            scriptConsole.render(context, mainX + MAIN_WIDTH, y, WINDOW_HEIGHT);
            context.hoverAllowed = pageHover;
        }

        r.push();
        r.translate(sidebarSlide, 0);
        r.pushAlpha(Animation.clamp01(unrollTime * 3.5f));
        int sidebar = theme.glass ? 0xE00D1016 : Theme.SIDEBAR;
        r.rect(x, y, sidebarWidth, WINDOW_HEIGHT, RADIUS, 0, 0, RADIUS, sidebar);
        if (mainWidth <= 1) r.rect(x + sidebarWidth - RADIUS, y, RADIUS, WINDOW_HEIGHT, 0, RADIUS, RADIUS, 0, sidebar);
        renderSidebar(r, x, y);
        renderSidebarHandle(r, x, y);
        r.popAlpha();
        r.pop();
        renderLanguageSweep(r, x, y);
        float borderAlpha = Animation.clamp01(unrollTime * 2.5f) * (1 - closeEased);
        r.outline(x, y, sidebarWidth + mainWidth, WINDOW_HEIGHT, RADIUS, 1, Color.multiplyAlpha(0xFFFFFF, 0.07f * borderAlpha));
    }

    private final Animation handleHover = new Animation(0);
    private final Spring handlePop = new Spring(0);

    private float[] handleCenter() {
        return new float[] { windowX + sidebarWidth, windowY + HANDLE_Y };
    }

    private static final float HANDLE_Y = 33;
    private static final float HANDLE_RADIUS = 9;

    private void renderSidebarHandle(Renderer2D r, float x, float y) {
        float cx = x + sidebarWidth;
        float cy = y + HANDLE_Y;
        boolean over = context.isHovered(cx - HANDLE_RADIUS - 2, cy - HANDLE_RADIUS - 2, HANDLE_RADIUS * 2 + 4, HANDLE_RADIUS * 2 + 4);
        if (over) {
            context.tooltip(Lang.tr(GuiPrefs.sidebarExpanded() ? "Collapse sidebar" : "Expand sidebar"),
                Lang.tr("Shows the names of the pages next to the icons, Ctrl B"));
        }
        float hover = context.animate(handleHover, over ? 1 : 0, 1.3f);
        float pop = context.spring(handlePop, 0, 420, 12);
        float open = Animation.easeInOutCubic(sidebarExpand.get());
        float shown = Math.max(sidebarHover.get(), hover);
        float ripple = context.animate(handleRipple, 0, 0.9f);
        if (shown <= 0.01f && ripple <= 0.01f) return;
        float radius = (HANDLE_RADIUS - 1.5f) * (1 + hover * 0.1f + pop * 0.06f);
        if (ripple > 0.01f) r.circleOutline(cx, cy, radius + (1 - ripple) * 12, 1, Color.multiplyAlpha(theme.accent, 0.7f * ripple));
        r.pushAlpha(shown);
        r.circle(cx, cy, radius, Color.lerp(0xFF0B0B0D, 0xFF18181B, hover));
        r.push();
        r.rotate(-90 + 180 * open, cx, cy);
        Icons.chevron(r, cx, cy, 6, 0, Color.lerp(Theme.MUTED, Theme.TEXT, hover));
        r.pop();
        r.popAlpha();
    }

    private void renderAmbient(Renderer2D r, float mainX, float y) {
        if (closing || !theme.particles) return;
        sparkleTimer -= context.delta;
        if (sparkleTimer <= 0) {
            sparkleTimer = 0.35f + ThreadLocalRandom.current().nextFloat() * 0.5f;
            float sx = mainX + 20 + ThreadLocalRandom.current().nextFloat() * (MAIN_WIDTH - 40);
            float sy = y + WINDOW_HEIGHT * (0.45f + ThreadLocalRandom.current().nextFloat() * 0.5f);
            particles.drift(sx, sy, Color.multiplyAlpha(theme.accent, 0.35f));
        }
    }

    private void renderSidebar(Renderer2D r, float x, float y) {
        float logoIn = Animation.easeOutElastic(Animation.stagger(openTime, 0.1f, 0.9f));
        r.push();
        float logoCenterX = x + 22 + 10;
        float logoCenterY = y + 24 + 9;
        r.translate(logoCenterX, logoCenterY);
        r.scale(logoIn, logoIn);
        r.rotate((1 - logoIn) * -40, 0, 0);
        r.translate(-logoCenterX, -logoCenterY);
        if (Theme.russia()) Theme.flag(r, logoCenterX - 11, logoCenterY - 10, 22, 20, c -> Icons.logo(r, logoCenterX, logoCenterY, 20, c));
        else Icons.logo(r, logoCenterX, logoCenterY, 20, Theme.TEXT);
        if (dev.features.visuals.newyear.NewYear.hatsOn()) logoHat.draw(r, logoCenterX + 2.5f, logoCenterY - 5.5f, 15, 14, context.delta, 1);
        r.pop();

        float open = Animation.easeInOutCubic(sidebarExpand.get());
        boolean overSidebar = context.isHovered(x, y, sidebarWidth, WINDOW_HEIGHT);
        float sideHover = context.animate(sidebarHover, overSidebar ? 1 : 0, 1.2f);
        boolean overLogo = context.isHovered(x + 10, y + 12, sidebarWidth - 20, 42);
        float logoGlow = context.animate(logoHover, overLogo ? 1 : 0, 1.3f);
        if (overLogo) {
            context.tooltip(Lang.tr(GuiPrefs.sidebarExpanded() ? "Collapse sidebar" : "Expand sidebar"),
                Lang.tr("Shows the names of the pages next to the icons, Ctrl B"));
        }
        r.pushClip(x, y, sidebarWidth, WINDOW_HEIGHT, RADIUS, 0, 0, RADIUS);
        if (open > 0.01f) {
            String word = "ALIVE";
            float letterX = x + 50 - (1 - open) * 6;
            for (int k = 0; k < word.length(); k++) {
                String letter = word.substring(k, k + 1);
                float t = Animation.clamp01(open * 1.8f - k * 0.1f);
                float rise = (1 - Animation.easeOutBack(t)) * 7;
                r.pushAlpha(t * Animation.clamp01(logoIn));
                float letterY = Theme.textY(Theme.BOLD, 13.5f, logoCenterY + rise);
                if (Theme.russia()) {
                    float lx = letterX;
                    Theme.flag(r, lx - 1, logoCenterY + rise - 7, Theme.BOLD.width(letter, 13.5f) + 2, 14, c -> r.text(Theme.BOLD, letter, lx, letterY, 13.5f, c));
                } else {
                    r.text(Theme.BOLD, letter, letterX, letterY, 13.5f, Theme.TEXT);
                }
                r.popAlpha();
                letterX += Theme.BOLD.width(letter, 13.5f) + 1.1f;
            }
            if (open > 0.8f) {
                String version = "26.3";
                float vx = x + sidebarWidth - 19 - Theme.MEDIUM.width(version, 9);
                r.text(Theme.MEDIUM, version, vx, Theme.textY(Theme.MEDIUM, 9, logoCenterY), 9,
                    Color.multiplyAlpha(SECONDARY, (open - 0.8f) * 5 * Animation.clamp01(logoIn)));
            }
        }
        r.popClip();

        float ruleWidth = sidebarWidth - 36;
        r.rect(x + 18, y + 57, ruleWidth, 1, 0.5f, Color.multiplyAlpha(0x228CCBFF, open));
        int active = !searchingModules() ? slotOf(page) : -1;
        float targetCenter = iconY(Math.max(active, 0));
        boolean down = targetCenter > (indicatorTop.get() + indicatorBottom.get()) / 2;
        float half = indicatorHalf();
        context.spring(indicatorTop, targetCenter - half, down ? 90 : 320, down ? 16 : 26);
        context.spring(indicatorBottom, targetCenter + half, down ? 320 : 90, down ? 26 : 16);
        if (Math.abs(indicatorTop.get() - (targetCenter - half)) > 200) {
            indicatorTop.set(targetCenter - half);
            indicatorBottom.set(targetCenter + half);
        }
        float topEdge = y + indicatorTop.get();
        float bottomEdge = y + indicatorBottom.get();
        boolean onSettings = !searchingModules() && currentPage().isSettings();
        float indicatorAlpha = onSettings ? 0 : active >= 0 ? 1 : 0.25f;
        float blobHeight = Math.max(bottomEdge - topEdge, 20);
        float squeeze = Math.clamp((blobHeight - half * 2) / 60, 0, 0.35f);
        float blobWidth = 36 * (1 - squeeze * (1 - open));
        float blobLeft = lerp(x + ICON_X - blobWidth / 2, x + 9, open);
        float blobRight = lerp(x + ICON_X + blobWidth / 2, x + sidebarWidth - 9, open);
        if (indicatorAlpha > 0) {
            r.rect(blobLeft, topEdge, blobRight - blobLeft, blobHeight, Math.min(6, blobWidth / 2), Color.multiplyAlpha(0x228CCBFF, indicatorAlpha));
            float markHeight = Math.min(15, blobHeight * 0.48f);
            r.rect(blobLeft, topEdge + (blobHeight - markHeight) / 2, 2, markHeight, 1, Color.multiplyAlpha(ICE, indicatorAlpha));
        }

        float bounce = context.spring(iconBounce, 0, 420, 14);
        for (int i = 1; i < sidebar.size(); i++) {
            if (pages.get(sidebar.get(i)).kind() != Kind.FAVORITES || pages.get(sidebar.get(i - 1)).kind() != Kind.CATEGORY) continue;
            float dividerY = y + (iconY(i - 1) + iconY(i)) / 2;
            float shown = Animation.clamp01(Animation.stagger(openTime, 0.2f + i * 0.06f, 0.4f));
            float dividerLeft = lerp(x + ICON_X - 8, x + 16, open);
            float dividerRight = lerp(x + ICON_X + 8, x + sidebarWidth - 16, open);
            float dividerWidth = (dividerRight - dividerLeft) * shown;
            r.rect((dividerLeft + dividerRight) / 2 - dividerWidth / 2, dividerY - 0.5f, dividerWidth, 1, 0.5f, Color.multiplyAlpha(0x1AFFFFFF, shown));
        }
        float flip = context.animate(listFlip, currentPage().kind() == Kind.RECENT && !searchingModules() ? 1 : 0, 1.1f);
        for (int i = 0; i < sidebar.size(); i++) {
            Page p = pages.get(sidebar.get(i));
            float iconCenterY = y + iconY(i);
            float iconCenterX = x + ICON_X;
            float entered = Animation.easeOutBack(Animation.stagger(openTime, 0.18f + i * 0.06f, 0.5f));
            boolean hovered = context.isHovered(x + 8, iconCenterY - iconHalf(), sidebarWidth - 16, iconHalf() * 2);
            float hover = context.animate(iconHovers.get(i), hovered ? 1 : 0, 1.3f);
            float rowHover = context.animate(rowHovers.get(i), hovered && i != active ? 1 : 0, 1.4f);
            if (rowHover > 0.01f && open > 0.01f) {
                r.rect(x + 9, iconCenterY - indicatorHalf(), sidebarWidth - 18, indicatorHalf() * 2, 7, Color.multiplyAlpha(0x198CCBFF, rowHover * open));
            }
            float rowOpen = Animation.clamp01((open - i * 0.045f) / Math.max(0.2f, 1 - (sidebar.size() - 1) * 0.045f));
            if (rowOpen > 0.01f) renderRowLabel(r, p, i, x, iconCenterY, rowOpen, i == active, hover, entered, flip);
            if (hovered && open < 0.5f) {
                if (p.kind() == Kind.FAVORITES) {
                    context.tooltip(Lang.tr("Favorites and recent") + "  ·  " + (i + 1), Lang.format("Starred modules and the last %d you used, click again to switch", GuiPrefs.RECENT_SIZE));
                } else {
                    context.tooltip(Lang.tr(p.title()) + "  ·  " + (i + 1), p.kind() == Kind.COSMETICS ? Lang.tr("Capes, wings, pets and hats")
                        : p.kind() == Kind.SKINS ? Lang.tr("Weapon skins, only you see them")
                        : p.category() == null ? Lang.tr(p.title())
                        : Lang.format("%d modules", Alive.MODULES.get(p.category()).size()));
                }
            }

            boolean selected = i == active;
            float alpha = selected ? 1 : 0.56f + 0.41f * hover;
            float size = ICON_SIZE * (1 + hover * 0.1f + (selected ? bounce * 0.05f : 0)) * entered;
            if (size <= 0.01f) continue;

            r.push();
            r.translate((1 - entered) * -10, 0);
            if (selected) r.rotate(bounce * 2.5f, iconCenterX, iconCenterY);
            int color = Theme.icon(Color.withAlpha(selected ? ICE : Color.lerp(0xFFDBE9FF, 0xFFA6DFFF, hover), alpha * Animation.clamp01(entered)));
            if (p.kind() == Kind.FAVORITES) {
                float starSize = size * (1 - Animation.easeInOutCubic(Animation.clamp01(flip * 2)));
                float clockSize = size * Animation.easeOutBack(Animation.clamp01(flip * 2 - 1));
                float spinAngle = flip * 360;
                if (starSize > 0.05f) {
                    r.push();
                    r.rotate(spinAngle, iconCenterX, iconCenterY);
                    r.icon(IconFont.BOLD_STAR_FILLED, iconCenterX, iconCenterY, starSize, color);
                    r.pop();
                }
                if (clockSize > 0.05f) {
                    r.push();
                    r.rotate(spinAngle - 360, iconCenterX, iconCenterY);
                    r.icon(IconFont.BOLD_CLOCK, iconCenterX, iconCenterY, clockSize, color);
                    r.pop();
                }
            } else {
                Icon icon = p.kind() == Kind.COSMETICS ? IconFont.FILL_SHIRT : p.kind() == Kind.SCRIPTS ? IconFont.FILL_FOLDER : p.kind() == Kind.SKINS ? IconFont.LUM_TARGET : Icons.category(p.category());
                r.icon(icon, iconCenterX, iconCenterY, size, color);
            }
            r.pop();
        }

        float avatarIn = Animation.easeOutBack(Animation.stagger(openTime, 0.35f, 0.6f));
        float avatarX = x + ICON_X;
        float avatarY = y + AVATAR_Y;
        boolean overAvatar = open > 0.5f ? context.isHovered(x + 8, avatarY - AVATAR_RADIUS - 4, sidebarWidth - 16, AVATAR_RADIUS * 2 + 8)
            : context.isHovered(avatarX - AVATAR_RADIUS, avatarY - AVATAR_RADIUS, AVATAR_RADIUS * 2, AVATAR_RADIUS * 2);
        float hover = context.animate(avatarHover, overAvatar ? 1 : 0, 1.2f);
        float spin = context.spring(avatarSpin, 0, 160, 9);
        float picked = context.animate(avatarSelected, onSettings ? 1 : 0, 1.1f);
        if (overAvatar && open < 0.5f) context.tooltip(Lang.tr("Settings"), Lang.tr("Configs and profile"));
        if (open > 0.01f) {
            r.pushClip(x, y, sidebarWidth, WINDOW_HEIGHT, RADIUS, 0, 0, RADIUS);
            r.pushAlpha(open * avatarIn);
            float tx = x + LABEL_X - (1 - open) * 10;
            String name = Theme.MEDIUM.trim(dev.features.misc.StreamerMode.self(Profile.get().name()), 10.5f, sidebarWidth - LABEL_X - 12);
            r.text(Theme.MEDIUM, name, tx, Theme.textY(Theme.MEDIUM, 10.5f, avatarY - 5.5f), 10.5f, Theme.TEXT);
            r.text(Theme.REGULAR, Lang.tr("Settings"), tx, Theme.textY(Theme.REGULAR, 9, avatarY + 6.5f), 9,
                Color.lerp(Theme.MUTED, theme.accent, Math.max(picked, hover * 0.6f)));
            r.popAlpha();
            r.popClip();
        }
        float radius = AVATAR_RADIUS * avatarIn * (1 + hover * 0.06f);
        if (radius > 0.1f) {
            if (hover > 0.01f) {
                for (int i = 0; i < 12; i++) {
                    float start = i * 30 + time * 60;
                    Icons.arc(r, avatarX, avatarY, radius + 3.5f, start, start + 14, 1, Color.multiplyAlpha(0x88FFFFFF, hover));
                }
            }
            r.push();
            r.rotate(spin * 25, avatarX, avatarY);
            r.texture(Profile.get().avatar(), avatarX - radius, avatarY - radius, radius * 2, radius * 2, radius, Color.WHITE);
            if (dev.features.visuals.newyear.NewYear.hatsOn()) avatarHat.draw(r, avatarX - radius * 0.3f, avatarY - radius * 0.55f, radius * 1.3f, -24, context.delta, 1);
            r.pop();
            r.circleOutline(avatarX, avatarY, radius, 1, 0x1FFFFFFF);
            if (picked > 0.01f) {
                r.circle(avatarX, avatarY, radius + 5 * picked, Color.multiplyAlpha(theme.accent, 0.10f * picked));
                r.circleOutline(avatarX, avatarY, radius + 2.5f * picked, 1.4f, Color.multiplyAlpha(theme.accent, picked));
            }
            float badge = Math.max(hover, picked) * avatarIn * (1 - open);
            if (badge > 0.01f) {
                float bx = avatarX + radius * 0.72f;
                float by = avatarY + radius * 0.72f;
                float br = 6.5f * Animation.easeOutBack(Animation.clamp01(badge));
                r.circle(bx, by, br + 1.2f, 0xFF0B0B0D);
                r.circle(bx, by, br, Color.lerp(0xFF1E1E22, theme.accent, picked));
                r.push();
                r.rotate(time * 90 * hover, bx, by);
                r.icon(Icons.SETTINGS, bx, by, br * 1.45f, Color.WHITE);
                r.pop();
            }
        }
    }

    private static float lerp(float a, float b, float t) {
        return a + (b - a) * t;
    }

    private void renderRowLabel(Renderer2D r, Page p, int slot, float x, float centerY, float open, boolean selected, float hover, float entered, float flip) {
        r.pushClip(x, centerY - 14, sidebarWidth - 9, 28);
        r.pushAlpha(open * Animation.clamp01(entered) * languageAlpha());
        float tx = x + LABEL_X - (1 - Animation.easeOutBack(open)) * 14;
        int color = selected ? 0xFFE1F4FF : Color.lerp(SECONDARY, 0xFFD0EEFF, hover);
        float size = 11.5f;
        float right = x + sidebarWidth - 17;
        int count = 0;
        int total = 0;
        if (p.kind() == Kind.CATEGORY) {
            for (Module m : pageModules(p.category(), module.mode.is("CherryPizza"))) {
                if (!Alive.MODULES.available(m)) continue;
                total++;
                if (m.isEnabled()) count++;
            }
        } else if (p.kind() == Kind.FAVORITES) {
            count = GuiPrefs.favorites().size();
        }
        boolean showCount = p.kind() == Kind.CATEGORY && total > 0 && open > 0.2f;
        String value = showCount ? count + "/" + total : null;
        float valueWidth = showCount ? Theme.MEDIUM.width(value, 9) : 0;

        if (p.kind() == Kind.FAVORITES) {
            float roll = Animation.easeInOutCubic(flip);
            r.pushAlpha(1 - roll);
            r.text(Theme.MEDIUM, Lang.tr("Favorites"), tx, Theme.textY(Theme.MEDIUM, size, centerY - roll * 10), size, color);
            r.popAlpha();
            r.pushAlpha(roll);
            r.text(Theme.MEDIUM, Lang.tr("Recent"), tx, Theme.textY(Theme.MEDIUM, size, centerY + (1 - roll) * 10), size, color);
            r.popAlpha();
        } else {
            String title = Lang.tr(p.title());
            float limit = Math.max(0, right - 4 - (showCount ? valueWidth + 7 : 0) - tx - 2);
            if (limit > 0 && Theme.MEDIUM.width(title, size) > limit) {
                title = Theme.MEDIUM.trim(title, size, limit).stripTrailing() + "\u2026";
            }
            r.text(Theme.MEDIUM, title, tx, Theme.textY(Theme.MEDIUM, size, centerY), size, color);
        }
        if (showCount) {
            int ink = count > 0 ? ICE : SECONDARY;
            float reveal = Animation.clamp01((open - 0.8f) / 0.2f);
            float opacity = reveal * (selected ? 1 : 0.64f + hover * 0.36f);
            r.text(Theme.MEDIUM, value, right - valueWidth, Theme.textY(Theme.MEDIUM, 9, centerY), 9, Color.multiplyAlpha(ink, opacity));
        }

        r.popAlpha();
        r.popClip();
    }


    private int modulesRevision = Alive.MODULES.revision();

    /** Script modules come and go at runtime (dev.scripting): add cards for new ones, drop the cards of removed ones. */
    private void syncModuleCards() {
        if (modulesRevision == Alive.MODULES.revision()) return;
        modulesRevision = Alive.MODULES.revision();
        java.util.Set<Module> present = java.util.Collections.newSetFromMap(new java.util.IdentityHashMap<>());
        present.addAll(Alive.MODULES.getAll());
        cards.keySet().removeIf(m -> !present.contains(m));
        layoutKey = "";
    }

    private static boolean matchesSearch(Module module, String query) {
        if (module.name.toLowerCase(Locale.ROOT).contains(query)) return true;
        for (String alias : module.aliases()) {
            if (alias.toLowerCase(Locale.ROOT).contains(query)) return true;
        }
        return false;
    }

    private void renderPage(Renderer2D r, float mainX, float y) {
        syncModuleCards();
        Page current = currentPage();
        boolean searching = searchingModules();

        List<ModuleCard> next = new ArrayList<>();
        if (searching) {
            String query = search.toLowerCase(Locale.ROOT);
            for (Module m : Alive.MODULES.getAll()) {
                if (hasCard(m) && Alive.MODULES.available(m) && matchesSearch(m, query)) next.add(cardFor(m));
            }
        } else if (current.kind() == Kind.SCRIPTS) {
            next.addAll(scriptCards(search));
        } else if (current.isList()) {
            for (Module m : current.kind() == Kind.FAVORITES ? favoritesSnapshot : recentSnapshot) {
                if (hasCard(m) && Alive.MODULES.available(m)) next.add(cardFor(m));
            }
        } else if (current.category() != null) {
            for (Module m : pageModules(current.category(), module.mode.is("CherryPizza"))) {
                if (!(m instanceof dev.features.visuals.world.Sounds) && Alive.MODULES.available(m)) next.add(cardFor(m));
            }
        }

        boolean filtering = onlyEnabled && (searching || current.category() != null || current.isList());
        String key = (searching ? "search:" + search : "page:" + page + (current.kind() == Kind.SCRIPTS ? ":" + search : "")) + ":" + module.mode.get() + (filtering ? ":on" : "");
        if (!key.equals(layoutKey)) {
            layoutKey = key;
            columns.clear();
            kept.clear();
        } else if (filtering) {
            for (ModuleCard card : shown) {
                if (!card.module.isEnabled()) kept.add(card);
            }
        }
        if (filtering) next.removeIf(card -> !card.module.isEnabled() && !kept.contains(card));
        if (dragCard != null && next.size() == shown.size() && next.containsAll(shown)) next = new ArrayList<>(shown);
        boolean favoritesPage = current.kind() == Kind.FAVORITES && !searching;
        for (ModuleCard card : cards.values()) card.setFaded(favoritesPage && !GuiPrefs.isFavorite(card.module));
        shown.clear();
        shown.addAll(next);
        for (ModuleCard card : shown) card.prepare(context);
        ModuleCard sounds = soundsCard();
        if (sounds != null && current.isSettings() && !searching) sounds.prepare(context);
        ModuleCard performance = performanceCard();
        if (performance != null && current.isSettings() && !searching) performance.prepare(context);

        String title = Lang.tr(searching ? "Search" : current.title());
        String sub;
        if (filtering) sub = Lang.format("%d enabled", shown.size());
        else if (searching) sub = shown.size() == 1 ? Lang.tr("1 result") : Lang.format("%d results", shown.size());
        else if (current.isSettings()) sub = greeting();
        else if (current.cosmetics()) sub = cosmeticsPage.subtitle(search);
        else if (current.kind() == Kind.SCRIPTS) sub = shown.size() == 1 ? Lang.tr("1 script module") : Lang.format("%d script modules", shown.size());
        else if (current.skins()) sub = skinsPage.subtitle(search);
        else sub = shown.size() == 1 ? Lang.tr("1 module") : Lang.format("%d modules", shown.size());
        if (!title.equals(shownTitle)) {
            previousTitle = shownTitle;
            previousSubtitle = subtitle;
            shownTitle = title;
            titleTime = 0;
        } else if (!sub.equals(subtitle) && !subtitle.isEmpty()) {
            subtitleBefore = subtitle;
            subtitleSwap.set(0);
        }
        subtitle = sub;

        renderHeader(r, mainX, y);
        float headerReveal = Animation.easeOutCubic(Animation.stagger(openTime, 0.25f, 0.5f));
        r.rect(mainX + CONTENT_X, y + CONTENT_TOP - 9, MAIN_WIDTH - CONTENT_X * 2, 1, 0.5f, Color.multiplyAlpha(0xFFFFFF, 0.06f * headerReveal));

        float top = y + CONTENT_TOP;
        float viewHeight = WINDOW_HEIGHT - CONTENT_TOP;
        float leftX = mainX + CONTENT_X;
        float rightX = leftX + COLUMN_WIDTH + COLUMN_GAP;

        if (pressCard != null && dragCard == null && Math.hypot(mouse.x - pressX, mouse.y - pressY) > DRAG_START) {
            if (canDrag() && shown.contains(pressCard)) {
                dragCard = pressCard;
                dragOffsetX = pressX - pressCard.x();
                dragOffsetY = pressY - pressCard.y();
                close();
            }
            pressCard = null;
        }
        if (dragCard != null && (!shown.contains(dragCard) || !canDrag())) dropCard();
        settleTime += context.delta;
        if (dragCard != null) {
            if (mouse.y < top + 24) scrollTarget -= 420 * context.delta;
            else if (mouse.y > y + WINDOW_HEIGHT - 24) scrollTarget += 420 * context.delta;
            dragDrawX = mouse.x - dragOffsetX - leftX;
            dragDrawY = mouse.y - dragOffsetY - (top - scroll.get());
            reorderForDrag(dragDrawX, dragDrawY);
            columns.clear();
        }

        float leftHeight = 0;
        float rightHeight = 0;
        float[] positions = new float[shown.size() * 2];
        for (int i = 0; i < shown.size(); i++) {
            ModuleCard card = shown.get(i);
            float cardHeight = card.height();
            Integer column = columns.get(card);
            if (column == null) {
                column = rightHeight < leftHeight - 0.5f ? 1 : 0;
                columns.put(card, column);
            }
            if (column == 0) {
                positions[i * 2] = leftX;
                positions[i * 2 + 1] = leftHeight;
                leftHeight += cardHeight + CARD_GAP;
            } else {
                positions[i * 2] = rightX;
                positions[i * 2 + 1] = rightHeight;
                rightHeight += cardHeight + CARD_GAP;
            }
        }

        boolean gliding = dragCard != null || settleTime < SETTLE_SECONDS;
        for (int i = 0; i < shown.size(); i++) {
            ModuleCard card = shown.get(i);
            float slotX = positions[i * 2] - leftX;
            float slotY = positions[i * 2 + 1];
            if (card == dragCard) {
                dragSlotX = slotX;
                dragSlotY = slotY;
            }
            if (!gliding || Float.isNaN(card.slotX.get())) {
                card.slotX.set(slotX);
                card.slotY.set(slotY);
            } else {
                context.animate(card.slotX, slotX, 0.75f);
                context.animate(card.slotY, slotY, 0.75f);
            }
            positions[i * 2] = leftX + card.slotX.get();
            positions[i * 2 + 1] = card.slotY.get();
        }

        if (current.isSettings() && !searching) {
            float configHeight = configCard.height();
            ModuleCard soundsCard = soundsCard();
            float soundsHeight = soundsCard == null ? 0 : soundsCard.height() + CARD_GAP;
            leftHeight = Math.max(leftHeight, configHeight + CARD_GAP + rotationSpace() + soundsHeight);
            ModuleCard performanceCard = performanceCard();
            float performanceHeight = performanceCard == null ? 0 : performanceCard.height() + CARD_GAP;
            rightHeight = Math.max(rightHeight, profileHeight() + CARD_GAP + themeCard.height() + CARD_GAP + performanceHeight);
        }

        if (scrollTo != null) {
            int index = shown.indexOf(scrollTo);
            if (index >= 0) {
                scrollTarget = positions[index * 2 + 1] - 20;
                scrollTo.highlight();
            }
            scrollTo = null;
        }
        contentHeight = Math.max(leftHeight, rightHeight) + 24;
        scrollTarget = Math.clamp(scrollTarget, 0, Math.max(0, contentHeight - viewHeight));
        float scrolled = context.animate(scroll, scrollTarget, 1.1f);

        boolean hoverAllowed = context.hoverAllowed;
        context.hoverAllowed = hoverAllowed && context.mouseY >= top - 6 && context.mouseY < y + WINDOW_HEIGHT && popover == null;
        r.pushClip(mainX, top - 6, MAIN_WIDTH, viewHeight + 6);

        float leave = Animation.clamp01(pageTime / 0.22f);
        if (leave < 1 && !leaving.isEmpty()) {
            r.push();
            r.translate(0, -14 * Animation.easeInOutCubic(leave));
            r.pushAlpha(1 - leave);
            boolean allowed = context.hoverAllowed;
            context.hoverAllowed = false;
            for (ModuleCard card : leaving) {
                if (!shown.contains(card)) card.render(context, card.x(), card.y(), card.width(), 1);
            }
            context.hoverAllowed = allowed;
            r.popAlpha();
            r.pop();
        } else {
            leaving.clear();
        }

        float pageStart = Math.min(openTime, pageTime);
        if (dragCard != null) context.hoverAllowed = false;
        float lift = context.animate(dragLift, dragCard != null ? 1 : 0, 1.2f);
        for (int i = 0; i < shown.size(); i++) {
            if (shown.get(i) == dragCard) {
                ModuleCard card = shown.get(i);
                r.rect(leftX + dragSlotX, top + dragSlotY - scrolled, COLUMN_WIDTH, card.height(), 10, Color.multiplyAlpha(Theme.CARD, 0.6f));
                continue;
            }
            float cardY = top + positions[i * 2 + 1] - scrolled;
            ModuleCard card = shown.get(i);
            if (cardY > y + WINDOW_HEIGHT + CULL_MARGIN || cardY + card.height() < top - CULL_MARGIN) {
                card.skip(positions[i * 2], cardY, COLUMN_WIDTH);
                continue;
            }
            float appear = Animation.stagger(pageStart, Math.min(i, 8) * 0.012f, 0.22f);
            card.render(context, positions[i * 2], cardY, COLUMN_WIDTH, appear);
        }

        if (dragCard != null) {
            ModuleCard card = dragCard;
            float cardX = leftX + dragDrawX;
            float cardY = top + dragDrawY - scrolled;
            float h = card.height();
            float s = 1 + 0.02f * lift;
            r.push();
            r.translate(cardX + COLUMN_WIDTH / 2, cardY + h / 2);
            r.scale(s, s);
            r.translate(-(cardX + COLUMN_WIDTH / 2), -(cardY + h / 2));
            r.shadow(cardX, cardY + 6, COLUMN_WIDTH, h, 10, 18, Color.multiplyAlpha(0xB0000000, lift));
            r.rect(cardX, cardY, COLUMN_WIDTH, h, 10, Theme.POPOVER);
            card.render(context, cardX, cardY, COLUMN_WIDTH, 1);
            r.pop();
        }

        if (current.isSettings() && !searching) {
            configCard.render(context, leftX, top - scrolled, COLUMN_WIDTH, Animation.stagger(pageStart, 0, 0.5f));
            if (showsRotations()) rotationCard.render(context, leftX, top - scrolled + configCard.height() + CARD_GAP, COLUMN_WIDTH, Animation.stagger(pageStart, 0.08f, 0.5f));
            ModuleCard soundsCard = soundsCard();
            if (soundsCard != null) {
                soundsCard.render(context, leftX, top - scrolled + configCard.height() + CARD_GAP + rotationSpace(), COLUMN_WIDTH, Animation.stagger(pageStart, 0.18f, 0.5f));
            }
            renderProfile(r, rightX, top - scrolled, Animation.stagger(pageStart, 0.06f, 0.5f));
            themeCard.render(context, rightX, top - scrolled + profileHeight() + CARD_GAP, COLUMN_WIDTH, Animation.stagger(pageStart, 0.12f, 0.5f));
            ModuleCard performanceCard = performanceCard();
            if (performanceCard != null) {
                performanceCard.render(context, rightX, top - scrolled + profileHeight() + CARD_GAP + themeCard.height() + CARD_GAP, COLUMN_WIDTH,
                    Animation.stagger(pageStart, 0.22f, 0.5f));
            }
        }

        if (current.cosmetics() && !searching) {
            cosmeticsPage.render(context, leftX, top, MAIN_WIDTH - CONTENT_X * 2, y + WINDOW_HEIGHT - 4, Animation.stagger(pageStart, 0, 0.5f), search);
        }
        if (current.skins() && !searching) {
            skinsPage.render(context, leftX, top, MAIN_WIDTH - CONTENT_X * 2, y + WINDOW_HEIGHT - 4, Animation.stagger(pageStart, 0, 0.5f), search);
        }

        String emptyTitle = null;
        String emptyText = null;
        if (shown.isEmpty() && searching && !filtering) {
            emptyTitle = Lang.tr("Nothing found");
            emptyText = Lang.format("No module matches \"%s\"", search);
        } else if (shown.isEmpty() && filtering) {
            emptyTitle = Lang.tr("Nothing enabled");
            emptyText = Lang.tr("The dot next to the search shows every module again");
        } else if (shown.isEmpty() && current.kind() == Kind.FAVORITES && !searching) {
            emptyTitle = Lang.tr("No favorites yet");
            emptyText = Lang.tr("Hover a card and click the star next to its name");
        } else if (shown.isEmpty() && current.kind() == Kind.SCRIPTS && search.isEmpty()) {
            emptyTitle = Lang.tr("No scripts yet");
            emptyText = Lang.tr("The plus at the top makes one and opens the editor");
        } else if (shown.isEmpty() && current.kind() == Kind.SCRIPTS) {
            emptyTitle = Lang.tr("Nothing found");
            emptyText = Lang.format("No script matches \"%s\"", search);
        } else if (shown.isEmpty() && current.kind() == Kind.RECENT && !searching) {
            emptyTitle = Lang.tr("Nothing here yet");
            emptyText = Lang.tr("The modules you toggle or tune show up here");
        }
        if (emptyTitle != null) {
            float empty = Animation.easeOutBack(Animation.clamp01(Math.min(titleTime, pageTime) * 3));
            r.pushAlpha(Animation.clamp01(empty));
            float cx = mainX + MAIN_WIDTH / 2;
            float cy = top + (y + WINDOW_HEIGHT - top) * 0.38f + (1 - empty) * 6;
            r.centeredText(Theme.MEDIUM, emptyTitle, cx, Theme.textY(Theme.MEDIUM, Theme.NAME_SIZE, cy + 4), Theme.NAME_SIZE, Theme.LABEL);
            r.centeredText(Theme.REGULAR, emptyText, cx, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, cy + 20), Theme.DESCRIPTION_SIZE, Theme.MUTED);
            r.popAlpha();
        }

        r.popClip();
        context.hoverAllowed = hoverAllowed;

        r.verticalGradient(mainX, top - 6, MAIN_WIDTH, 10, 0, PANEL_INK, Color.withAlpha(PANEL_INK, 0));
        if (!dev.ui.hud.HudStyle.classic()) {
            for (int i = 0; i < 5; i++) {
                r.pushClip(mainX, top - 6 + i * 2, MAIN_WIDTH, 2);
                r.pushAlpha(1 - (i + 0.5f) / 5);
                pageTint(r, mainX - 1, y, MAIN_WIDTH + 1, WINDOW_HEIGHT);
                r.popAlpha();
                r.popClip();
            }
        }
        r.verticalGradient(mainX, y + WINDOW_HEIGHT - 26, MAIN_WIDTH, 26, RADIUS, Color.withAlpha(PANEL_INK, 0), PANEL_INK);

        float overflow = contentHeight - viewHeight;
        float bar = context.animate(scrollbar, overflow > 1 ? 1 : 0);
        if (bar > 0.01f && overflow > 1) {
            float trackHeight = viewHeight - 30;
            float thumbHeight = Math.max(24, trackHeight * viewHeight / contentHeight);
            float thumbY = top + (trackHeight - thumbHeight) * (scrolled / overflow);
            r.rect(mainX + MAIN_WIDTH - 8, thumbY, 2.5f, thumbHeight, 1.25f, Color.multiplyAlpha(0x8783CFFF, bar));
        }

        if (!scriptEditor.visible()) renderNotice(r, mainX, y);
    }

    private void pageTint(Renderer2D r, float x, float y, float width, float height) {
        int clear = Color.withAlpha(theme.accent, 0);
        r.gradient(x, y, width, height, 0, RADIUS, RADIUS, 0, clear, Color.withAlpha(theme.accent, 0.04f), clear, clear);
    }

    private void renderHeader(Renderer2D r, float mainX, float y) {
        float headerIn = Animation.easeOutCubic(Animation.stagger(openTime, 0.3f, 0.5f));
        r.pushAlpha(headerIn);
        r.push();
        r.translate(0, (1 - headerIn) * -8);

        float textX = mainX + CONTENT_X + 22;
        float swap = Animation.clamp01(titleTime / 0.35f);
        float titleBaseline = y + 38;
        String pageNumber = String.format(Locale.ROOT, "%02d", page + 1);
        r.text(Theme.MEDIUM, pageNumber, mainX + CONTENT_X, Theme.baseline(Theme.MEDIUM, 10, titleBaseline), 10,
            Color.multiplyAlpha(context.theme.accent, 0.9f));
        float subtitleBaseline = y + 55.5f;
        float slots = context.animate(langSlot, (onSettingsPage() ? 0 : 1) + (foldAvailable() ? 1 : 0), 1.1f);
        langX = SEARCH_X - (FILTER_GAP + SEARCH_HEIGHT) * slots;
        float tabsShown = context.animate(listTabsShown, currentPage().isList() && !searchingModules() ? 1 : 0, 1.1f);
        r.pushClip(mainX, y + 18, langX - 10 - (LIST_TABS_WIDTH + FILTER_GAP) * tabsShown, 46);
        if (swap < 1 && !previousTitle.isEmpty()) {
            float out = Animation.easeInOutCubic(swap);
            r.pushAlpha(1 - out);
            r.text(Theme.BOLD, previousTitle, textX, Theme.baseline(Theme.BOLD, Theme.TITLE_SIZE, titleBaseline - out * 14), Theme.TITLE_SIZE, Theme.TEXT);
            r.text(Theme.REGULAR, previousSubtitle, textX, Theme.baseline(Theme.REGULAR, Theme.SUBTITLE_SIZE, subtitleBaseline - out * 10), Theme.SUBTITLE_SIZE, SECONDARY);
            r.popAlpha();
        }
        float in = Animation.easeOutBack(swap);
        r.pushAlpha(Animation.clamp01(swap * 1.5f));
        drawTyped(r, shownTitle, textX, Theme.baseline(Theme.BOLD, Theme.TITLE_SIZE, titleBaseline + (1 - in) * 14), swap);
        float roll = context.animate(subtitleSwap, 1, 1.5f);
        if (roll < 1 && swap >= 1) {
            float out = Animation.easeInOutCubic(roll);
            r.pushAlpha(1 - out);
            r.text(Theme.REGULAR, subtitleBefore, textX, Theme.baseline(Theme.REGULAR, Theme.SUBTITLE_SIZE, subtitleBaseline - out * 7), Theme.SUBTITLE_SIZE, SECONDARY);
            r.popAlpha();
            r.pushAlpha(Animation.clamp01(roll * 1.4f));
            r.text(Theme.REGULAR, subtitle, textX, Theme.baseline(Theme.REGULAR, Theme.SUBTITLE_SIZE, subtitleBaseline + (1 - Animation.easeOutBack(roll)) * 7), Theme.SUBTITLE_SIZE,
                Color.lerp(context.theme.accent, SECONDARY, out));
            r.popAlpha();
        } else {
            r.text(Theme.REGULAR, subtitle, textX, Theme.baseline(Theme.REGULAR, Theme.SUBTITLE_SIZE, subtitleBaseline + (1 - in) * 10), Theme.SUBTITLE_SIZE, SECONDARY);
        }
        r.popAlpha();
        r.popClip();

        renderSearch(r, mainX + SEARCH_X, y + SEARCH_Y);
        renderFilter(r, mainX + SEARCH_X - FILTER_GAP - SEARCH_HEIGHT, y + SEARCH_Y);
        renderFold(r, mainX + foldX(0), y + SEARCH_Y);
        renderConsoleButton(r, mainX + consoleX(), y + SEARCH_Y);
        renderFolderButton(r, mainX + folderX(), y + SEARCH_Y);
        renderListTabs(r, mainX + listTabsX(), y + SEARCH_Y, tabsShown);

        r.pop();
        r.popAlpha();
    }

    private void drawTyped(Renderer2D r, String text, float x, float y, float progress) {
        if (progress >= 1) {
            r.text(Theme.BOLD, text, x, y, Theme.TITLE_SIZE, Theme.TEXT);
            return;
        }

        float letterX = x;
        int count = text.codePointCount(0, text.length());
        int index = 0;
        for (int offset = 0; offset < text.length(); ) {
            int codepoint = text.codePointAt(offset);
            String letter = Character.toString(codepoint);
            float t = Animation.stagger(progress, index * (0.5f / Math.max(count, 1)), 0.5f);
            float drop = (1 - Animation.easeOutBack(t)) * -6;
            r.text(Theme.BOLD, letter, letterX, y + drop, Theme.TITLE_SIZE, Color.withAlpha(Color.WHITE, Animation.clamp01(t * 2)));
            letterX += Theme.BOLD.width(text.substring(0, offset + Character.charCount(codepoint)), Theme.TITLE_SIZE) - Theme.BOLD.width(text.substring(0, offset), Theme.TITLE_SIZE);
            offset += Character.charCount(codepoint);
            index++;
        }
    }

    private void renderSearch(Renderer2D r, float x, float y) {
        boolean active = searchFocused || !search.isEmpty();
        float focus = context.animate(searchFocus, active ? 1 : 0, 1.2f);
        float hover = context.animate(searchHover, context.isHovered(x, y, SEARCH_WIDTH, SEARCH_HEIGHT) ? 1 : 0, 1.2f);
        float wiggle = context.spring(searchWiggle, 0, 500, 12);
        float radius = 7;
        float centerY = y + SEARCH_HEIGHT / 2;

        r.rect(x, y, SEARCH_WIDTH, SEARCH_HEIGHT, radius, Color.lerp(Theme.FIELD, 0x2085C5FF, Math.max(hover * 0.65f, focus)));
        r.outline(x, y, SEARCH_WIDTH, SEARCH_HEIGHT, radius, 1, Color.lerp(0x148FCFFF, 0xAA71CCFF, Math.max(hover * 0.45f, focus)));

        float iconX = x + 16;
        r.push();
        r.rotate(wiggle * 12, iconX, centerY);
        Icons.search(r, iconX - 0.5f, centerY - 0.5f, 3.6f, Color.lerp(SECONDARY, ICE, Math.max(focus, hover * 0.65f)));
        r.pop();

        float textX = x + 30;
        float textY = Theme.textY(Theme.REGULAR, Theme.LABEL_SIZE, centerY);
        r.pushClip(x + 26, y, SEARCH_WIDTH - 60, SEARCH_HEIGHT);
        float caretX = textX;
        if (search.isEmpty()) {
            r.text(Theme.REGULAR, Lang.tr(currentPage().cosmetics() ? "Search cosmetics" : currentPage().skins() ? "Search weapons" : "Search modules"), textX + 4 * focus, textY, Theme.LABEL_SIZE, Color.multiplyAlpha(SECONDARY, 1 - 0.35f * focus));
        } else {
            String shownText = search;
            while (shownText.length() > 1 && Theme.MEDIUM.width(shownText, Theme.LABEL_SIZE) > SEARCH_WIDTH - 68) {
                shownText = shownText.substring(shownText.offsetByCodePoints(0, 1));
            }
            r.text(Theme.MEDIUM, shownText, textX, textY, Theme.LABEL_SIZE, Theme.TEXT);
            caretX = textX + Theme.MEDIUM.width(shownText, Theme.LABEL_SIZE) + 1;
        }
        if (active) {
            float blink = (float) (0.5 + 0.5 * Math.cos(time * 7));
            r.rect(caretX, centerY - 5.5f, 1, 11, 0.5f, Color.withAlpha(Color.WHITE, 0.85f * blink * focus));
        }
        r.popClip();

        float right = x + SEARCH_WIDTH - 9;
        if (search.isEmpty()) {
            String hint = searchFocused ? "Esc" : "Ctrl F";
            float hintWidth = Theme.MEDIUM.width(hint, Theme.HINT_SIZE);
            float capWidth = hintWidth + 10;
            float capHeight = 16;
            float capX = right - capWidth;
            r.rect(capX, centerY - capHeight / 2, capWidth, capHeight, 5, 0x0AFFFFFF);
            r.text(Theme.MEDIUM, hint, capX + 5, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, centerY), Theme.HINT_SIZE, Theme.MUTED);
        } else {
            boolean overClear = context.isHovered(x + SEARCH_WIDTH - 28, y, 28, SEARCH_HEIGHT);
            float clear = context.animate(searchClearHover, overClear ? 1 : 0, 1.4f);
            float cx = right - 7;
            r.circle(cx, centerY, 7, Color.lerp(0x14FFFFFF, 0x2EFFFFFF, clear));
            r.push();
            r.rotate(clear * 90, cx, centerY);
            Icons.cross(r, cx, centerY, 5, Color.lerp(Theme.LABEL, Theme.TEXT, clear));
            r.pop();
        }
    }

    private void renderFilter(Renderer2D r, float x, float y) {
        float visible = context.animate(filterShown, onSettingsPage() ? 0 : 1, 1.1f);
        if (visible <= 0.01f) return;
        float size = SEARCH_HEIGHT;
        boolean over = visible > 0.9f && context.isHovered(x, y, size, size);
        if (onScriptsPage()) {
            if (over) context.tooltip(Lang.tr("New script"), Lang.tr("Creates a script from the template and opens the editor"));
            float hv = context.animate(filterHover, over ? 1 : 0, 1.2f);
            float pp = context.spring(filterPop, 0, 420, 13);
            r.pushAlpha(visible);
            r.circle(x + size / 2, y + size / 2, size / 2, Color.lerp(Theme.FIELD, context.theme.accent(0.35f), hv));
            r.push();
            r.rotate(hv * 90 + pp * 10, x + size / 2, y + size / 2);
            r.icon(IconFont.PLUS, x + size / 2, y + size / 2, 12, Color.lerp(Theme.LABEL, Theme.TEXT, hv));
            r.pop();
            r.popAlpha();
            return;
        }
        if (over) {
            context.tooltip(Lang.tr("Only enabled"), Lang.tr(onlyEnabled ? "Click to show every module again" : "Shows only the modules that are on"));
        }
        float hover = context.animate(filterHover, over ? 1 : 0, 1.2f);
        float on = context.animate(filterOn, onlyEnabled ? 1 : 0, 1.1f);
        float pop = context.spring(filterPop, 0, 420, 13);
        float centerX = x + size / 2;
        float centerY = y + size / 2;

        r.pushAlpha(visible);
        r.circle(centerX, centerY, size / 2, Color.lerp(Theme.FIELD, 0x12FFFFFF, hover * 0.6f));
        float ring = 4.2f * (1 + pop * 0.08f);
        if (on > 0.01f) r.circle(centerX, centerY, ring + 3 * on, Color.multiplyAlpha(context.theme.accent, 0.12f * on));
        r.circleOutline(centerX, centerY, ring, 1.3f, Color.lerp(Color.lerp(Theme.MUTED, Theme.TEXT, hover * 0.5f), context.theme.accent, on));
        if (on > 0.01f) r.circle(centerX, centerY, (ring - 0.2f) * on, context.theme.accent);
        r.popAlpha();
    }

    private static float foldX(float offset) {
        return SEARCH_X - (FILTER_GAP + SEARCH_HEIGHT) * 2 + offset;
    }

    private boolean foldAvailable() {
        if (onSettingsPage()) return false;
        return !onCosmeticsPage() || searchingModules();
    }

    private boolean anyExpanded() {
        for (ModuleCard card : shown) {
            if (card.isExpanded()) return true;
        }
        return false;
    }

    private void renderFold(Renderer2D r, float x, float y) {
        float visible = context.animate(foldShown, foldAvailable() ? 1 : 0, 1.1f);
        if (visible <= 0.01f) return;
        float size = SEARCH_HEIGHT;
        boolean collapse = anyExpanded();
        boolean over = visible > 0.9f && context.isHovered(x, y, size, size);
        if (onScriptsPage()) {
            if (over) context.tooltip(Lang.tr("Reload all"), Lang.tr("Compiles every script again"));
            float hv = context.animate(foldHover, over ? 1 : 0, 1.2f);
            r.pushAlpha(visible);
            r.circle(x + size / 2, y + size / 2, size / 2, Color.lerp(Theme.FIELD, 0x12FFFFFF, hv * 0.6f));
            r.push();
            r.rotate(hv * 180, x + size / 2, y + size / 2);
            r.icon(IconFont.LUM_REFRESH, x + size / 2, y + size / 2, 12, Color.lerp(Theme.MUTED, Theme.TEXT, hv * 0.6f));
            r.pop();
            r.popAlpha();
            return;
        }
        if (over) context.tooltip(Lang.tr(collapse ? "Collapse all" : "Expand all"), Lang.tr(collapse ? "Folds every card on this page" : "Unfolds every card on this page"));
        float hover = context.animate(foldHover, over ? 1 : 0, 1.2f);
        float flip = context.animate(foldFlip, collapse ? 0 : 1, 1.1f);
        float pop = context.spring(foldPop, 0, 420, 13);
        float centerX = x + size / 2;
        float centerY = y + size / 2;
        r.pushAlpha(visible);
        r.circle(centerX, centerY, size / 2, Color.lerp(Theme.FIELD, 0x12FFFFFF, hover * 0.6f));
        int color = Color.lerp(Theme.MUTED, Theme.TEXT, hover * 0.6f);
        float gap = 2.6f + pop * 0.4f;
        Icons.chevron(r, centerX, centerY - gap, 7, flip, color);
        Icons.chevron(r, centerX, centerY + gap, 7, 1 - flip, color);
        r.popAlpha();
    }

    private void renderLanguage(Renderer2D r, float x, float y) {
        float size = SEARCH_HEIGHT;
        boolean over = context.isHovered(x, y, size, size);
        if (over) context.tooltip(Lang.tr("Language"), Lang.russian() ? "Нажми, чтобы переключить на английский" : "Click to switch the menu to Russian");
        float hover = context.animate(langHover, over ? 1 : 0, 1.2f);
        float roll = context.animate(langRoll, 1, 1.4f);
        float pop = context.spring(langPop, 0, 420, 13);
        float centerX = x + size / 2;
        float centerY = y + size / 2;
        r.circle(centerX, centerY, size / 2 * (1 + pop * 0.04f), Color.lerp(Theme.FIELD, 0x12FFFFFF, hover * 0.6f));
        if (hover > 0.01f) r.circleOutline(centerX, centerY, size / 2 - 0.5f, 1, Color.multiplyAlpha(context.theme.accent, 0.35f * hover));
        float textSize = 9.5f * (1 + pop * 0.08f);
        int color = Color.lerp(Theme.MUTED, Theme.TEXT, Math.max(hover * 0.7f, 1 - roll));
        r.pushClip(x, centerY - 9, size, 18);
        float eased = Animation.easeInOutCubic(roll);
        if (roll < 1 && !langPrevious.isEmpty()) {
            float width = Theme.MEDIUM.width(langPrevious, textSize);
            r.pushAlpha(1 - eased);
            r.text(Theme.MEDIUM, langPrevious, centerX - width / 2, Theme.textY(Theme.MEDIUM, textSize, centerY - eased * 12), textSize, color);
            r.popAlpha();
        }
        String code = Lang.code();
        float width = Theme.MEDIUM.width(code, textSize);
        r.pushAlpha(Animation.clamp01(roll * 1.4f));
        r.text(Theme.MEDIUM, code, centerX - width / 2, Theme.textY(Theme.MEDIUM, textSize, centerY + (1 - Animation.easeOutBack(roll)) * 12), textSize,
            Color.lerp(context.theme.accent, color, eased));
        r.popAlpha();
        r.popClip();
    }

    private static final float LIST_TABS_WIDTH = 68;

    private float listTabsX() {
        return langX - FILTER_GAP - LIST_TABS_WIDTH;
    }

    private void renderListTabs(Renderer2D r, float x, float y, float shown) {
        if (shown <= 0.01f) return;
        float h = SEARCH_HEIGHT;
        float w = LIST_TABS_WIDTH;
        boolean recent = currentPage().kind() == Kind.RECENT;
        boolean over = shown > 0.9f && context.isHovered(x, y, w, h);
        boolean overLeft = over && context.mouseX < x + w / 2;
        if (over) {
            context.tooltip(overLeft ? Lang.tr("Favorites") : Lang.tr("Recent"), overLeft ? Lang.tr("The modules you starred")
                : Lang.format("The last %d modules you toggled or tuned", GuiPrefs.RECENT_SIZE));
        }
        float hover = context.animate(listTabsHover, over ? 1 : 0, 1.2f);
        float slide = context.animate(listTabsSlide, recent ? 1 : 0, 1.3f);
        float eased = Animation.easeOutBack(slide);
        float in = Animation.easeOutBack(shown);
        r.pushAlpha(Animation.clamp01(shown * 1.4f));
        r.push();
        r.translate((1 - in) * 14, 0);
        r.rect(x, y, w, h, h / 2, Color.lerp(Theme.FIELD, 0x12FFFFFF, hover * 0.4f));
        float pad = 3;
        float knob = w / 2 - pad;
        float knobX = x + pad + eased * (w / 2 - pad);
        r.rect(knobX, y + pad, knob, h - pad * 2, (h - pad * 2) / 2, Color.multiplyAlpha(context.theme.accent, 0.22f));
        float cy = y + h / 2;
        int on = Theme.TEXT;
        int off = Theme.MUTED;
        r.icon(IconFont.BOLD_STAR, x + w / 4 + pad / 2, cy, 12 * (1 + (1 - slide) * 0.06f), Color.lerp(on, off, slide));
        r.icon(IconFont.BOLD_CLOCK, x + w * 3 / 4 - pad / 2, cy, 12 * (1 + slide * 0.06f), Color.lerp(off, on, slide));
        r.pop();
        r.popAlpha();
    }

    private boolean overListTabs(float mx, float my) {
        if (!currentPage().isList() || searchingModules()) return false;
        float x = windowX + sidebarWidth + listTabsX();
        float y = windowY + SEARCH_Y;
        return mx >= x && mx < x + LIST_TABS_WIDTH && my >= y && my < y + SEARCH_HEIGHT;
    }

    private boolean overLanguage(float mx, float my) {
        float x = windowX + sidebarWidth + langX;
        float y = windowY + SEARCH_Y;
        return mx >= x && mx < x + SEARCH_HEIGHT && my >= y && my < y + SEARCH_HEIGHT;
    }

    private void toggleLanguage() {
        if (languagePending) return;
        languagePending = true;
        languageTime = 0;
        langPop.kick(10);
        float cx = windowX + sidebarWidth + langX + SEARCH_HEIGHT / 2;
        float cy = windowY + SEARCH_Y + SEARCH_HEIGHT / 2;
        particles.burst(cx, cy, 7, Particles.Kind.SPARKLE, theme.accent, 45);
        close();
    }

    private void updateLanguageSwitch(float delta) {
        if (languageTime < 0) return;
        languageTime += delta * Math.max(0.5f, theme.speed / 14);
        if (languagePending && languageTime >= LANGUAGE_SWAP) {
            languagePending = false;
            langPrevious = Lang.code();
            Lang.toggle();
            langRoll.set(0);
        }
        if (languageTime >= LANGUAGE_END) languageTime = -1;
    }

    private float languageDip() {
        if (languageTime < 0) return 0;
        if (languageTime < LANGUAGE_SWAP) return Animation.easeInOutCubic(languageTime / LANGUAGE_SWAP);
        return 1 - Animation.easeOutCubic(Animation.clamp01((languageTime - LANGUAGE_SWAP) / (LANGUAGE_END - LANGUAGE_SWAP)));
    }

    private float languageAlpha() {
        return 1 - 0.85f * languageDip();
    }

    private void renderLanguageSweep(Renderer2D r, float x, float y) {
        if (languageTime < 0) return;
        float t = Animation.easeInOutCubic(Animation.clamp01(languageTime / LANGUAGE_END));
        float band = 70;
        float bx = x - band + (windowWidth() + band * 2) * t;
        float alpha = (float) Math.sin(Math.PI * t);
        r.pushClip(x, y, windowWidth(), WINDOW_HEIGHT, RADIUS);
        r.shadow(bx - band / 2, y - 20, band, WINDOW_HEIGHT + 40, band / 2, 40, Color.multiplyAlpha(theme.accent, 0.10f * alpha));
        r.shadow(bx - 6, y - 20, 12, WINDOW_HEIGHT + 40, 6, 14, Color.multiplyAlpha(Color.WHITE, 0.05f * alpha));
        r.popClip();
    }

    private boolean overFold(float mx, float my) {
        float x = windowX + sidebarWidth + foldX(0);
        float y = windowY + SEARCH_Y;
        return foldAvailable() && mx >= x && mx < x + SEARCH_HEIGHT && my >= y && my < y + SEARCH_HEIGHT;
    }

    private void toggleFold() {
        boolean collapse = anyExpanded();
        for (ModuleCard card : shown) card.setExpanded(!collapse);
        foldPop.kick(10);
        close();
    }

    private static float consoleX() {
        return foldX(-2 * (FILTER_GAP + SEARCH_HEIGHT));
    }

    private void renderConsoleButton(Renderer2D r, float x, float y) {
        float visible = context.animate(consoleShown, onScriptsPage() ? 1 : 0, 1.1f);
        if (visible <= 0.01f) return;
        float size = SEARCH_HEIGHT;
        boolean over = visible > 0.9f && context.isHovered(x, y, size, size);
        if (over) context.tooltip(Lang.tr("Console"), Lang.tr("Script logs, compile results and errors, opens beside the menu"));
        float hv = context.animate(consoleHover, over ? 1 : 0, 1.2f);
        boolean on = scriptConsole.isOpen();
        float cx = x + size / 2;
        float cy = y + size / 2;
        r.pushAlpha(visible);
        r.circle(cx, cy, size / 2, on ? context.theme.accent(0.35f + 0.15f * hv) : Color.lerp(Theme.FIELD, 0x12FFFFFF, hv * 0.6f));
        String glyph = ">_";
        r.text(Theme.BOLD, glyph, cx - Theme.BOLD.width(glyph, 10.5f) / 2, Theme.textY(Theme.BOLD, 10.5f, cy), 10.5f, on ? Theme.TEXT : Color.lerp(Theme.MUTED, Theme.TEXT, hv * 0.6f));
        r.popAlpha();
    }

    private static float folderX() {
        return foldX(-(FILTER_GAP + SEARCH_HEIGHT));
    }

    private void renderFolderButton(Renderer2D r, float x, float y) {
        float visible = context.animate(folderShown, onScriptsPage() ? 1 : 0, 1.1f);
        if (visible <= 0.01f) return;
        float size = SEARCH_HEIGHT;
        boolean over = visible > 0.9f && context.isHovered(x, y, size, size);
        if (over) context.tooltip(Lang.tr("Open folder"), Lang.tr("The folder with the script files"));
        float hv = context.animate(folderHover, over ? 1 : 0, 1.2f);
        r.pushAlpha(visible);
        r.circle(x + size / 2, y + size / 2, size / 2, Color.lerp(Theme.FIELD, 0x12FFFFFF, hv * 0.6f));
        r.icon(IconFont.FOLDER, x + size / 2, y + size / 2, 12, Color.lerp(Theme.MUTED, Theme.TEXT, hv * 0.6f));
        r.popAlpha();
    }

    private boolean overFolderButton(float mx, float my) {
        float x = windowX + sidebarWidth + folderX();
        float y = windowY + SEARCH_Y;
        return onScriptsPage() && mx >= x && mx < x + SEARCH_HEIGHT && my >= y && my < y + SEARCH_HEIGHT;
    }

    private boolean overConsoleButton(float mx, float my) {
        float x = windowX + sidebarWidth + consoleX();
        float y = windowY + SEARCH_Y;
        return onScriptsPage() && mx >= x && mx < x + SEARCH_HEIGHT && my >= y && my < y + SEARCH_HEIGHT;
    }

    private boolean overFilter(float mx, float my) {
        float x = windowX + sidebarWidth + SEARCH_X - FILTER_GAP - SEARCH_HEIGHT;
        float y = windowY + SEARCH_Y;
        return !onSettingsPage() && mx >= x && mx < x + SEARCH_HEIGHT && my >= y && my < y + SEARCH_HEIGHT;
    }

    private void toggleFilter() {
        onlyEnabled = !onlyEnabled;
        filterPop.kick(10);
        close();
        leaving.clear();
        leaving.addAll(shown);
        kept.clear();
        pageTime = 0;
        previousPage = page;
        scrollTarget = 0;
    }

    private static String greeting() {
        int hour = java.time.LocalTime.now().getHour();
        String part = hour >= 5 && hour < 12 ? "Good morning" : hour >= 12 && hour < 18 ? "Good afternoon" : hour >= 18 && hour < 23 ? "Good evening" : "Good night";
        return Lang.tr(part) + ", " + dev.features.misc.StreamerMode.self(Profile.get().name());
    }

    private float profileHeight() {
        return 112;
    }

    private void renderProfile(Renderer2D r, float x, float y, float appear) {
        float height = profileHeight();
        float eased = Animation.easeOutBack(appear);
        r.push();
        r.translate(0, (1 - eased) * 18);
        r.pushAlpha(Animation.clamp01(appear * 1.6f));
        r.rect(x, y, COLUMN_WIDTH, height, 10, Theme.CARD);

        float avatarX = x + ModuleCard.PADDING + 19;
        float avatarY = y + ModuleCard.PADDING + 19;
        float bob = (float) Math.sin(time * 2) * 1.2f;
        r.texture(Profile.get().avatar(), avatarX - 19, avatarY - 19 + bob, 38, 38, 19, Color.WHITE);
        r.circleOutline(avatarX, avatarY + bob, 19, 1, 0x1FFFFFFF);

        String name = dev.features.misc.StreamerMode.self(Profile.get().name());
        float textX = avatarX + 29;
        String shownName = Theme.MEDIUM.trim(name, Theme.NAME_SIZE, COLUMN_WIDTH - 90);
        r.text(Theme.MEDIUM, shownName, textX, Theme.textY(Theme.MEDIUM, Theme.NAME_SIZE, avatarY), Theme.NAME_SIZE, Theme.TEXT);
        if (theme.particles) {
            Particles.sparkle(r, textX + Theme.MEDIUM.width(shownName, Theme.NAME_SIZE) + 8, avatarY - 9, 2.6f + (float) Math.sin(time * 4) * 0.6f, time * 40, Color.multiplyAlpha(theme.accent, 0.8f));
        }

        int enabled = 0;
        int total = 0;
        for (Module m : Alive.MODULES.getAll()) {
            if (!m.savesEnabledState() || !Alive.MODULES.available(m)) continue;
            total++;
            if (m.isEnabled()) enabled++;
        }

        float rowY = y + 60;
        float inner = COLUMN_WIDTH - ModuleCard.PADDING * 2;
        float labelX = x + ModuleCard.PADDING;
        r.text(Theme.REGULAR, Lang.tr("Modules enabled"), labelX, Theme.textY(Theme.REGULAR, Theme.LABEL_SIZE, rowY + 11.4f), Theme.LABEL_SIZE, Theme.LABEL);
        String value = enabled + "/" + total;
        r.text(Theme.MEDIUM, value, labelX + inner - Theme.MEDIUM.width(value, Theme.LABEL_SIZE), Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, rowY + 11.4f), Theme.LABEL_SIZE, Theme.TEXT);
        float progress = total == 0 ? 0 : enabled / (float) total;
        float grow = Animation.easeOutCubic(Animation.stagger(appear, 0.3f, 0.7f));
        r.rect(labelX, rowY + 22.4f, inner, 4, 2, Theme.TRACK);
        r.rect(labelX, rowY + 22.4f, Math.max(4, inner * progress * grow), 4, 2, theme.accent);
        r.popAlpha();
        r.pop();
    }

    private void renderPopovers(Renderer2D r, float delta) {
        if (closingPopover != null) {
            float open = closingPopoverOpen.update(0, delta, theme.speed * 1.6f);
            if (open <= 0.01f) closingPopover = null;
            else closingPopover.render(context, open);
        }
        if (popover != null) {
            boolean hoverAllowed = context.hoverAllowed;
            context.hoverAllowed = !closing;
            popover.render(context, popoverOpen.update(1, delta, theme.speed * 0.9f));
            context.hoverAllowed = hoverAllowed;
        }
    }

    private void renderNotice(Renderer2D r, float mainX, float y) {
        boolean show = !notice.isEmpty() && System.currentTimeMillis() - noticeAt < NOTICE_MS;
        float alpha = context.animate(noticeAnimation, show ? 1 : 0, 0.9f);
        if (alpha <= 0.01f) return;

        float pop = context.spring(noticePop, 0, 400, 14);
        float textWidth = Theme.MEDIUM.width(notice, Theme.LABEL_SIZE);
        float boxWidth = textWidth + 40;
        float boxHeight = 28;
        float boxX = mainX + (MAIN_WIDTH - boxWidth) / 2;
        float boxY = y + WINDOW_HEIGHT - 16 - boxHeight + (1 - Animation.easeOutBack(alpha)) * 22;
        int color = noticeError ? Theme.ERROR : theme.accent;

        r.pushAlpha(alpha);
        r.push();
        float scale = 1 + pop * 0.03f;
        r.translate(boxX + boxWidth / 2, boxY + boxHeight / 2);
        r.scale(scale, scale);
        r.translate(-(boxX + boxWidth / 2), -(boxY + boxHeight / 2));
        r.shadow(boxX, boxY + 3, boxWidth, boxHeight, boxHeight / 2, 12, 0x99000000);
        r.rect(boxX, boxY, boxWidth, boxHeight, boxHeight / 2, Theme.POPOVER);
        float iconX = boxX + 15;
        float iconY = boxY + boxHeight / 2;
        r.circle(iconX, iconY, 7, Color.multiplyAlpha(color, 0.18f));
        if (noticeError) {
            r.rect(iconX - 0.7f, iconY - 3.6f, 1.4f, 4.2f, 0.7f, color);
            r.circle(iconX, iconY + 2.6f, 0.8f, color);
        } else {
            Icons.check(r, iconX, iconY, 11, Animation.clamp01(alpha * 1.3f), color);
        }
        r.text(Theme.MEDIUM, notice, boxX + 28, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, iconY), Theme.LABEL_SIZE, Theme.TEXT);
        r.pop();
        r.popAlpha();
    }

    private void renderTooltip(Renderer2D r, float width, float height, float delta) {
        String title = context.tooltipTitle;
        if (title != null && title.equals(tooltipTitle)) {
            tooltipTime += delta;
        } else {
            tooltipTime = 0;
            if (title != null) {
                tooltipTitle = title;
                tooltipText = context.tooltipText;
            }
        }

        boolean show = title != null && tooltipTime > 0.45f && popover == null && !dragging;
        float alpha = context.animate(tooltipAnimation, show ? 1 : 0, 1.3f);
        if (alpha <= 0.01f || tooltipTitle == null || tooltipText == null) return;

        float boxWidth = Math.max(Theme.MEDIUM.width(tooltipTitle, Theme.LABEL_SIZE), Theme.REGULAR.width(tooltipText, Theme.DESCRIPTION_SIZE)) + 20;
        float boxHeight = 36;
        float x = Math.clamp(context.mouseX + 12, 4, Math.max(4, width - boxWidth - 4));
        float y = Math.clamp(context.mouseY + 14, 4, Math.max(4, height - boxHeight - 4));
        y += (1 - Animation.easeOutBack(alpha)) * 5;

        r.pushAlpha(alpha);
        r.shadow(x, y + 3, boxWidth, boxHeight, 8, 12, 0x99000000);
        r.rect(x, y, boxWidth, boxHeight, 8, Theme.POPOVER);
        r.outline(x, y, boxWidth, boxHeight, 8, 1, Theme.FIELD_BORDER);
        r.text(Theme.MEDIUM, tooltipTitle, x + 10, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + 12.5f), Theme.LABEL_SIZE, Theme.TEXT);
        r.text(Theme.REGULAR, tooltipText, x + 10, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, y + 25.5f), Theme.DESCRIPTION_SIZE, Theme.MUTED);
        r.popAlpha();
    }

    public float @Nullable [] moduleRowBounds(Module module) {
        ModuleCard card = cards.get(module);
        if (card == null || !shown.contains(card)) return null;
        float top = windowY + CONTENT_TOP;
        if (card.y() + ModuleCard.HEADER_HEIGHT < top || card.y() > windowY + WINDOW_HEIGHT) return null;
        return toScreen(new float[] { card.x(), card.y(), card.width(), ModuleCard.HEADER_HEIGHT });
    }

    public float[] configFieldBounds() {
        return toScreen(configCard.fieldBounds());
    }

    public float @Nullable [] configRowBounds(String name) {
        if (!currentPage().isSettings() || !search.isEmpty()) return null;
        float[] row = configCard.rowBounds(name);
        return row == null ? null : toScreen(row);
    }

    public float configDeleteX() {
        return transform.transformPosition(configCard.deleteX(), 0, new Vector2f()).x;
    }

    private float[] toScreen(float[] bounds) {
        Vector2f min = transform.transformPosition(bounds[0], bounds[1], new Vector2f());
        Vector2f max = transform.transformPosition(bounds[0] + bounds[2], bounds[1] + bounds[3], new Vector2f());
        return new float[] { min.x, min.y, max.x - min.x, max.y - min.y };
    }

    private Vector2f toLocal(double x, double y) {
        return inverse.transformPosition((float) x, (float) y, new Vector2f());
    }

    private boolean onSettingsPage() {
        return currentPage().isSettings() && search.isEmpty();
    }

    private boolean onScriptsPage() {
        return currentPage().kind() == Kind.SCRIPTS;
    }

    private List<ModuleCard> scriptCards(String query) {
        long now = System.currentTimeMillis();
        if (now - scriptNamesAt > 1000) {
            scriptNamesAt = now;
            try {
                scriptNames = dev.scripting.ScriptManager.get().names();
            } catch (Throwable e) {
                scriptNames = new ArrayList<>();
            }
        }
        String q = query.toLowerCase(Locale.ROOT);
        List<ModuleCard> out = new ArrayList<>();
        java.util.Set<String> used = new java.util.HashSet<>();
        for (String name : scriptNames) {
            boolean scriptMatches = name.toLowerCase(Locale.ROOT).contains(q);
            List<ModuleCard> own = new ArrayList<>();
            for (Module m : Alive.MODULES.getAll()) {
                if (!(m instanceof dev.scripting.ScriptModule sm) || !sm.script.equals(name)) continue;
                ModuleCard card = cardFor(m);
                card.script = name;
                card.editScript = n -> scriptEditor.openFrom(n, card.boundsX(), card.boundsY(), card.boundsWidth(), card.height());
                card.notifier = this;
                card.openModule = this::openModule;
                if (scriptMatches || matchesSearch(m, q)) own.add(card);
            }
            if (!own.isEmpty()) {
                out.addAll(own);
                continue;
            }
            boolean hasModules = false;
            for (Module m : Alive.MODULES.getAll()) if (m instanceof dev.scripting.ScriptModule sm && sm.script.equals(name)) hasModules = true;
            if (hasModules || !scriptMatches) continue;
            dev.scripting.ScriptManager.ScriptResult result = null;
            try {
                result = dev.scripting.ScriptManager.get().result(name);
            } catch (Throwable ignored) {
            }
            dev.scripting.ScriptManager.Status status = result == null ? dev.scripting.ScriptManager.Status.NOT_LOADED : result.status();
            String description = switch (status) {
                case ERROR -> result.diagnostics().isEmpty() ? Lang.tr("The script has errors") : Lang.tr("Error") + ": " + result.diagnostics().getFirst().message().replace('\n', ' ');
                case COMPILING -> Lang.tr("Compiling…");
                case OK -> Lang.tr("Loaded, defines no modules");
                case NOT_LOADED -> Lang.tr("Not loaded");
            };
            String key = name + "\u0000" + description;
            used.add(key);
            ModuleCard card = scriptPlaceholders.computeIfAbsent(key, k -> new ModuleCard(new Module(name, description, Category.MISC) {
                @Override
                public void setEnabled(boolean enabled) {
                    scriptEditor.open(name);
                }
            }));
            card.script = name;
            card.editScript = n -> scriptEditor.openFrom(n, card.boundsX(), card.boundsY(), card.boundsWidth(), card.height());
            card.notifier = this;
            out.add(card);
        }
        scriptPlaceholders.keySet().retainAll(used);
        return out;
    }

    private void createScript() {
        dev.scripting.ScriptManager manager = dev.scripting.ScriptManager.get();
        List<String> names = manager.names();
        String name = "Script";
        for (int i = 2; names.contains(name); i++) name = "Script " + i;
        if (manager.create(name)) {
            scriptNamesAt = 0;
            scriptEditor.open(name);
        } else {
            notify(Lang.tr("Could not create a script"), true);
        }
    }

    private boolean onCosmeticsPage() {
        return currentPage().custom();
    }

    private boolean searchingModules() {
        return !search.isEmpty() && !currentPage().custom() && !onScriptsPage();
    }

    @Override
    public boolean mouseClicked(MouseButtonEvent event, boolean doubleClick) {
        if (closing) return true;
        Vector2f position = toLocal(event.x(), event.y());
        float mx = position.x;
        float my = position.y;
        int button = event.button();
        if (scriptConsole.covers(mx, my)) {
            if (popover != null) close();
            scriptConsole.mouseClicked(mx, my, button);
            return true;
        }
        if (scriptEditor.visible()) {
            if (popover != null && popover.mouseClicked(mx, my, button)) return true;
            close();
            if (scriptEditor.covers(mx, my)) {
                if (scriptEditor.isOpen()) scriptEditor.mouseClicked(mx, my, button);
                return true;
            }
            scriptEditor.close();
            if (scriptEditor.isOpen()) return true;
        }

        if (button != InputConstants.MOUSE_BUTTON_LEFT && button != InputConstants.MOUSE_BUTTON_RIGHT) {
            int bound = dev.core.module.setting.KeybindSetting.mouse(button);
            for (ModuleCard card : cards.values()) {
                if (card.isCapturingKeys()) {
                    card.keyPressed(bound);
                    return true;
                }
            }
            if (popover instanceof SettingsPopover panel && panel.isCapturingKeys()) {
                panel.keyPressed(bound);
                return true;
            }
        }

        if (overview || overviewShown.get() > 0.05f) {
            if (!overview) return true;
            for (int card = 0; card < 5; card++) {
                float[] rect = cardRects[card];
                if (Math.abs(mx - rect[0]) < rect[2] && Math.abs(my - rect[1]) < rect[3]) {
                    openCard(card);
                    return true;
                }
            }
            openCard(currentCard());
            return true;
        }

        if (button == InputConstants.MOUSE_BUTTON_4 && !inMusic() && !inRecorder() && !inBrowser() && !inBots() && !gesturing && previousPage >= 0 && previousPage < pages.size()) {
            select(previousPage);
            return true;
        }

        if ((inBrowser() || inBots()) && !gesturing) {
            int result = inBrowser() ? browser.mouseClicked(context, mx, my, button) : bots.mouseClicked(context, mx, my, button);
            switch (result) {
                case BrowserPanel.BACK -> setVertical(0);
                case BrowserPanel.DRAG -> startDrag(mx, my, button);
                case BrowserPanel.NONE -> {
                    browser.cancelInput();
                    bots.cancelInput();
                    if (button == InputConstants.MOUSE_BUTTON_LEFT) startGesture(mx);
                }
                default -> {
                }
            }
            return true;
        }

        if (inRecorder() && !gesturing) {
            switch (recorder.mouseClicked(context, mx, my, button)) {
                case RecorderPanel.BACK -> setSide(0);
                case RecorderPanel.DRAG -> startDrag(mx, my, button);
                case RecorderPanel.NONE -> {
                    recorder.cancelInput();
                    if (button == InputConstants.MOUSE_BUTTON_LEFT) startGesture(mx);
                }
                default -> {
                }
            }
            return true;
        }

        if (inMusic() || gesturing) {
            if (gesturing) return true;
            switch (music.mouseClicked(context, mx, my, button)) {
                case MusicPanel.BACK -> setMusic(false);
                case MusicPanel.DRAG -> startDrag(mx, my, button);
                case MusicPanel.NONE -> {
                    if (button == InputConstants.MOUSE_BUTTON_LEFT) startGesture(mx);
                }
                default -> {
                }
            }
            return true;
        }

        if (tutorialClicked(mx, my)) return true;

        if (onSettingsPage()) configCard.clickedAnywhere(mx, my);
        for (ModuleCard card : cards.values()) card.clickedAnywhere(mx, my);
        boolean overSearch = mx >= windowX + sidebarWidth + SEARCH_X && mx < windowX + sidebarWidth + SEARCH_X + SEARCH_WIDTH
            && my >= windowY + SEARCH_Y && my < windowY + SEARCH_Y + SEARCH_HEIGHT;
        if (overSearch && !searchFocused) dev.features.visuals.world.Sounds.ui(dev.game.ClientSounds.Sound.SEARCH);
        searchFocused = overSearch;

        if (popover != null) {
            if (popover.mouseClicked(mx, my, button)) return true;
            close();
            return true;
        }

        if (mx < windowX || mx >= windowX + windowWidth() || my < windowY || my >= windowY + WINDOW_HEIGHT) {
            if (button == InputConstants.MOUSE_BUTTON_LEFT) startGesture(mx);
            return true;
        }

        float[] handle = handleCenter();
        if (Math.hypot(mx - handle[0], my - handle[1]) <= HANDLE_RADIUS + 3) {
            toggleSidebar();
            handlePop.kick(10);
            handleRipple.set(1);
            particles.burst(handle[0], handle[1], 5, Particles.Kind.SPARKLE, theme.accent, 35);
            return true;
        }

        if (mx < windowX + sidebarWidth) {
            if (mx >= windowX + 10 && mx < windowX + sidebarWidth - 10 && my >= windowY + 12 && my < windowY + 54) {
                toggleSidebar();
                return true;
            }
            for (int i = 0; i < sidebar.size(); i++) {
                float iconCenter = windowY + iconY(i);
                if (my >= iconCenter - iconHalf() && my < iconCenter + iconHalf()) {
                    selectSlot(i);
                    return true;
                }
            }

            float avatarX = windowX + ICON_X;
            float avatarY = windowY + AVATAR_Y;
            boolean avatarRow = GuiPrefs.sidebarExpanded() && Math.abs(my - avatarY) <= AVATAR_RADIUS + 4;
            if (avatarRow || Math.hypot(mx - avatarX, my - avatarY) <= AVATAR_RADIUS + 2) {
                avatarSpin.kick(14);
                select(pageOf(Kind.SETTINGS));
                particles.burst(avatarX, avatarY - 4, 8, Particles.Kind.HEART, theme.accent, 60);
                particles.burst(avatarX, avatarY - 4, 6, Particles.Kind.SPARKLE, theme.accent, 50);
                return true;
            }

            startDrag(mx, my, button);
            return true;
        }

        if (overConsoleButton(mx, my)) {
            scriptConsole.toggle();
            return true;
        }
        if (overFolderButton(mx, my)) {
            try {
                com.mojang.blaze3d.Blaze3D.openPath(dev.scripting.ScriptManager.get().dir());
            } catch (Throwable e) {
                notify(Lang.tr("Could not open the folder"), true);
            }
            return true;
        }
        if (overFilter(mx, my)) {
            if (onScriptsPage()) createScript();
            else toggleFilter();
            return true;
        }
        if (overFold(mx, my)) {
            if (onScriptsPage()) {
                dev.scripting.ScriptManager.get().reloadAll();
                notify(Lang.tr("Reloading every script"), false);
            } else toggleFold();
            return true;
        }
        if (overListTabs(mx, my)) {
            boolean left = mx < windowX + sidebarWidth + listTabsX() + LIST_TABS_WIDTH / 2;
            select(pageOf(left ? Kind.FAVORITES : Kind.RECENT));
            return true;
        }

        if (overSearch) {
            if (!search.isEmpty() && mx >= windowX + sidebarWidth + SEARCH_X + SEARCH_WIDTH - 28) {
                search = "";
                scrollTarget = 0;
            }
            searchWiggle.kick(6);
            return true;
        }

        if (my < windowY + CONTENT_TOP - 6) {
            startDrag(mx, my, button);
            return true;
        }

        if (onSettingsPage()) {
            if (configCard.mouseClicked(mx, my, button)) return true;
            if (themeCard.mouseClicked(mx, my, button)) return true;
            if (showsRotations() && rotationCard.mouseClicked(mx, my, button)) return true;
            ModuleCard soundsCard = soundsCard();
            if (soundsCard != null && soundsCard.mouseClicked(mx, my, button)) return true;
            ModuleCard performanceCard = performanceCard();
            if (performanceCard != null && performanceCard.mouseClicked(mx, my, button)) return true;
            return true;
        }

        if (onCosmeticsPage()) {
            if (currentPage().skins()) skinsPage.mouseClicked(context, mx, my, button);
            else cosmeticsPage.mouseClicked(context, mx, my, button);
            return true;
        }

        for (ModuleCard card : shown) {
            if (button == InputConstants.MOUSE_BUTTON_LEFT && card.isHeaderBody(mx, my)) {
                pressCard = card;
                pressX = mx;
                pressY = my;
                card.pressHeader();
                return true;
            }
            boolean favorite = GuiPrefs.isFavorite(card.module);
            if (card.mouseClicked(mx, my, button)) {
                if (favorite && !GuiPrefs.isFavorite(card.module) && currentPage().kind() == Kind.FAVORITES && search.isEmpty()) {
                    notify(Lang.format("%s left your favorites, its star brings it back", card.module.name), false);
                }
                return true;
            }
        }

        return true;
    }

    private void startDrag(float mx, float my, int button) {
        if (button != InputConstants.MOUSE_BUTTON_LEFT) return;
        dragging = true;
        dragX = mx - windowX;
        dragY = my - windowY;
    }

    @Override
    public boolean mouseReleased(MouseButtonEvent event) {
        Vector2f position = toLocal(event.x(), event.y());
        recorder.mouseReleased(position.x, position.y, event.button());
        music.mouseReleased();
        if (inBrowser()) browser.mouseReleased(position.x, position.y, event.button());
        if (inBots()) bots.mouseReleased(position.x, position.y, event.button());
        if (event.button() == InputConstants.MOUSE_BUTTON_LEFT) {
            dragging = false;
            if (gesturing) endGesture();
            if (dragCard != null) {
                dropCard();
            } else if (pressCard != null) {
                if (pressCard.isHeaderBody(position.x, position.y)) pressCard.clickHeader();
            }
            pressCard = null;
        }
        if (popover != null) popover.mouseReleased(position.x, position.y, event.button());
        for (ModuleCard card : cards.values()) card.mouseReleased(position.x, position.y, event.button());
        configCard.mouseReleased(position.x, position.y, event.button());
        themeCard.mouseReleased(position.x, position.y, event.button());
        rotationCard.mouseReleased(position.x, position.y, event.button());
        cosmeticsPage.mouseReleased();
        skinsPage.mouseReleased();
        scriptEditor.mouseReleased();
        return true;
    }

    @Override
    public boolean mouseScrolled(double x, double y, double scrollX, double scrollY) {
        if (closing || overview) return true;
        if (scriptConsole.visible()) {
            Vector2f at = toLocal(x, y);
            if (scriptConsole.mouseScrolled(at.x, at.y, scrollY)) return true;
        }
        if (scriptEditor.visible()) {
            Vector2f at = toLocal(x, y);
            if (scriptEditor.covers(at.x, at.y)) {
                scriptEditor.mouseScrolled(at.x, at.y, scrollY);
                return true;
            }
        }
        if (popover != null) {
            Vector2f at = toLocal(x, y);
            if (popover.mouseScrolled(at.x, at.y, scrollY)) return true;
        }
        if (popover != null) {
            close();
            return true;
        }

        Vector2f position = toLocal(x, y);
        if (inMusic()) {
            music.mouseScrolled(position.x, position.y, scrollY);
            return true;
        }
        if (inRecorder()) {
            recorder.mouseScrolled(position.x, position.y, scrollY);
            return true;
        }
        if (inBrowser()) {
            browser.mouseScrolled(position.x, position.y, scrollY);
            return true;
        }
        if (inBots()) {
            bots.mouseScrolled(position.x, position.y, scrollY);
            return true;
        }
        if (position.x < windowX || position.x >= windowX + windowWidth() || position.y < windowY || position.y >= windowY + WINDOW_HEIGHT) return true;

        if (position.x < windowX + sidebarWidth) {
            int slot = slotOf(page);
            if (slot < 0) slot = sidebar.size();
            int next = Math.clamp(slot + (scrollY < 0 ? 1 : -1), 0, sidebar.size());
            if (next == sidebar.size()) select(pageOf(Kind.SETTINGS));
            else if (next != slotOf(page)) select(sidebar.get(next));
            return true;
        }

        if (onCosmeticsPage() && (currentPage().skins() ? skinsPage.mouseScrolled(position.x, position.y, scrollY)
            : cosmeticsPage.mouseScrolled(position.x, position.y, scrollY))) return true;
        for (ModuleCard card : shown) {
            if (card.mouseScrolled(position.x, position.y, scrollY)) return true;
        }
        if (onSettingsPage() && themeCard.mouseScrolled(position.x, position.y, scrollY)) return true;
        ModuleCard soundsCard = soundsCard();
        if (onSettingsPage() && soundsCard != null && soundsCard.mouseScrolled(position.x, position.y, scrollY)) return true;
        ModuleCard performanceCard = performanceCard();
        if (onSettingsPage() && performanceCard != null && performanceCard.mouseScrolled(position.x, position.y, scrollY)) return true;

        scrollTarget -= (float) scrollY * 36;
        dev.features.visuals.world.Sounds.ui(dev.game.ClientSounds.Sound.SCROLL, 0.5f);
        return true;
    }

    private static boolean isCtrlAlt(KeyEvent event) {
        int key = event.key();
        boolean ctrlKey = key == InputConstants.KEY_LCONTROL || key == InputConstants.KEY_RCONTROL;
        boolean altKey = key == InputConstants.KEY_LALT || key == InputConstants.KEY_RALT;
        return ctrlKey && event.hasAltDown() || altKey && event.hasControlDown();
    }

    @Override
    public boolean keyReleased(KeyEvent event) {
        if (inBrowser()) browser.keyReleased(event.key());
        return true;
    }

    @Override
    public boolean keyPressed(KeyEvent event) {
        if (closing) return true;
        int key = event.key();
        if (scriptEditor.visible()) {
            scriptEditor.keyPressed(key, event.hasControlDownWithQuirk(), event.hasShiftDown());
            return true;
        }
        if (isCtrlAlt(event)) {
            toggleOverview();
            return true;
        }
        if (overview) {
            if (key == InputConstants.KEY_ESCAPE) openCard(currentCard());
            return true;
        }
        boolean control = event.hasControlDownWithQuirk();

        if (control && (key == InputConstants.KEY_LEFT || key == InputConstants.KEY_RIGHT || key == InputConstants.KEY_UP || key == InputConstants.KEY_DOWN)
                && !(inBrowser() && browser.capturesKeys()) && !(inBots() && bots.capturesKeys()) && !(inRecorder() && recorder.capturesKeys())
                && !searchFocused && !scriptEditor.visible()) {
            moveWindow(key);
            return true;
        }

        if (inBrowser() || inBots()) {
            boolean captured = inBrowser() ? browser.capturesKeys() : bots.capturesKeys();
            if (inBrowser() ? browser.keyPressed(key, control) : bots.keyPressed(key, control)) return true;
            if (!captured && (key == InputConstants.KEY_BACKSPACE || key == (inBrowser() ? InputConstants.KEY_DOWN : InputConstants.KEY_UP))) setVertical(0);
            else if (key == InputConstants.KEY_ESCAPE || module.bind.matches(key) && !justOpened && !captured) requestClose();
            return true;
        }
        if (inRecorder()) {
            if (recorder.keyPressed(key, control)) return true;
            if (key == InputConstants.KEY_LEFT || key == InputConstants.KEY_BACKSPACE) setSide(0);
            else if (key == InputConstants.KEY_ESCAPE || module.bind.matches(key) && !justOpened && !recorder.capturesKeys()) requestClose();
            return true;
        }
        if (inMusic()) {
            if (music.keyPressed(key, control)) return true;
            if (key == InputConstants.KEY_RIGHT || key == InputConstants.KEY_BACKSPACE) setMusic(false);
            else if (key == InputConstants.KEY_ESCAPE || module.bind.matches(key) && !justOpened && !music.capturesKeys()) requestClose();
            return true;
        }

        if (tutorialStep >= 0 && key == InputConstants.KEY_ESCAPE) {
            finishTutorial();
            return true;
        }

        if (onSettingsPage() && configCard.isCapturingKeys()) {
            configCard.keyPressed(key, control);
            return true;
        }

        for (ModuleCard card : cards.values()) {
            if (card.isCapturingKeys()) {
                card.keyPressed(key);
                return true;
            }
        }
        if (popover instanceof SettingsPopover panel && panel.isCapturingKeys()) {
            panel.keyPressed(key);
            return true;
        }
        if (popover instanceof PresetsPopover presets && presets.isCapturingKeys()) {
            presets.keyPressed(key, control);
            return true;
        }
        if (popover instanceof TextPromptPopover prompt) {
            prompt.keyPressed(key, control);
            return true;
        }

        if (control && key == InputConstants.KEY_F) {
            if (!searchFocused) dev.features.visuals.world.Sounds.ui(dev.game.ClientSounds.Sound.SEARCH);
            searchFocused = true;
            searchWiggle.kick(6);
            return true;
        }
        if (control && key == InputConstants.KEY_B) {
            toggleSidebar();
            return true;
        }
        int number = Keys.digit(key);
        if (!searchFocused && !control && !module.bind.matches(key) && number >= 0) {
            if (number == 0) select(pageOf(Kind.SETTINGS));
            else if (number <= sidebar.size()) selectSlot(number - 1);
            return true;
        }

        if (key == InputConstants.KEY_ESCAPE) {
            if (popover != null) close();
            else if (!search.isEmpty()) {
                search = "";
                searchFocused = false;
            } else if (searchFocused) searchFocused = false;
            else requestClose();
        } else if (key == InputConstants.KEY_BACKSPACE && !search.isEmpty()) {
            search = control ? "" : search.substring(0, search.offsetByCodePoints(search.length(), -1));
            searchWiggle.kick(-3);
            scrollTarget = 0;
        } else if (module.bind.matches(key) && !justOpened && !searchFocused) {
            requestClose();
        }

        return true;
    }

    @Override
    public boolean charTyped(CharacterEvent event) {
        if (closing || !event.isAllowedChatCharacter()) return true;
        if (overview) return true;
        if (scriptEditor.visible()) {
            scriptEditor.charTyped(event.codepoint());
            return true;
        }
        if (inBrowser()) {
            browser.charTyped(event.codepoint());
            return true;
        }
        if (inBots()) {
            bots.charTyped(event.codepoint());
            return true;
        }
        if (inRecorder()) return true;
        if (inMusic()) {
            music.charTyped(event.codepoint());
            return true;
        }

        if (onSettingsPage() && configCard.isCapturingKeys()) {
            configCard.charTyped(event.codepoint());
            return true;
        }

        for (ModuleCard card : cards.values()) {
            if (card.isCapturingKeys()) {
                card.charTyped(event.codepoint());
                return true;
            }
        }
        if (popover instanceof SettingsPopover panel && panel.isCapturingKeys()) {
            panel.charTyped(event.codepoint());
            return true;
        }
        if (popover instanceof PresetsPopover presets && presets.isCapturingKeys()) {
            presets.charTyped(event.codepoint());
            return true;
        }
        if (popover instanceof TextPromptPopover prompt) {
            prompt.charTyped(event.codepoint());
            return true;
        }

        if (!searchFocused) return true;
        if (search.codePointCount(0, search.length()) < MAX_SEARCH_LENGTH) {
            if (search.isEmpty()) close();
            search += event.codepointAsString();
            searchWiggle.kick(4);
            scrollTarget = 0;
        }
        return true;
    }
}

















package dev.ui.clickgui;

import dev.ui.kit.GuiContext;
import dev.ui.kit.Icons;
import dev.ui.kit.Lang;
import dev.ui.kit.TextSwap;
import dev.ui.kit.Theme;
import dev.ui.kit.Animation;
import dev.ui.kit.Notifier;
import dev.ui.kit.Spring;
import dev.ui.kit.TextField;
import com.mojang.blaze3d.Blaze3D;
import com.mojang.blaze3d.platform.InputConstants;
import dev.core.config.ConfigManager;
import dev.ui.kit.component.Component;
import dev.ui.kit.component.Components;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;
import org.jspecify.annotations.Nullable;

import java.io.IOException;
import java.nio.file.Files;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

final class ConfigCard {
    static final float ROW_HEIGHT = 24;
    private static final float FIELD_HEIGHT = 26;
    private static final float HEADER = 34;
    private static final float FOOTER = 30;
    private static final float RADIUS = 10;
    private static final long REFRESH_MS = 1000;
    private static final long DELETE_CONFIRM_MS = 3000;

    private final ConfigManager configs;
    private final Notifier notifier;
    private final PopoverHost popovers;
    private final TextField nameField = new TextField("New config name", 32, codepoint ->
        Character.isLetterOrDigit(codepoint) || codepoint == ' ' || codepoint == '-' || codepoint == '_');
    private final Component<?> autosave;
    private final Map<String, Animation> hovers = new HashMap<>();
    private final Map<String, Animation> appear = new HashMap<>();
    private final Map<String, Float> rowPositions = new HashMap<>();
    private final Map<String, Animation> boundShown = new HashMap<>();
    private final Map<String, Spring> boundPops = new HashMap<>();
    private final Animation plusHover = new Animation(0);
    private final Animation folderHover = new Animation(0);
    private final Animation activeY = new Animation(Float.NaN);
    private final Animation autosaveOn = new Animation(1);
    private final Animation autosaveHover = new Animation(0);
    private final Spring plusSpin = new Spring(0);
    private final Map<String, Animation> glide = new HashMap<>();
    private final Map<String, Animation> activeShown = new HashMap<>();
    private final Map<String, Animation> deleteShown = new HashMap<>();
    private final Animation rowsShown = new Animation(Float.NaN);
    private final Animation dirtyShown = new Animation(0);
    private final TextSwap countText = new TextSwap();
    private final Map<String, Leaving> leaving = new java.util.LinkedHashMap<>();

    private static final class Leaving {
        final float top;
        final Animation fade = new Animation(1);

        Leaving(float top) {
            this.top = top;
        }
    }

    private List<String> names = List.of();
    private long listedAt;
    private @Nullable String pendingDelete;
    private long pendingDeleteAt;
    private float x;
    private float y;
    private float width;
    private float buttonTop;

    ConfigCard(ConfigManager configs, Notifier notifier, PopoverHost popovers) {
        this.configs = configs;
        this.notifier = notifier;
        this.popovers = popovers;
        this.autosave = Components.create(configs.autosave);
    }

    float height() {
        long now = System.currentTimeMillis();
        if (now - listedAt > REFRESH_MS) refresh();
        if (Float.isNaN(rowsShown.get())) rowsShown.set(names.size());
        return HEADER + FIELD_HEIGHT + 6 + rowsShown.get() * ROW_HEIGHT + FOOTER + 6;
    }

    int count() {
        return names.size();
    }

    void render(GuiContext context, float x, float y, float width, float appearProgress) {
        this.x = x;
        this.y = y;
        this.width = width;
        Renderer2D r = context.renderer;
        Theme theme = context.theme;
        if (pendingDelete != null && System.currentTimeMillis() - pendingDeleteAt > DELETE_CONFIRM_MS) pendingDelete = null;
        height();
        context.animate(rowsShown, names.size(), 0.9f);
        float height = height();

        float eased = Animation.easeOutBack(appearProgress);
        r.push();
        r.translate(0, (1 - eased) * 18);
        r.pushAlpha(Animation.clamp01(appearProgress * 1.6f));

        r.rect(x, y, width, height, RADIUS, Theme.CARD);

        float textX = x + ModuleCard.PADDING;
        float inner = width - ModuleCard.PADDING * 2;
        float headerCenter = y + HEADER / 2 + 1;
        r.text(Theme.MEDIUM, Lang.tr("Configs"), textX, Theme.textY(Theme.MEDIUM, Theme.NAME_SIZE, headerCenter), Theme.NAME_SIZE, Theme.TEXT);
        String count = Integer.toString(names.size());
        countText.draw(r, Theme.MEDIUM, count, x + width - ModuleCard.PADDING, Theme.textY(Theme.MEDIUM, Theme.DESCRIPTION_SIZE, headerCenter), Theme.DESCRIPTION_SIZE, Theme.MUTED, 1, context.delta);

        float rowY = y + HEADER;
        renderField(context, r, theme, textX, rowY, inner);
        rowY += FIELD_HEIGHT + 6;

        String current = configs.current();
        rowPositions.clear();
        Float activeTop = null;
        for (String name : names) {
            rowPositions.put(name, rowY);
            if (name.equals(current)) activeTop = rowY;
            rowY += ROW_HEIGHT;
        }

        if (activeTop != null) {
            if (Float.isNaN(activeY.get())) activeY.set(activeTop);
            float highlight = context.animate(activeY, activeTop, 0.9f);
            r.rect(x + 6, highlight + 1, width - 12, ROW_HEIGHT - 2, 7, 0x0AFFFFFF);
        }

        for (java.util.Iterator<Map.Entry<String, Leaving>> iterator = leaving.entrySet().iterator(); iterator.hasNext(); ) {
            Map.Entry<String, Leaving> entry = iterator.next();
            Leaving gone = entry.getValue();
            float fade = context.animate(gone.fade, 0, 1.1f);
            if (fade <= 0.01f) {
                iterator.remove();
                continue;
            }
            float centerY = gone.top + ROW_HEIGHT / 2;
            String shown = Theme.MEDIUM.trim(entry.getKey(), Theme.LABEL_SIZE, width - 140);
            r.text(Theme.MEDIUM, shown, x + 24 + (1 - fade) * 16, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, centerY), Theme.LABEL_SIZE,
                Color.multiplyAlpha(Theme.ERROR, fade * fade));
        }

        for (String name : names) {
            float entered = context.animate(appear.computeIfAbsent(name, n -> new Animation(0)), 1, 0.7f);
            float target = rowPositions.get(name);
            Animation slot = glide.computeIfAbsent(name, n -> new Animation(target));
            float top = context.animate(slot, target, 1.1f);
            r.pushAlpha(entered);
            r.push();
            r.translate((1 - Animation.easeOutCubic(entered)) * 12, 0);
            renderConfig(context, r, theme, name, top, name.equals(current));
            r.pop();
            r.popAlpha();
        }

        renderFooter(context, r, theme, textX, y + HEADER + FIELD_HEIGHT + 6 + rowsShown.get() * ROW_HEIGHT + 6, inner);
        r.popAlpha();
        r.pop();
    }

    private void renderFooter(GuiContext context, Renderer2D r, Theme theme, float textX, float top, float inner) {
        r.rect(textX, top - 3, inner, 1, Theme.CARD_BORDER);
        buttonTop = top;
        float centerY = top + FOOTER / 2 - 2;

        boolean overSwitch = context.isHovered(textX - 2, top, inner / 2, FOOTER - 4);
        float hover = context.animate(autosaveHover, overSwitch ? 1 : 0, 1.3f);
        float on = context.animate(autosaveOn, configs.autosave.isEnabled() ? 1 : 0, 1.2f);
        float switchWidth = 22;
        float switchHeight = 12;
        r.rect(textX, centerY - switchHeight / 2, switchWidth, switchHeight, switchHeight / 2, Color.lerp(Theme.SWITCH_OFF, theme.accent, on));
        float knob = textX + switchHeight / 2 + (switchWidth - switchHeight) * Animation.easeInOutCubic(on);
        r.circle(knob, centerY, switchHeight / 2 - 2, Color.lerp(Theme.KNOB_OFF, theme.onAccent(), on));
        r.text(Theme.REGULAR, Lang.tr("Autosave"), textX + switchWidth + 8, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE + 0.5f, centerY), Theme.DESCRIPTION_SIZE + 0.5f, Color.lerp(Theme.LABEL, Theme.TEXT, hover * 0.6f));

        String label = Lang.tr("Open folder");
        float labelSize = Theme.DESCRIPTION_SIZE + 0.5f;
        float labelWidth = Theme.REGULAR.width(label, labelSize);
        float right = textX + inner;
        boolean overFolder = context.isHovered(right - labelWidth - 18, top, labelWidth + 18, FOOTER - 4);
        float hovered = context.animate(folderHover, overFolder ? 1 : 0, 1.3f);
        int color = Color.lerp(Theme.MUTED, Theme.TEXT, hovered);
        Icons.folder(r, right - labelWidth - 9, centerY - hovered * 0.6f, 9, color);
        r.text(Theme.REGULAR, label, right - labelWidth, Theme.textY(Theme.REGULAR, labelSize, centerY), labelSize, color);
    }

    private void renderField(GuiContext context, Renderer2D r, Theme theme, float fieldX, float fieldY, float inner) {
        nameField.render(context, r, fieldX, fieldY, inner, FIELD_HEIGHT);

        float plusCenterX = fieldX + inner - FIELD_HEIGHT / 2;
        float plusCenterY = fieldY + FIELD_HEIGHT / 2;
        boolean overPlus = context.isHovered(fieldX + inner - FIELD_HEIGHT, fieldY, FIELD_HEIGHT, FIELD_HEIGHT);
        if (overPlus) context.tooltip(Lang.tr("Save as new"), Lang.tr("Saves the current modules under the typed name"));
        float hovered = context.animate(plusHover, overPlus || !nameField.text.isEmpty() ? 1 : 0, 1.2f);
        float spin = context.spring(plusSpin, 0, 200, 12);
        float size = FIELD_HEIGHT - 8;
        if (hovered > 0.01f) r.rect(plusCenterX - size / 2, plusCenterY - size / 2, size, size, 6, Color.multiplyAlpha(theme.accent, hovered));
        r.push();
        r.rotate(spin * 90, plusCenterX, plusCenterY);
        Icons.plus(r, plusCenterX, plusCenterY, 8, Color.lerp(Theme.MUTED, theme.onAccent(), hovered));
        r.pop();
    }

    private void renderConfig(GuiContext context, Renderer2D r, Theme theme, String name, float rowY, boolean active) {
        boolean hovered = context.isHovered(x + 6, rowY, width - 12, ROW_HEIGHT);
        float hover = context.animate(hovers.computeIfAbsent(name, n -> new Animation(0)), hovered ? 1 : 0, 1.3f);
        boolean deleting = name.equals(pendingDelete);

        if (hover > 0.01f && !active) r.rect(x + 6, rowY + 1, width - 12, ROW_HEIGHT - 2, 7, Color.multiplyAlpha(0x08FFFFFF, hover));

        float centerY = rowY + ROW_HEIGHT / 2;
        float on = context.animate(activeShown.computeIfAbsent(name, n -> new Animation(active ? 1 : 0)), active ? 1 : 0, 1.2f);
        int textColor = Color.lerp(Color.lerp(Theme.LABEL, Theme.TEXT, hover), Theme.TEXT, on);
        String shown = Theme.MEDIUM.trim(name, Theme.LABEL_SIZE, width - 140);
        if (shown.length() < name.length()) shown += "…";
        if (on > 0.01f) r.circle(x + 16, centerY, 2 * Animation.easeOutBack(on), Color.multiplyAlpha(theme.accent, Animation.clamp01(on * 1.5f)));
        float nameX = x + 24 + hover * 2;
        r.text(Theme.MEDIUM, shown, nameX, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, centerY), Theme.LABEL_SIZE, textColor);

        String server = ConfigManager.currentServer();
        boolean bound = server != null && name.equals(configs.boundConfig(server));
        float boundIn = context.animate(boundShown.computeIfAbsent(name, n -> new Animation(bound ? 1 : 0)), bound ? 1 : 0, 1.1f);
        float pop = context.spring(boundPops.computeIfAbsent(name, n -> new Spring(0)), 0, 380, 12);
        if (boundIn > 0.01f) {
            float globeX = nameX + Theme.MEDIUM.width(shown, Theme.LABEL_SIZE) + 9;
            float globeSize = 10 * Animation.easeOutBack(boundIn) * (1 + pop * 0.08f);
            r.push();
            r.rotate(pop * 12, globeX, centerY);
            r.icon(dev.gfx.canvas.font.IconFont.GLOBE, globeX, centerY, globeSize, Color.multiplyAlpha(theme.accent, Animation.clamp01(boundIn)));
            r.pop();
            if (context.isHovered(globeX - 6, rowY, 12, ROW_HEIGHT) && hover > 0.5f && !context.isHovered(x + width - 90, rowY, 90, ROW_HEIGHT)) {
                context.tooltip(Lang.format("Bound to %s", server), Lang.format("%s loads when you join %s", name, server));
            }
        }

        if (active) {
            float dirty = context.animate(dirtyShown, configs.isDirty() && hover < 0.5f ? 1 : 0, 1.3f);
            if (dirty > 0.01f) {
                float pulse = 0.6f + 0.4f * (float) Math.sin(context.time * 4);
                r.circle(x + width - 20, centerY, 2.2f * Animation.easeOutBack(dirty), Color.multiplyAlpha(theme.accent, pulse * dirty));
            }
        }

        float iconAlpha = Math.max(hover, deleting || popovers.isOpen(historyOwner(name)) ? 1 : 0);
        if (iconAlpha > 0.01f) {
            r.pushAlpha(iconAlpha);
            float bindX = x + width - 80;
            float historyX = x + width - 60;
            float saveX = x + width - 40;
            float deleteX = x + width - 20;
            boolean overBind = context.isHovered(bindX - 8, rowY, 16, ROW_HEIGHT);
            boolean overHistory = context.isHovered(historyX - 8, rowY, 16, ROW_HEIGHT);
            boolean overSave = context.isHovered(saveX - 8, rowY, 16, ROW_HEIGHT);
            boolean overDelete = context.isHovered(deleteX - 8, rowY, 16, ROW_HEIGHT);
            int bindColor = server == null ? Theme.MUTED : bound ? theme.accent : overBind ? Theme.TEXT : Theme.LABEL;
            r.icon(dev.gfx.canvas.font.IconFont.GLOBE, bindX + (1 - iconAlpha) * 6, centerY, 10, bindColor);
            r.icon(dev.gfx.canvas.font.IconFont.CLOCK, historyX + (1 - iconAlpha) * 6, centerY, 10, overHistory || popovers.isOpen(historyOwner(name)) ? Theme.TEXT : Theme.LABEL);
            Icons.disk(r, saveX + (1 - iconAlpha) * 6, centerY, 9, overSave ? Theme.TEXT : Theme.LABEL);

            float armed = context.animate(deleteShown.computeIfAbsent(name, n -> new Animation(0)), deleting ? 1 : 0, 1.5f);
            float shake = (float) Math.sin(context.time * 40) * 0.8f * armed;
            int deleteColor = Color.lerp(overDelete ? Color.lerp(Theme.TEXT, Theme.ERROR, 0.6f) : Theme.LABEL, Theme.ERROR, armed);
            Icons.cross(r, deleteX + (1 - iconAlpha) * 6 + shake, centerY, 7, deleteColor);
            r.popAlpha();

            if (overBind) {
                if (server == null) context.tooltip(Lang.tr("Bind to server"), Lang.format("Join a server to bind %s to it", name));
                else if (bound) context.tooltip(Lang.format("Unbind from %s", server), Lang.format("%s stops loading %s", server, name));
                else context.tooltip(Lang.format("Bind to %s", server), Lang.format("%s will load every time you join %s", name, server));
            } else if (overHistory) context.tooltip(Lang.tr("History"), Lang.format("The last %d saves of %s, click one to go back", ConfigManager.HISTORY_SIZE, name));
            else if (overSave) context.tooltip(Lang.tr("Save"), Lang.format("Overwrites %s with the current modules", name));
            else if (overDelete) context.tooltip(Lang.tr("Delete"), deleting ? Lang.format("Click again to delete %s", name) : Lang.format("Deletes %s", name));
            else if (hovered) context.tooltip(name, Lang.tr(active ? "The active config, changes are saved into it" : "Click to load"));
        }
    }

    boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + width && mouseY >= y && mouseY < y + height();
    }

    boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;

        float[] field = nameField.bounds();
        if (mouseX >= field[0] + field[2] - FIELD_HEIGHT && mouseX < field[0] + field[2] && mouseY >= field[1] && mouseY < field[1] + field[3]) {
            plusSpin.kick(8);
            create();
            return true;
        }

        if (nameField.isOver(mouseX, mouseY)) {
            nameField.focused = true;
            return true;
        }

        for (Map.Entry<String, Float> row : rowPositions.entrySet()) {
            float rowY = row.getValue();
            if (mouseY < rowY || mouseY >= rowY + ROW_HEIGHT || mouseX < x + 6 || mouseX >= x + width - 6) continue;
            clickConfig(row.getKey(), mouseX, mouseY, button);
            return true;
        }

        if (button == InputConstants.MOUSE_BUTTON_LEFT && mouseY >= buttonTop && mouseY < buttonTop + FOOTER - 4) {
            if (mouseX < x + width / 2) configs.autosave.toggle();
            else openFolder();
        }
        return true;
    }

    private void clickConfig(String name, float mouseX, float mouseY, int button) {
        if (button != InputConstants.MOUSE_BUTTON_LEFT) return;

        if (mouseX >= x + width - 88 && mouseX < x + width - 68) {
            pendingDelete = null;
            toggleBinding(name);
            return;
        }

        if (mouseX >= x + width - 68 && mouseX < x + width - 48) {
            pendingDelete = null;
            openHistory(name, mouseX, mouseY);
            return;
        }

        if (mouseX >= x + width - 28) {
            if (!name.equals(pendingDelete)) {
                pendingDelete = name;
                pendingDeleteAt = System.currentTimeMillis();
                return;
            }

            pendingDelete = null;
            if (configs.delete(name)) notifier.notify(Lang.format("Deleted %s", name), false);
            else notifier.notify(Lang.format("Could not delete %s", name), true);
            refresh();
            return;
        }

        pendingDelete = null;
        if (mouseX >= x + width - 48) {
            if (configs.save(name)) {
                dev.features.visuals.world.Sounds.alert(dev.game.ClientSounds.Sound.CONFIG_SAVE);
                notifier.notify(Lang.format("Saved %s", name), false);
            }
            else notifier.notify(Lang.format("Could not save %s", name), true);
        } else if (configs.load(name)) {
            dev.features.visuals.world.Sounds.alert(dev.game.ClientSounds.Sound.CONFIG_LOAD);
            notifier.notify(Lang.format("Loaded %s", name), false);
        } else {
            notifier.notify(Lang.format("Could not load %s, see the log", name), true);
        }

        refresh();
    }

    private void toggleBinding(String name) {
        String server = ConfigManager.currentServer();
        if (server == null) {
            notifier.notify(Lang.format("Join a server to bind %s to it", name), true);
            return;
        }

        boundPops.computeIfAbsent(name, n -> new Spring(0)).kick(8);
        if (name.equals(configs.boundConfig(server))) {
            configs.bindServer(server, null);
            notifier.notify(Lang.format("%s no longer loads %s", server, name), false);
        } else {
            configs.bindServer(server, name);
            notifier.notify(Lang.format("%s now loads on %s", name, server), false);
        }
    }

    private final Map<String, Object> historyOwners = new HashMap<>();

    private Object historyOwner(String name) {
        return historyOwners.computeIfAbsent(name, n -> new Object());
    }

    private void openHistory(String name, float anchorX, float anchorY) {
        List<ConfigManager.Snapshot> history = configs.history(name);
        List<MenuPopover.Item> items = new java.util.ArrayList<>();
        long now = System.currentTimeMillis();
        for (ConfigManager.Snapshot snapshot : history) {
            items.add(MenuPopover.Item.of(when(snapshot.time(), now), () -> {
                if (configs.restore(name, snapshot)) notifier.notify(Lang.format("Restored %s from %s", name, ago(snapshot.time(), System.currentTimeMillis())), false);
                else notifier.notify(Lang.format("Could not restore %s", name), true);
                refresh();
            }).detail(ago(snapshot.time(), now)).confirm(Lang.tr("Click again to restore")));
        }
        popovers.toggle(new MenuPopover(historyOwner(name), Lang.format("History of %s", name), items, anchorX, anchorY, Lang.tr("No saves yet, they show up here")));
    }

    private static String when(long time, long now) {
        java.time.ZoneId zone = java.time.ZoneId.systemDefault();
        java.time.LocalDateTime at = java.time.LocalDateTime.ofInstant(java.time.Instant.ofEpochMilli(time), zone);
        java.time.LocalDate today = java.time.LocalDate.ofInstant(java.time.Instant.ofEpochMilli(now), zone);
        String clock = at.format(java.time.format.DateTimeFormatter.ofPattern("HH:mm"));
        if (at.toLocalDate().equals(today)) return Lang.format("Today %s", clock);
        if (at.toLocalDate().equals(today.minusDays(1))) return Lang.format("Yesterday %s", clock);
        java.util.Locale locale = Lang.russian() ? java.util.Locale.forLanguageTag("ru") : java.util.Locale.ENGLISH;
        return at.format(java.time.format.DateTimeFormatter.ofPattern("d MMM", locale)) + " " + clock;
    }

    static String ago(long time, long now) {
        long seconds = Math.max(0, (now - time) / 1000);
        if (seconds < 60) return Lang.tr("just now");
        long minutes = seconds / 60;
        if (minutes < 60) return Lang.format("%d min ago", minutes);
        long hours = minutes / 60;
        if (hours < 24) return Lang.format("%d h ago", hours);
        long days = hours / 24;
        return days == 1 ? Lang.tr("1 day ago") : Lang.format("%d days ago", days);
    }

    private void create() {
        String name = ConfigManager.sanitize(nameField.text);
        if (name.isEmpty()) {
            nameField.focused = true;
            notifier.notify(Lang.tr("Type a name for the config first"), true);
            return;
        }

        boolean existed = configs.exists(name);
        if (configs.save(name)) {
            dev.features.visuals.world.Sounds.alert(dev.game.ClientSounds.Sound.CONFIG_SAVE);
            notifier.notify(Lang.format(existed ? "Overwrote %s" : "Created %s", name), false);
            nameField.text = "";
            nameField.focused = false;
        } else {
            notifier.notify(Lang.format("Could not save %s", name), true);
        }

        refresh();
    }

    private void openFolder() {
        try {
            Files.createDirectories(configs.directory());
            Blaze3D.openPath(configs.directory());
        } catch (IOException e) {
            notifier.notify(Lang.tr("Could not open the config folder"), true);
        }
    }

    private void refresh() {
        List<String> before = names;
        names = configs.list();
        listedAt = System.currentTimeMillis();
        for (String name : before) {
            if (names.contains(name)) continue;
            Animation slot = glide.remove(name);
            if (slot != null) leaving.put(name, new Leaving(slot.get()));
            appear.remove(name);
            activeShown.remove(name);
            deleteShown.remove(name);
        }
        for (String name : names) leaving.remove(name);
    }

    void mouseReleased(float mouseX, float mouseY, int button) {
    }

    void clickedAnywhere(float mouseX, float mouseY) {
        if (!nameField.isOver(mouseX, mouseY)) nameField.focused = false;
    }

    boolean keyPressed(int key, boolean control) {
        if (nameField.focused && (key == InputConstants.KEY_RETURN || key == InputConstants.KEY_NUMPADENTER)) {
            create();
            return true;
        }

        return nameField.keyPressed(key, control);
    }

    boolean charTyped(int codepoint) {
        return nameField.charTyped(codepoint);
    }

    boolean isCapturingKeys() {
        return nameField.focused;
    }

    float[] fieldBounds() {
        return nameField.bounds();
    }

    float @Nullable [] rowBounds(String name) {
        Float top = rowPositions.get(name);
        return top == null ? null : new float[] { x + 6, top, width - 12, ROW_HEIGHT };
    }

    float deleteX() {
        return x + width - 20;
    }
}























package dev.ui.clickgui;

import dev.ui.kit.GuiContext;
import dev.ui.kit.Icons;
import dev.ui.kit.Lang;
import dev.ui.kit.Particles;
import dev.ui.kit.Theme;
import dev.ui.kit.Animation;
import dev.ui.kit.Spring;
import dev.ui.kit.TextSwap;
import com.mojang.blaze3d.systems.RenderSystem;
import com.mojang.renderpearl.api.textures.FilterMode;
import com.mojang.renderpearl.api.textures.GpuTextureView;
import dev.features.characters.cosmetic.Cosmetic;
import dev.features.characters.cosmetic.Cosmetics;
import dev.features.characters.CharacterPack;
import dev.features.characters.Characters;
import dev.lib.Color;
import dev.gfx.world.PlayerPreview;
import dev.gfx.canvas.Renderer2D;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Set;

final class CosmeticsPage {
    private static final String CHARACTERS = "character";
    private static final String[] FILTERS = { "All", "Characters", "Capes", "Wings", "Body", "Pets", "Hats", "Rides" };
    private static final String[] FILTER_TYPES = { "", CHARACTERS, "cape", "wings", "bodywear", "pet", "hat", "mount" };
    private static final float PREVIEW_WIDTH = 214;
    private static final float GAP = 12;
    private static final float CHIP_HEIGHT = 22;
    private static final float CARD_HEIGHT = 112;
    private static final int COLUMNS = 3;
    private static final float LAYER_CHIP = 18;
    private static final float LAYER_GAP = 4;
    private static final float LAYER_TITLE = 16;

    private int filter;
    private final Animation[] filterHovers = new Animation[FILTERS.length];
    private final Animation[] filterPicked = new Animation[FILTERS.length];
    private final TextSwap wornText = new TextSwap();
    private final TextSwap hintText = new TextSwap();
    private final Spring wornPop = new Spring(0);
    private int lastWorn = -1;
    private final Spring filterSlide = new Spring(0);
    private final Spring filterWidth = new Spring(0);
    private final Map<String, Animation> cardHovers = new HashMap<>();
    private final Map<String, Animation> cardOn = new HashMap<>();
    private final Map<String, Spring> cardPops = new HashMap<>();
    private final Animation scroll = new Animation(0);
    private float scrollTarget;
    private float contentHeight;
    private float viewHeight;
    private float filterChange = 10;

    private float yaw = -22;
    private float yawSpeed;
    private boolean dragging;
    private float dragLastX;

    private float gridX, gridY, gridWidth;
    private float previewX, previewY, previewHeight;
    private final float[][] filterBounds = new float[FILTERS.length][4];
    private final Map<String, Animation> layerShown = new HashMap<>();
    private final Map<String, Animation> layerHovers = new HashMap<>();
    private final Map<String, Spring> layerPops = new HashMap<>();
    private final List<float[]> layerBounds = new ArrayList<>();
    private final List<String> layerNames = new ArrayList<>();
    private final List<float[]> pieceBounds = new ArrayList<>();
    private final List<String> pieceNames = new ArrayList<>();
    private final Map<String, Animation> layerFocus = new HashMap<>();
    private @org.jspecify.annotations.Nullable String layerCharacter;
    private @org.jspecify.annotations.Nullable String focusedLayer;

    CosmeticsPage() {
        for (int i = 0; i < FILTERS.length; i++) {
            filterHovers[i] = new Animation(0);
            filterPicked[i] = new Animation(i == 0 ? 1 : 0);
        }
    }

    private String query = "";
    private final Map<String, Animation> progressAnimations = new HashMap<>();

    private boolean charactersShown() {
        return CHARACTERS.equals(FILTER_TYPES[filter]);
    }

    private List<Characters.Entry> shownCharacters() {
        String[] words = query.isBlank() ? new String[0] : query.toLowerCase(Locale.ROOT).trim().split("\\s+");
        List<Characters.Entry> list = new ArrayList<>();
        for (Characters.Entry entry : Characters.entries()) {
            String text = (entry.name() + " " + entry.id() + " character " + Lang.tr("Character")).toLowerCase(Locale.ROOT);
            boolean match = true;
            for (String word : words) {
                if (!text.contains(word)) {
                    match = false;
                    break;
                }
            }
            if (match) list.add(entry);
        }
        return list;
    }

    private int shownCount() {
        return grid().size();
    }

    private List<Object> grid() {
        List<Cosmetic> all = Cosmetics.all();
        List<Characters.Entry> characters = Characters.entries();
        if (gridCache != null && gridFilter == filter && gridQuery.equals(query) && gridAll == all && gridCharacters == characters) return gridCache;
        List<Object> list = new ArrayList<>();
        if (!charactersShown()) list.addAll(shown());
        if (charactersShown() || FILTER_TYPES[filter].isEmpty()) list.addAll(shownCharacters());
        gridCache = list;
        gridFilter = filter;
        gridQuery = query;
        gridAll = all;
        gridCharacters = characters;
        return list;
    }

    private @org.jspecify.annotations.Nullable List<Object> gridCache;
    private int gridFilter = -1;
    private String gridQuery = "";
    private @org.jspecify.annotations.Nullable List<Cosmetic> gridAll;
    private @org.jspecify.annotations.Nullable List<Characters.Entry> gridCharacters;

    private List<Cosmetic> shown() {
        String type = FILTER_TYPES[filter];
        String[] words = query.isBlank() ? new String[0] : query.toLowerCase(Locale.ROOT).trim().split("\\s+");
        List<Cosmetic> list = new ArrayList<>();
        for (Cosmetic cosmetic : Cosmetics.all()) {
            if (!type.isEmpty() && !type.equals(cosmetic.type())) continue;
            String text = (cosmetic.name() + " " + cosmetic.type() + " " + typeName(cosmetic.type()) + " " + Lang.tr(typeName(cosmetic.type()))).toLowerCase(Locale.ROOT);
            boolean match = true;
            for (String word : words) {
                if (!text.contains(word)) {
                    match = false;
                    break;
                }
            }
            if (match) list.add(cosmetic);
        }
        return list;
    }

    String subtitle(String search) {
        int worn = Cosmetics.equippedCount();
        if (!search.isBlank()) {
            setQuery(search);
            int found = shownCount();
            return Lang.format("%d found · %d worn", found, worn);
        }
        if (charactersShown()) {
            if (Characters.localOnly()) return Lang.format("%d characters · from the folder", Characters.entries().size());
            int downloaded = Characters.downloaded().size();
            return Lang.format("%d characters · %d downloaded", Characters.entries().size(), downloaded);
        }
        return Lang.format("%d cosmetics · %d worn", Cosmetics.all().size(), worn);
    }

    private void setQuery(String search) {
        if (search.equals(query)) return;
        query = search;
        scrollTarget = 0;
        filterChange = 0;
    }

    void render(GuiContext context, float x, float top, float width, float bottom, float appear, String search) {
        setQuery(search);
        Renderer2D r = context.renderer;
        float eased = Animation.easeOutBack(appear);
        r.push();
        r.translate(0, (1 - eased) * 18);
        r.pushAlpha(Animation.clamp01(appear * 1.6f));

        previewX = x;
        previewY = top;
        previewHeight = bottom - top - 18;
        renderPreview(context, x, top, PREVIEW_WIDTH, previewHeight);

        float rightX = x + PREVIEW_WIDTH + GAP;
        float rightWidth = width - PREVIEW_WIDTH - GAP;
        renderFilters(context, rightX, top, rightWidth);

        gridX = rightX;
        gridY = top + CHIP_HEIGHT + 12;
        gridWidth = rightWidth;
        viewHeight = bottom - gridY;
        renderGrid(context, appear);

        r.popAlpha();
        r.pop();
    }

    private void renderPreview(GuiContext context, float x, float y, float width, float height) {
        Renderer2D r = context.renderer;
        r.rect(x, y, width, height, 10, Theme.CARD);

        if (dragging) {
            float dx = context.mouseX - dragLastX;
            dragLastX = context.mouseX;
            yaw += dx * 1.4f;
            yawSpeed = context.delta > 0 ? dx * 1.4f / context.delta : 0;
        } else {
            yawSpeed += (14 - yawSpeed) * Math.min(1, context.delta * 1.5f);
            yaw += yawSpeed * context.delta;
        }

        CharacterPack pack = Characters.worn();
        List<String> layers = layers(pack);
        if (focusedLayer != null && !layers.contains(focusedLayer)) focusedLayer = null;
        List<String> pieces = focusedPieces(pack);
        float layersHeight = layers.isEmpty() ? 0 : chipsHeight(layers.size(), width) + 8;
        if (!pieces.isEmpty()) layersHeight += chipsHeight(pieces.size(), width) + 6;
        int texWidth = Math.round(width);
        int texHeight = Math.round(height - 50 - layersHeight);
        float size = Math.min(texHeight / 3.1f, width / 1.9f);
        if (Cosmetics.wornMount() != null) size = Math.min(size, width / 2.5f);

        float floorY = y + 6 + texHeight / 2f + 0.9f * size;
        r.shadow(x + width / 2 - size * 0.45f, floorY - 3, size * 0.9f, 6, 3, 12, 0x66000000);
        PlayerPreview.request(texWidth, texHeight, size, yaw, 0);
        GpuTextureView view = PlayerPreview.view();
        if (view != null) {
            var sampler = RenderSystem.getSamplerCache().getClampToEdge(FilterMode.NEAREST);
            r.texture(view, sampler, x, y + 6, texWidth, texHeight, 0, 1, 1, 0, 0, 0xFFFFFFFF);
        } else {
            String hint = Lang.tr("Join a world to see your player");
            r.centeredText(Theme.REGULAR, hint, x + width / 2, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, y + height / 2 - 20), Theme.DESCRIPTION_SIZE, Theme.MUTED);
        }

        float rowY = y + height - 40;
        layerBounds.clear();
        layerNames.clear();
        pieceBounds.clear();
        pieceNames.clear();
        layerCharacter = pack == null || layers.isEmpty() ? null : pack.id();
        if (layerCharacter != null) renderLayers(context, layerCharacter, layers, pieces, x, rowY - layersHeight, width);
        int count = Cosmetics.equippedCount();
        if (count != lastWorn) {
            if (lastWorn >= 0) {
                wornPop.kick(count > lastWorn ? 6 : -4);
                if (count < lastWorn) wornText.backwards();
            }
            lastWorn = count;
        }
        String worn = count == 0 ? Lang.tr("Nothing worn") : Lang.format("%d worn", count);
        float bump = context.spring(wornPop, 0, 520, 14);
        float wornY = rowY + 8;
        r.push();
        float wornScale = 1 + bump * 0.25f;
        r.translate(x + width / 2, wornY);
        r.scale(wornScale, wornScale);
        r.translate(-(x + width / 2), -wornY);
        wornText.draw(r, Theme.MEDIUM, worn, x + width / 2, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, wornY), Theme.LABEL_SIZE, Theme.TEXT, 0.5f, context.delta);
        r.pop();
        String hint = Lang.tr(dragging ? "Turning" : "Drag to turn");
        hintText.draw(r, Theme.REGULAR, hint, x + width / 2, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, rowY + 23), Theme.HINT_SIZE, Theme.MUTED, 0.5f, context.delta);
    }

    private static List<String> layers(@org.jspecify.annotations.Nullable CharacterPack pack) {
        if (pack == null || pack.pieces.size() < 2) return List.of();
        List<String> layers = new ArrayList<>();
        for (CharacterPack.Chunk chunk : pack.chunks) layers.add(chunk.texture());
        return layers;
    }

    private List<String> focusedPieces(@org.jspecify.annotations.Nullable CharacterPack pack) {
        if (pack == null || focusedLayer == null) return List.of();
        for (int c = 0; c < pack.chunks.size(); c++) {
            if (!pack.chunks.get(c).texture().equals(focusedLayer) || pack.piecesOf(c) < 2) continue;
            List<String> keys = new ArrayList<>();
            for (int i = pack.chunkPieces[c]; i < pack.chunkPieces[c + 1]; i++) keys.add(pack.pieces.get(i).key());
            return keys;
        }
        return List.of();
    }

    private static int chipsPerRow(float width) {
        return Math.max(1, (int) ((width - 20 + LAYER_GAP) / (LAYER_CHIP + LAYER_GAP)));
    }

    private static float chipsHeight(int count, float width) {
        int rows = (count + chipsPerRow(width) - 1) / chipsPerRow(width);
        return LAYER_TITLE + rows * (LAYER_CHIP + LAYER_GAP) - LAYER_GAP;
    }

    private void renderLayers(GuiContext context, String character, List<String> layers, List<String> pieces, float x, float y, float width) {
        Set<String> hidden = Cosmetics.hiddenLayers(character);
        int hiddenLayers = 0;
        for (String layer : layers) if (hidden.contains(layer)) hiddenLayers++;
        String title = hiddenLayers == 0 ? Lang.tr("Layers") : Lang.format("Layers · %d hidden", hiddenLayers);
        String tip = Lang.tr("Click to hide or show it and see its parts, right click to show only this layer");
        float bottom = renderChips(context, title, "Layer %d", tip, layers, hidden, x, y, width, layerBounds, layerNames);
        if (pieces.isEmpty()) return;
        String piecesTitle = Lang.format("Parts of layer %d", layers.indexOf(focusedLayer) + 1);
        String pieceTip = Lang.tr("Click to hide or show it, right click to show only this part");
        renderChips(context, piecesTitle, "Part %d", pieceTip, pieces, hidden, x, bottom + 6, width, pieceBounds, pieceNames);
    }

    private float renderChips(GuiContext context, String title, String name, String tip, List<String> keys, Set<String> hidden,
                              float x, float y, float width, List<float[]> bounds, List<String> names) {
        Renderer2D r = context.renderer;
        r.text(Theme.MEDIUM, title, x + 10, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, y + 5), Theme.HINT_SIZE, Theme.MUTED);
        int perRow = chipsPerRow(width);
        float rowWidth = Math.min(perRow, keys.size()) * (LAYER_CHIP + LAYER_GAP) - LAYER_GAP;
        float startX = x + (width - rowWidth) / 2;
        float bottom = y;
        for (int i = 0; i < keys.size(); i++) {
            String key = keys.get(i);
            float chipX = startX + (i % perRow) * (LAYER_CHIP + LAYER_GAP);
            float chipY = y + LAYER_TITLE + (i / perRow) * (LAYER_CHIP + LAYER_GAP);
            bottom = chipY + LAYER_CHIP;
            bounds.add(new float[] { chipX, chipY, LAYER_CHIP, LAYER_CHIP });
            names.add(key);
            boolean hovered = context.isHovered(chipX, chipY, LAYER_CHIP, LAYER_CHIP);
            float hover = context.animate(layerHovers.computeIfAbsent(key, k -> new Animation(0)), hovered ? 1 : 0, 1.4f);
            float shown = context.animate(layerShown.computeIfAbsent(key, k -> new Animation(1)), hidden.contains(key) ? 0 : 1, 1.3f);
            float focus = context.animate(layerFocus.computeIfAbsent(key, k -> new Animation(0)), key.equals(focusedLayer) ? 1 : 0, 1.3f);
            float pop = context.spring(layerPops.computeIfAbsent(key, k -> new Spring(0)), 0, 520, 14);
            float scale = 1 + pop * 0.3f + hover * 0.08f;
            float centerX = chipX + LAYER_CHIP / 2;
            float centerY = chipY + LAYER_CHIP / 2;
            r.push();
            r.translate(centerX, centerY);
            r.scale(scale, scale);
            r.translate(-centerX, -centerY);
            int off = Color.multiplyAlpha(0x14FFFFFF, 1 + hover);
            r.rect(chipX, chipY, LAYER_CHIP, LAYER_CHIP, 5, Color.lerp(off, Color.multiplyAlpha(context.theme.accent, 0.85f), shown));
            if (focus > 0.01f) r.outline(chipX - 2, chipY - 2, LAYER_CHIP + 4, LAYER_CHIP + 4, 7, 1.2f, Color.multiplyAlpha(context.theme.accent, focus));
            int textColor = Color.lerp(Color.lerp(Theme.MUTED, Theme.LABEL, hover), Theme.TEXT, shown);
            r.centeredText(Theme.MEDIUM, Integer.toString(i + 1), centerX, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, centerY), Theme.HINT_SIZE, textColor);
            if (shown < 0.99f) {
                float slash = (1 - shown) * (LAYER_CHIP - 8);
                r.line(chipX + 4, chipY + 4, chipX + 4 + slash, chipY + 4 + slash, 1.5f, Color.multiplyAlpha(Theme.MUTED, 1 - shown));
            }
            r.pop();
            if (hovered) context.tooltip(Lang.format(name, i + 1), tip);
        }
        return bottom;
    }

    private boolean clickLayer(float mx, float my, int button) {
        String character = layerCharacter;
        if (character == null) return false;
        int layer = hit(layerBounds, mx, my);
        if (layer >= 0) {
            focusedLayer = layerNames.get(layer);
            toggle(character, focusedLayer, layerNames, button);
            return true;
        }
        int piece = hit(pieceBounds, mx, my);
        if (piece < 0) return false;
        toggle(character, pieceNames.get(piece), pieceNames, button);
        return true;
    }

    private static int hit(List<float[]> bounds, float mx, float my) {
        for (int i = 0; i < bounds.size(); i++) {
            float[] b = bounds.get(i);
            if (mx >= b[0] && mx < b[0] + b[2] && my >= b[1] && my < b[1] + b[3]) return i;
        }
        return -1;
    }

    private void toggle(String character, String key, List<String> group, int button) {
        Set<String> hidden = new HashSet<>(Cosmetics.hiddenLayers(character));
        if (button == 1) {
            Set<String> others = new HashSet<>(group);
            others.remove(key);
            if (!hidden.contains(key) && hidden.containsAll(others)) hidden.removeAll(others);
            else {
                hidden.addAll(others);
                hidden.remove(key);
            }
        } else if (!hidden.remove(key)) {
            hidden.add(key);
        }
        Cosmetics.setHiddenLayers(character, hidden);
        layerPops.computeIfAbsent(key, k -> new Spring(0)).kick(button == 1 ? 10 : 6);
    }

    private void renderFilters(GuiContext context, float x, float y, float width) {
        Renderer2D r = context.renderer;
        float chipX = x;
        float targetX = 0;
        float targetWidth = 0;
        float labels = 0;
        for (String filterName : FILTERS) labels += Theme.MEDIUM.width(Lang.tr(filterName), Theme.LABEL_SIZE);
        float padding = Math.clamp((width - labels - 6 * (FILTERS.length - 1)) / FILTERS.length, 8, 20);
        for (int i = 0; i < FILTERS.length; i++) {
            float chipWidth = Theme.MEDIUM.width(Lang.tr(FILTERS[i]), Theme.LABEL_SIZE) + padding;
            filterBounds[i] = new float[] { chipX, y, chipWidth, CHIP_HEIGHT };
            if (i == filter) {
                targetX = chipX;
                targetWidth = chipWidth;
            }
            chipX += chipWidth + 6;
        }
        if (filterWidth.get() == 0) {
            filterSlide.set(targetX);
            filterWidth.set(targetWidth);
        }
        float slideX = context.spring(filterSlide, targetX, 260, 22);
        float slideWidth = context.spring(filterWidth, targetWidth, 260, 22);
        r.rect(slideX, y, slideWidth, CHIP_HEIGHT, CHIP_HEIGHT / 2, Color.multiplyAlpha(context.theme.accent, 0.22f));

        for (int i = 0; i < FILTERS.length; i++) {
            float[] b = filterBounds[i];
            boolean hovered = context.isHovered(b[0], b[1], b[2], b[3]);
            float hover = context.animate(filterHovers[i], hovered ? 1 : 0, 1.3f);
            float picked = context.animate(filterPicked[i], i == filter ? 1 : 0, 1.3f);
            if (hover * (1 - picked) > 0.01f) r.rect(b[0], b[1], b[2], b[3], CHIP_HEIGHT / 2, Color.multiplyAlpha(0x10FFFFFF, hover * (1 - picked)));
            int color = Color.lerp(Color.lerp(Theme.MUTED, Theme.LABEL, hover), Theme.TEXT, picked);
            r.text(Theme.MEDIUM, Lang.tr(FILTERS[i]), b[0] + 10, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + CHIP_HEIGHT / 2), Theme.LABEL_SIZE, color);
        }
    }

    private void renderGrid(GuiContext context, float appear) {
        Renderer2D r = context.renderer;
        boolean characters = charactersShown();
        List<Object> items = grid();
        int count = items.size();
        float cardWidth = (gridWidth - (COLUMNS - 1) * 8) / COLUMNS;
        int rows = (count + COLUMNS - 1) / COLUMNS;
        contentHeight = rows * CARD_HEIGHT + Math.max(0, rows - 1) * 8 + 16;
        scrollTarget = Math.clamp(scrollTarget, 0, Math.max(0, contentHeight - viewHeight));
        float scrolled = context.animate(scroll, scrollTarget, 1.1f);
        filterChange += context.delta;

        boolean hoverAllowed = context.hoverAllowed;
        context.hoverAllowed = hoverAllowed && context.mouseY >= gridY && context.mouseY < gridY + viewHeight;
        r.pushClip(gridX - 4, gridY - 4, gridWidth + 8, viewHeight + 4);
        for (int i = 0; i < count; i++) {
            float cardX = gridX + (i % COLUMNS) * (cardWidth + 8);
            float cardY = gridY + (i / COLUMNS) * (CARD_HEIGHT + 8) - scrolled;
            if (cardY > gridY + viewHeight || cardY + CARD_HEIGHT < gridY) continue;
            float cardAppear = Animation.stagger(Math.min(appear, filterChange * 1.4f), Math.min(i, 12) * 0.03f, 0.45f);
            if (items.get(i) instanceof Characters.Entry entry) renderCharacterCard(context, entry, cardX, cardY, cardWidth, cardAppear);
            else renderCard(context, (Cosmetic) items.get(i), cardX, cardY, cardWidth, cardAppear);
        }
        r.popClip();
        context.hoverAllowed = hoverAllowed;

        if (count == 0) {
            float fade = Animation.clamp01(filterChange * 3);
            r.pushAlpha(fade);
            float cx = gridX + gridWidth / 2;
            float cy = gridY + viewHeight * 0.36f + (1 - fade) * 6;
            String title = Lang.tr("Nothing found");
            String hint = query.isBlank() ? Lang.tr("No cosmetics of this kind") : Lang.format("No cosmetic matches \"%s\"", query.trim());
            if (characters && query.isBlank()) {
                Characters.ListState state = Characters.listState();
                if (state == Characters.ListState.OFFLINE) {
                    title = Lang.tr("No connection");
                    hint = Lang.tr("The character server can not be reached. Put a pack into alive/characters to wear it without it");
                } else {
                    title = Lang.tr("Loading characters");
                    hint = Lang.tr("Getting the list from the server");
                }
            }
            r.centeredText(Theme.MEDIUM, title, cx, Theme.textY(Theme.MEDIUM, Theme.NAME_SIZE, cy), Theme.NAME_SIZE, Theme.LABEL);
            r.centeredText(Theme.REGULAR, Theme.REGULAR.trim(hint, Theme.DESCRIPTION_SIZE, gridWidth - 16), cx, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, cy + 16), Theme.DESCRIPTION_SIZE, Theme.MUTED);
            r.popAlpha();
        }

        float overflow = contentHeight - viewHeight;
        if (overflow > 1) {
            float trackHeight = viewHeight - 10;
            float thumbHeight = Math.max(24, trackHeight * viewHeight / contentHeight);
            float thumbY = gridY + (trackHeight - thumbHeight) * (scrolled / overflow);
            r.rect(gridX + gridWidth + 5, thumbY, 2.5f, thumbHeight, 1.25f, 0x33FFFFFF);
        }
    }

    private void renderCard(GuiContext context, Cosmetic cosmetic, float x, float y, float width, float appear) {
        Renderer2D r = context.renderer;
        boolean hovered = context.isHovered(x, y, width, CARD_HEIGHT);
        boolean worn = Cosmetics.isEquipped(cosmetic);
        float hover = context.animate(cardHovers.computeIfAbsent(cosmetic.id(), k -> new Animation(0)), hovered ? 1 : 0, 1.3f);
        float on = context.animate(cardOn.computeIfAbsent(cosmetic.id(), k -> new Animation(worn ? 1 : 0)), worn ? 1 : 0, 1.2f);
        float pop = context.spring(cardPops.computeIfAbsent(cosmetic.id(), k -> new Spring(0)), 0, 420, 14);
        float[] chip = Cosmetics.isCompanion(cosmetic) ? placeChip(x, y, width) : null;
        boolean overChip = chip != null && context.isHovered(chip[0], chip[1], chip[2], chip[3]);
        if (overChip) {
            context.tooltip(Lang.tr(Cosmetics.petOnShoulder() ? "On the shoulder" : "Walks behind"),
                Lang.tr("Click to switch: walks after you on the ground like the Claude module, or sits on the shoulder"));
        } else if (hovered) {
            context.tooltip(cosmetic.name(), Lang.tr(worn ? "Click to take it off" : "Click to put it on"));
        }

        float eased = Animation.easeOutBack(appear);
        r.push();
        float scale = (0.94f + 0.06f * eased) * (1 + pop * 0.04f) * (1 + hover * 0.015f);
        r.translate(x + width / 2, y + CARD_HEIGHT / 2 + (1 - eased) * 10);
        r.scale(scale, scale);
        r.translate(-(x + width / 2), -(y + CARD_HEIGHT / 2));
        r.pushAlpha(Animation.clamp01(appear * 1.8f));

        int accent = context.theme.accent;
        r.rect(x, y, width, CARD_HEIGHT, 10, Color.lerp(Theme.CARD, 0x12FFFFFF, hover));

        float picX = x + 8;
        float picY = y + 8;
        float picWidth = width - 16;
        float picHeight = 64;
        r.rect(picX, picY, picWidth, picHeight, 7, 0x0DFFFFFF);
        renderPicture(r, cosmetic, picX, picY, picWidth, picHeight);

        String name = Theme.MEDIUM.trim(cosmetic.name(), Theme.LABEL_SIZE, width - 16);
        r.text(Theme.MEDIUM, name, x + 8, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + 84), Theme.LABEL_SIZE, Theme.TEXT);
        r.text(Theme.REGULAR, Lang.tr(typeName(cosmetic.type())), x + 8, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, y + 99), Theme.HINT_SIZE, Theme.MUTED);

        if (chip != null) {
            String label = chipLabel();
            float chipHover = overChip ? 1 : 0;
            r.rect(chip[0], chip[1], chip[2], chip[3], chip[3] / 2, Color.lerp(0x14FFFFFF, Color.multiplyAlpha(accent, 0.35f), Math.max(on * 0.6f, chipHover)));
            r.text(Theme.MEDIUM, label, chip[0] + 7, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, chip[1] + chip[3] / 2), Theme.HINT_SIZE,
                Color.lerp(Theme.MUTED, Theme.TEXT, Math.max(on, chipHover)));
        }

        float badgeX = x + width - 15;
        float badgeY = y + 98;
        r.circle(badgeX, badgeY, 6.5f, Color.lerp(Color.multiplyAlpha(0x1AFFFFFF, 0.6f + hover * 0.4f), accent, on));
        if (on > 0.01f) Icons.check(r, badgeX, badgeY, 10, on, context.theme.onAccent());

        r.popAlpha();
        r.pop();
    }

    private static String chipLabel() {
        return Lang.tr(Cosmetics.petOnShoulder() ? "Shoulder" : "Behind");
    }

    private static float[] placeChip(float cardX, float cardY, float cardWidth) {
        float w = Theme.MEDIUM.width(chipLabel(), Theme.HINT_SIZE) + 14;
        float h = 14;
        return new float[] { cardX + cardWidth - 26 - w, cardY + 98 - h / 2, w, h };
    }

    private static void renderPicture(Renderer2D r, Cosmetic cosmetic, float x, float y, float width, float height) {
        if (cosmetic.remote()) {
            net.minecraft.resources.Identifier icon = cosmetic.iconTexture();
            float side = height - 4;
            if (icon != null) r.texture(icon, x + (width - side) / 2, y + 2, side, side, 0, 0, 1, 1, 0, 0xFFFFFFFF, true);
            else r.circle(x + width / 2, y + height / 2, 3, 0x33FFFFFF);
            return;
        }
        if (cosmetic.isCape()) {
            float u0, v0, u1, v1;
            if (cosmetic.frames() > 1) {
                u0 = 1 / 22f;
                u1 = 11 / 22f;
                v0 = 1 / 17f / cosmetic.frames();
                v1 = 17 / 17f / cosmetic.frames();
            } else {
                u0 = 1 / 64f;
                u1 = 11 / 64f;
                v0 = 1 / 32f;
                v1 = 17 / 32f;
            }
            float h = height - 8;
            float w = h * 10 / 16;
            r.texture(cosmetic.texture(), x + (width - w) / 2, y + 4, w, h, u0, v0, u1, v1, 2, 0xFFFFFFFF, false);
            return;
        }
        if (cosmetic.icon()) {
            float side = height - 4;
            r.texture(cosmetic.iconTexture(), x + (width - side) / 2, y + 2, side, side, 0, 0, 1, 1, 0, 0xFFFFFFFF, true);
            return;
        }
        float v1 = 1f / Math.max(1, cosmetic.frames());
        float side = height - 10;
        r.texture(cosmetic.texture(), x + (width - side) / 2, y + 5, side, side, 0, 0, 1, v1, 0, 0xFFFFFFFF, false);
    }

    private static String typeName(String type) {
        return switch (type) {
            case "cape" -> "Cape";
            case "wings" -> "Wings";
            case "bodywear" -> "Body";
            case "pet" -> "Pet";
            case "hat" -> "Hat";
            case "mount" -> "Ride";
            case CHARACTERS -> "Character";
            default -> type;
        };
    }

    private static String size(long bytes) {
        if (bytes <= 0) return "";
        return String.format(Locale.ROOT, "%.1f MB", Math.max(0.1, bytes / 1048576.0));
    }

    private static float[] characterChip(Characters.Entry entry, float cardX, float cardY, float cardWidth) {
        String label = Lang.tr(characterAction(entry));
        float w = Theme.MEDIUM.width(label, Theme.HINT_SIZE) + 14;
        float h = 14;
        return new float[] { cardX + cardWidth - 26 - w, cardY + 98 - h / 2, w, h };
    }

    private static String characterAction(Characters.Entry entry) {
        Characters.Download download = Characters.download(entry.id());
        if (download != null && download.error == null) return "Cancel";
        if (!Characters.isDownloaded(entry.id())) return "Download";
        if (Characters.hasUpdate(entry)) return "Update";
        return "Delete";
    }

    private void renderCharacterCard(GuiContext context, Characters.Entry entry, float x, float y, float width, float appear) {
        Renderer2D r = context.renderer;
        String key = "character:" + entry.id();
        boolean hovered = context.isHovered(x, y, width, CARD_HEIGHT);
        boolean downloaded = Characters.isDownloaded(entry.id());
        Characters.Download download = Characters.download(entry.id());
        boolean loading = download != null && download.error == null;
        boolean worn = entry.id().equals(Cosmetics.character());
        float hover = context.animate(cardHovers.computeIfAbsent(key, k -> new Animation(0)), hovered ? 1 : 0, 1.3f);
        float on = context.animate(cardOn.computeIfAbsent(key, k -> new Animation(worn ? 1 : 0)), worn ? 1 : 0, 1.2f);
        float pop = context.spring(cardPops.computeIfAbsent(key, k -> new Spring(0)), 0, 420, 14);
        float[] chip = characterChip(entry, x, y, width);
        boolean overChip = context.isHovered(chip[0], chip[1], chip[2], chip[3]);
        String action = characterAction(entry);
        if (overChip) {
            context.tooltip(Lang.tr(action), Lang.tr(switch (action) {
                case "Cancel" -> "Stop the download";
                case "Download" -> "Click to download and put it on";
                case "Update" -> "A newer version is on the server, download it again";
                default -> "Remove it from this computer, it can be downloaded again any time";
            }));
        } else if (hovered) {
            String hint = loading ? "Downloading, it is put on when done" : !downloaded ? "Click to download and put it on"
                : worn ? "Click to take it off" : "Click to put it on";
            context.tooltip(entry.name(), Lang.tr(hint));
        }

        float eased = Animation.easeOutBack(appear);
        r.push();
        float scale = (0.94f + 0.06f * eased) * (1 + pop * 0.04f) * (1 + hover * 0.015f);
        r.translate(x + width / 2, y + CARD_HEIGHT / 2 + (1 - eased) * 10);
        r.scale(scale, scale);
        r.translate(-(x + width / 2), -(y + CARD_HEIGHT / 2));
        r.pushAlpha(Animation.clamp01(appear * 1.8f));

        int accent = context.theme.accent;
        r.rect(x, y, width, CARD_HEIGHT, 10, Color.lerp(Theme.CARD, 0x12FFFFFF, hover));

        float picX = x + 8;
        float picY = y + 8;
        float picWidth = width - 16;
        float picHeight = 64;
        r.rect(picX, picY, picWidth, picHeight, 7, 0x0DFFFFFF);
        net.minecraft.resources.Identifier preview = Characters.preview(entry.id());
        if (preview != null) {
            float side = picHeight - 2;
            int tint = downloaded || loading ? 0xFFFFFFFF : 0xB0FFFFFF;
            r.texture(preview, picX + (picWidth - side) / 2, picY + 1, side, side, 0, 0, 1, 1, 0, tint, true);
        } else {
            float t = (System.nanoTime() % 1_000_000_000L) / 1e9f;
            Icons.arc(r, picX + picWidth / 2, picY + picHeight / 2, 7, t * 360, t * 360 + 260, 2, 0x55FFFFFF);
        }

        if (loading) {
            float target = download.progress();
            float shownProgress = context.animate(progressAnimations.computeIfAbsent(entry.id(), k -> new Animation(0)), target, 2.5f);
            r.rect(picX + 6, picY + picHeight - 8, picWidth - 12, 4, 2, 0x33000000);
            r.rect(picX + 6, picY + picHeight - 8, Math.max(4, (picWidth - 12) * shownProgress), 4, 2, accent);
        } else {
            progressAnimations.remove(entry.id());
        }

        String name = Theme.MEDIUM.trim(entry.name(), Theme.LABEL_SIZE, width - 16);
        r.text(Theme.MEDIUM, name, x + 8, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + 84), Theme.LABEL_SIZE, Theme.TEXT);
        String status;
        int statusColor = Theme.MUTED;
        if (loading) {
            status = Lang.format("Downloading %d%%", Math.round(download.progress() * 100));
            statusColor = Color.lerp(Theme.MUTED, accent, 0.7f);
        } else if (download != null && download.error != null) {
            status = Lang.tr("Download failed");
            statusColor = 0xFFE06C6C;
        } else if (downloaded) {
            status = Characters.hasUpdate(entry) ? Lang.tr("Update available") : Lang.tr("Downloaded");
        } else {
            status = size(entry.size());
        }
        float chipShown = Math.max(hover, downloaded && !loading ? 0 : 1);
        float statusWidth = (chipShown > 0.5f ? chip[0] - x - 12 : width - 34);
        r.text(Theme.REGULAR, Theme.REGULAR.trim(status, Theme.HINT_SIZE, statusWidth), x + 8, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, y + 99), Theme.HINT_SIZE, statusColor);

        if (chipShown > 0.01f) {
            float chipHover = overChip ? 1 : 0;
            boolean danger = action.equals("Delete") || action.equals("Cancel");
            int base = danger ? Color.multiplyAlpha(0xFFE06C6C, 0.25f + 0.35f * chipHover) : Color.lerp(0x14FFFFFF, Color.multiplyAlpha(accent, 0.45f), Math.max(0.3f, chipHover));
            r.pushAlpha(chipShown);
            r.rect(chip[0], chip[1], chip[2], chip[3], chip[3] / 2, base);
            r.text(Theme.MEDIUM, Lang.tr(action), chip[0] + 7, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE, chip[1] + chip[3] / 2), Theme.HINT_SIZE,
                Color.lerp(Theme.LABEL, Theme.TEXT, chipHover));
            r.popAlpha();
        }

        float badgeX = x + width - 15;
        float badgeY = y + 98;
        if (loading) {
            float t = (System.nanoTime() % 1_000_000_000L) / 1e9f;
            Icons.arc(r, badgeX, badgeY, 5, t * 360, t * 360 + 250, 1.6f, accent);
        } else if (!downloaded) {
            int color = Color.lerp(Theme.MUTED, Theme.TEXT, hover);
            r.line(badgeX, badgeY - 4.5f, badgeX, badgeY + 2, 1.4f, color);
            r.line(badgeX - 3, badgeY - 0.5f, badgeX, badgeY + 2.5f, 1.4f, color);
            r.line(badgeX + 3, badgeY - 0.5f, badgeX, badgeY + 2.5f, 1.4f, color);
            r.line(badgeX - 4, badgeY + 5, badgeX + 4, badgeY + 5, 1.4f, color);
        } else {
            r.circle(badgeX, badgeY, 6.5f, Color.lerp(Color.multiplyAlpha(0x1AFFFFFF, 0.6f + hover * 0.4f), accent, on));
            if (on > 0.01f) Icons.check(r, badgeX, badgeY, 10, on, context.theme.onAccent());
        }

        r.popAlpha();
        r.pop();
    }

    private boolean clickCharacter(GuiContext context, Characters.Entry entry, float cardX, float cardY, float cardWidth, float mx, float my) {
        String key = "character:" + entry.id();
        Spring pop = cardPops.computeIfAbsent(key, k -> new Spring(0));
        float[] chip = characterChip(entry, cardX, cardY, cardWidth);
        boolean onChip = mx >= chip[0] && mx < chip[0] + chip[2] && my >= chip[1] && my < chip[1] + chip[3];
        Characters.Download download = Characters.download(entry.id());
        boolean loading = download != null && download.error == null;
        if (onChip) {
            switch (characterAction(entry)) {
                case "Cancel" -> Characters.cancelDownload(entry.id());
                case "Download" -> Characters.toggleWear(entry);
                case "Update" -> Characters.startDownload(entry);
                default -> Characters.delete(entry.id());
            }
            pop.kick(6);
            return true;
        }
        if (loading) {
            pop.kick(4);
            return true;
        }
        boolean downloaded = Characters.isDownloaded(entry.id());
        boolean wear = !entry.id().equals(Cosmetics.character());
        Characters.toggleWear(entry);
        if (!downloaded) {
            pop.kick(8);
            return true;
        }
        pop.kick(10);
        if (wear && context.theme.particles) {
            context.particles.burst(cardX + cardWidth - 15, cardY + 98, 6, Particles.Kind.SPARKLE, context.theme.accent, 50);
        }
        return true;
    }

    float contentHeight() {
        return contentHeight;
    }

    boolean mouseClicked(GuiContext context, float mx, float my, int button) {
        for (int i = 0; i < FILTERS.length; i++) {
            float[] b = filterBounds[i];
            if (mx >= b[0] && mx < b[0] + b[2] && my >= b[1] && my < b[1] + b[3]) {
                if (filter != i) {
                    filter = i;
                    scrollTarget = 0;
                    filterChange = 0;
                }
                return true;
            }
        }

        if (clickLayer(mx, my, button)) return true;
        if (mx >= previewX && mx < previewX + PREVIEW_WIDTH && my >= previewY && my < previewY + previewHeight) {
            dragging = true;
            dragLastX = mx;
            yawSpeed = 0;
            return true;
        }

        if (my < gridY || my >= gridY + viewHeight) return false;
        List<Object> items = grid();
        if (items.isEmpty() && charactersShown()) {
            Characters.requestList(true);
            return true;
        }
        float cardWidth = (gridWidth - (COLUMNS - 1) * 8) / COLUMNS;
        float scrolled = scroll.get();
        for (int i = 0; i < items.size(); i++) {
            float cardX = gridX + (i % COLUMNS) * (cardWidth + 8);
            float cardY = gridY + (i / COLUMNS) * (CARD_HEIGHT + 8) - scrolled;
            if (mx >= cardX && mx < cardX + cardWidth && my >= cardY && my < cardY + CARD_HEIGHT) {
                if (items.get(i) instanceof Characters.Entry entry) return clickCharacter(context, entry, cardX, cardY, cardWidth, mx, my);
                Cosmetic cosmetic = (Cosmetic) items.get(i);
                if (Cosmetics.isCompanion(cosmetic)) {
                    float[] chip = placeChip(cardX, cardY, cardWidth);
                    if (mx >= chip[0] && mx < chip[0] + chip[2] && my >= chip[1] && my < chip[1] + chip[3]) {
                        Cosmetics.setPetOnShoulder(!Cosmetics.petOnShoulder());
                        if (!Cosmetics.isEquipped(cosmetic)) Cosmetics.toggle(cosmetic);
                        cardPops.computeIfAbsent(cosmetic.id(), k -> new Spring(0)).kick(6);
                        return true;
                    }
                }
                Cosmetics.toggle(cosmetic);
                Spring pop = cardPops.computeIfAbsent(cosmetic.id(), k -> new Spring(0));
                pop.kick(10);
                if (Cosmetics.isEquipped(cosmetic) && context.theme.particles) {
                    context.particles.burst(cardX + cardWidth - 15, cardY + 98, 6, Particles.Kind.SPARKLE, context.theme.accent, 50);
                }
                return true;
            }
        }
        return false;
    }

    void mouseReleased() {
        dragging = false;
    }

    boolean mouseScrolled(float mx, float my, double amount) {
        if (mx < gridX) return false;
        scrollTarget -= (float) amount * 36;
        return true;
    }
}



















package dev.ui.clickgui;

import dev.ui.kit.GuiContext;
import dev.ui.kit.Icons;
import dev.ui.kit.Spring;
import dev.ui.kit.Theme;
import dev.ui.kit.Animation;
import dev.ui.kit.TextSwap;
import com.mojang.blaze3d.platform.InputConstants;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;
import org.jspecify.annotations.Nullable;

import java.util.ArrayList;
import java.util.List;

final class MenuPopover implements Popover {
    record Item(String label, @Nullable String detail, boolean checked, boolean enabled, @Nullable String confirm, boolean keepOpen,
                @Nullable Runnable action) {
        static Item of(String label, Runnable action) {
            return new Item(label, null, false, true, null, false, action);
        }

        static Item separator() {
            return new Item("", null, false, false, null, false, null);
        }

        boolean isSeparator() {
            return action == null && label.isEmpty();
        }

        Item detail(@Nullable String text) {
            return new Item(label, text, checked, enabled, confirm, keepOpen, action);
        }

        Item checked(boolean value) {
            return new Item(label, detail, value, enabled, confirm, keepOpen, action);
        }

        Item enabled(boolean value) {
            return new Item(label, detail, checked, value, confirm, keepOpen, action);
        }

        Item confirm(String text) {
            return new Item(label, detail, checked, enabled, text, keepOpen, action);
        }
    }

    private static final float MIN_WIDTH = 190;
    private static final float MAX_WIDTH = 260;
    private static final float PADDING = 10;
    private static final float TITLE = 24;
    private static final float ROW = ConfigCard.ROW_HEIGHT;
    private static final float SEPARATOR = 9;
    private static final float RADIUS = 8;
    private static final long CONFIRM_MS = 3000;

    private final Object owner;
    private final String title;
    private final List<Item> items;
    private final List<Animation> hovers = new ArrayList<>();
    private final List<Animation> confirms = new ArrayList<>();
    private final List<TextSwap> labels = new ArrayList<>();
    private final Spring nudge = new Spring(0);
    private final float anchorX;
    private final float anchorY;
    private final @Nullable String empty;
    private @Nullable PopoverHost host;
    private int pending = -1;
    private long pendingAt;
    private float x;
    private float y;
    private float width;
    private float height;

    MenuPopover(Object owner, String title, List<Item> items, float anchorX, float anchorY, @Nullable String empty) {
        this.owner = owner;
        this.title = title;
        this.items = items;
        this.anchorX = anchorX;
        this.anchorY = anchorY;
        this.empty = empty;
        for (int i = 0; i < items.size(); i++) {
            hovers.add(new Animation(0));
            confirms.add(new Animation(0));
            labels.add(new TextSwap());
        }
    }

    @Override
    public Object owner() {
        return owner;
    }

    private float top() {
        return title.isEmpty() ? PADDING - 4 : TITLE;
    }

    private float rowsHeight() {
        if (items.isEmpty()) return empty == null ? 0 : ROW;
        float h = 0;
        for (Item item : items) h += item.isSeparator() ? SEPARATOR : ROW;
        return h;
    }

    private float measure() {
        float widest = title.isEmpty() ? 0 : Theme.MEDIUM.width(title, Theme.LABEL_SIZE) + PADDING * 2 + 4;
        for (Item item : items) {
            float label = Theme.MEDIUM.width(item.label(), Theme.LABEL_SIZE);
            if (item.confirm() != null) label = Math.max(label, Theme.MEDIUM.width(item.confirm(), Theme.LABEL_SIZE));
            float w = label
                + (item.detail() == null ? 0 : Theme.REGULAR.width(item.detail(), Theme.DESCRIPTION_SIZE) + 12)
                + (item.checked() ? 18 : 0) + PADDING * 2 + 8;
            widest = Math.max(widest, w);
        }
        if (items.isEmpty() && empty != null) widest = Math.max(widest, Theme.REGULAR.width(empty, Theme.DESCRIPTION_SIZE) + PADDING * 2 + 8);
        return Math.clamp(widest, MIN_WIDTH, MAX_WIDTH);
    }

    @Override
    public void render(GuiContext context, float open) {
        Renderer2D r = context.renderer;
        host = context.popovers;
        if (pending >= 0 && System.currentTimeMillis() - pendingAt > CONFIRM_MS) pending = -1;
        width = measure();
        height = top() + rowsHeight() + PADDING - 4;
        x = Math.min(anchorX + 8, context.screenWidth - width - 6);
        y = Math.max(6, Math.min(anchorY - 10, context.screenHeight - height - 6));

        float eased = Animation.easeOutCubic(open);
        float grow = Animation.easeOutBack(open);
        r.pushAlpha(Math.min(1, open * 1.8f));
        r.push();
        float scale = 0.85f + 0.15f * grow;
        float pivotX = Math.clamp(anchorX, x, x + width);
        float pivotY = Math.clamp(anchorY, y, y + height);
        r.translate(pivotX, pivotY);
        r.scale(scale, scale);
        r.translate(-pivotX, -pivotY);
        r.shadow(x, y + 6, width, height, RADIUS, 18, Color.multiplyAlpha(0xB0000000, eased));
        r.rect(x, y, width, height, RADIUS, Theme.POPOVER);
        if (!title.isEmpty()) {
            r.text(Theme.MEDIUM, Theme.MEDIUM.trim(title, Theme.LABEL_SIZE, width - PADDING * 2 - 4), x + PADDING + 2,
                Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + TITLE / 2 + 1), Theme.LABEL_SIZE, Theme.TEXT);
        }

        float rowY = y + top();
        if (items.isEmpty() && empty != null) {
            r.text(Theme.REGULAR, empty, x + PADDING + 2, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, rowY + ROW / 2), Theme.DESCRIPTION_SIZE, Theme.MUTED);
        }
        boolean allowed = context.hoverAllowed && open > 0.9f;
        float shake = context.spring(nudge, 0, 700, 12);
        for (int i = 0; i < items.size(); i++) {
            Item item = items.get(i);
            if (item.isSeparator()) {
                r.rect(x + PADDING, rowY + SEPARATOR / 2 - 0.5f, width - PADDING * 2, 1, Theme.CARD_BORDER);
                rowY += SEPARATOR;
                continue;
            }
            float shown = Animation.easeOutCubic(Animation.stagger(open, 0.1f + i * 0.05f, 0.5f));
            boolean over = allowed && item.enabled() && context.mouseX >= x + 4 && context.mouseX < x + width - 4 && context.mouseY >= rowY && context.mouseY < rowY + ROW;
            float hover = context.animate(hovers.get(i), over ? 1 : 0, 1.3f);
            boolean confirming = pending == i;
            float asking = context.animate(confirms.get(i), confirming ? 1 : 0, 1.5f);
            r.push();
            r.translate((1 - shown) * 8 + (confirming ? shake : 0), 0);
            r.pushAlpha(shown);
            if (hover > 0.01f) r.rect(x + 4, rowY + 1, width - 8, ROW - 2, 7, Color.multiplyAlpha(0x08FFFFFF, hover));
            if (asking > 0.01f) r.rect(x + 4, rowY + 1, width - 8, ROW - 2, 7, Color.multiplyAlpha(Theme.ERROR, 0.08f * asking));
            float centerY = rowY + ROW / 2;
            int color;
            if (!item.enabled()) color = Theme.MUTED;
            else color = Color.lerp(Color.lerp(item.checked() ? Theme.TEXT : Theme.LABEL, Theme.TEXT, hover), Theme.ERROR, asking);
            String label = confirming && item.confirm() != null ? item.confirm() : item.label();
            float textX = x + PADDING + 2 + hover * 2;
            float right = x + width - PADDING - 2;
            if (item.checked()) {
                Icons.check(r, right - 5, centerY, 12, 1, context.theme.accent);
                right -= 18;
            }
            if (item.detail() != null && asking < 0.99f) {
                float detailWidth = Theme.REGULAR.width(item.detail(), Theme.DESCRIPTION_SIZE);
                r.text(Theme.REGULAR, item.detail(), right - detailWidth + asking * 6, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, centerY), Theme.DESCRIPTION_SIZE,
                    Color.multiplyAlpha(Theme.MUTED, 1 - asking));
                if (!confirming) right -= detailWidth + 10;
            }
            String shownLabel = Theme.MEDIUM.trim(label, Theme.LABEL_SIZE, right - textX);
            if (shownLabel.length() < label.length()) shownLabel = shownLabel.stripTrailing() + "…";
            TextSwap swap = labels.get(i);
            swap.update(shownLabel, context.delta);
            swap.draw(r, Theme.MEDIUM, textX, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, centerY), Theme.LABEL_SIZE, color, 0);
            r.popAlpha();
            r.pop();
            rowY += ROW;
        }
        r.pop();
        r.popAlpha();
    }

    @Override
    public boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;
        if (button != InputConstants.MOUSE_BUTTON_LEFT) return true;
        float rowY = y + top();
        for (int i = 0; i < items.size(); i++) {
            Item item = items.get(i);
            float rowHeight = item.isSeparator() ? SEPARATOR : ROW;
            if (mouseY >= rowY && mouseY < rowY + rowHeight) {
                if (item.isSeparator() || !item.enabled() || item.action() == null) return true;
                if (item.confirm() != null && pending != i) {
                    pending = i;
                    pendingAt = System.currentTimeMillis();
                    nudge.kick(60);
                    return true;
                }
                pending = -1;
                if (!item.keepOpen() && host != null) host.close();
                item.action().run();
                return true;
            }
            rowY += rowHeight;
        }
        return true;
    }

    @Override
    public boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + width && mouseY >= y && mouseY < y + height;
    }
}















package dev.ui.clickgui;

import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.GuiPrefs;
import dev.ui.kit.Icons;
import dev.ui.kit.Lang;
import dev.ui.kit.Notifier;
import dev.ui.kit.Particles;
import dev.ui.kit.Spring;
import dev.ui.kit.TextSwap;
import dev.ui.kit.Theme;
import com.mojang.blaze3d.platform.InputConstants;
import dev.ui.kit.component.Component;
import dev.ui.kit.component.Components;
import dev.core.module.Module;
import dev.core.module.setting.Setting;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;

import java.util.ArrayList;
import java.util.List;

public final class ModuleCard {
    public static final float HEADER_HEIGHT = 40;
    static final float PADDING = 12;
    private static final float SWITCH_WIDTH = 26;
    private static final float SWITCH_HEIGHT = 14;
    private static final float SWITCH_Y = 18.5f;
    private static final float KNOB_RADIUS = 5.2f;
    private static final float RADIUS = 6;

    private static final java.util.Map<String, List<String>> RELATED = java.util.Map.ofEntries(
        java.util.Map.entry("DynamicLights", List.of("Bloom", "CritLightning")),
        java.util.Map.entry("Bloom", List.of("DynamicLights", "CritLightning")),
        java.util.Map.entry("CritLightning", List.of("DynamicLights", "Bloom")),
        java.util.Map.entry("NightSky", List.of("SSR")),
        java.util.Map.entry("Caustics", List.of("SSR")),
        java.util.Map.entry("SSR", List.of("NightSky", "Caustics", "SSAO")),
        java.util.Map.entry("SSAO", List.of("SSR")),
        java.util.Map.entry("Afterimage", List.of("MotionBlur")),
        java.util.Map.entry("MotionBlur", List.of("Afterimage")),
        java.util.Map.entry("VolumetricLight", List.of("AtmosphericFog")),
        java.util.Map.entry("AtmosphericFog", List.of("VolumetricLight")));
    private static final float RELATED_HEIGHT = 22;

    public final Module module;
    java.util.function.Consumer<Module> openModule = module -> { };
    Notifier notifier = (message, error) -> { };
    /** The script this card belongs to (Scripts page), or null; the card then shows an Edit button. */
    @org.jspecify.annotations.Nullable String script;
    java.util.function.Consumer<String> editScript = name -> { };
    private final Animation editHover = new Animation(0);
    private float editX;
    private float editY;
    private float editWidth;

    private static final java.util.Map<String, String> HUD_ELEMENTS = java.util.Map.of(
        "Backtrack", "Backtrack",
        "AttackAura", "Target HUD",
        "TriggerBot", "Target HUD");

    private static @org.jspecify.annotations.Nullable Module copiedFrom;
    private static com.google.gson.@org.jspecify.annotations.Nullable JsonObject copied;

    private static final float CHEVRON_SPACE = 18;
    private final Animation chevronShown = new Animation(0);
    private final Animation chevronHover = new Animation(0);
    private float chevronX;
    private float chevronY;
    private final List<Module> related = new ArrayList<>();
    private final List<Animation> relatedHovers = new ArrayList<>();
    private final float[] relatedBounds;
    private final List<Component<?>> components = new ArrayList<>();
    private final List<Animation> visibility = new ArrayList<>();
    private final Animation toggle;
    private final Animation hover = new Animation(0);
    private final Animation expand = new Animation(0);
    private final Spring knobStretch = new Spring(0);
    private final Spring press = new Spring(0);
    private final Animation shine = new Animation(1);
    private final Animation ripple = new Animation(1);
    private final Animation starShown = new Animation(0);
    private final Animation starHover = new Animation(0);
    private final Spring starPop = new Spring(0);
    private float starX;
    private float starY;
    private boolean starBurst;
    private final Animation faded = new Animation(0);
    private boolean fadedTarget;
    private boolean expanded = false;
    private boolean wasEnabled;
    private boolean wasHovered;
    private boolean burst;

    private float x;
    private float y;
    private float width;
    final Animation slotX = new Animation(Float.NaN);
    final Animation slotY = new Animation(Float.NaN);

    ModuleCard(Module module) {
        this.module = module;
        toggle = new Animation(module.isEnabled() ? 1 : 0);
        wasEnabled = module.isEnabled();

        for (Setting<?> setting : module.getSettings()) {
            if (Components.supports(setting)) addComponent(setting);
        }
        for (String name : RELATED.getOrDefault(module.name, List.of())) {
            Module other = dev.boot.Alive.MODULES.byName(name);
            if (other != null) {
                related.add(other);
                relatedHovers.add(new Animation(0));
            }
        }
        relatedBounds = new float[related.size() * 4];
    }

    private List<Module> shownRelated() {
        List<Module> list = new ArrayList<>();
        for (Module other : related) {
            if (dev.boot.Alive.MODULES.available(other)) list.add(other);
        }
        return list;
    }

    void highlight() {
        shine.set(0);
        press.kick(4);
    }

    private void addComponent(Setting<?> setting) {
        components.add(Components.create(setting));
        visibility.add(new Animation(setting.isVisible() ? 1 : 0));
    }

    boolean isExpanded() {
        return expanded;
    }

    void setExpanded(boolean expanded) {
        if (expanded && !expandable()) expanded = false;
        if (this.expanded == expanded) return;
        this.expanded = expanded;
        dev.features.visuals.world.Sounds.ui(expanded ? dev.game.ClientSounds.Sound.PANEL_EXPAND : dev.game.ClientSounds.Sound.PANEL_COLLAPSE);
        press.kick(2);
    }

    void setFaded(boolean faded) {
        fadedTarget = faded;
    }

    float x() {
        return x;
    }

    float y() {
        return y;
    }

    float width() {
        return width;
    }

    private static float spacing(Component.Kind previous, Component.Kind current) {
        if (current != Component.Kind.CHECK) return previous == Component.Kind.CHECK && current == Component.Kind.SLIDER ? 2 : 0;
        if (previous == null) return 4;
        return previous == Component.Kind.INLINE ? 0 : 8;
    }

    private float settingsHeight() {
        float height = 0;
        Component.Kind previous = null;
        for (int i = 0; i < components.size(); i++) {
            float shown = Animation.easeInOutCubic(visibility.get(i).get());
            if (shown <= 0) continue;
            Component<?> component = components.get(i);
            height += (spacing(previous, component.kind()) + component.height()) * shown;
            previous = component.kind();
        }
        if (!shownRelated().isEmpty()) height += RELATED_HEIGHT;
        return height;
    }

    float boundsX() {
        return x;
    }

    float boundsY() {
        return y;
    }

    float boundsWidth() {
        return width;
    }

    float height() {
        float open = Animation.easeInOutCubic(expand.get());
        return HEADER_HEIGHT + PADDING + (open > 0 ? (descriptionExtra() + settingsHeight()) * open : 0);
    }

    private static final float DESCRIPTION_LINE = Theme.DESCRIPTION_SIZE * 1.5f;
    private List<String> descriptionLines = List.of();
    private String descriptionKey = "";
    private float descriptionFirstWidth = 120;

    private List<String> descriptionLines() {
        if (module.description.isEmpty() || width <= 0) return List.of();
        String text = Lang.tr(module.description);
        String key = text + '|' + (int) descriptionFirstWidth + '|' + (int) width + '|' + Lang.version();
        if (!key.equals(descriptionKey)) {
            descriptionKey = key;
            List<String> lines = new ArrayList<>();
            StringBuilder line = new StringBuilder();
            for (String word : text.split(" ")) {
                float limit = lines.isEmpty() ? descriptionFirstWidth : width - PADDING * 2;
                String tried = line.isEmpty() ? word : line + " " + word;
                if (!line.isEmpty() && Theme.REGULAR.width(tried, Theme.DESCRIPTION_SIZE) > limit) {
                    lines.add(line.toString());
                    line = new StringBuilder(word);
                } else {
                    line = new StringBuilder(tried);
                }
            }
            if (!line.isEmpty()) lines.add(line.toString());
            descriptionLines = lines;
        }
        return descriptionLines;
    }

    private float descriptionExtra() {
        int count = descriptionLines().size();
        return count <= 1 ? 0 : (count - 1) * DESCRIPTION_LINE + 4;
    }

    void prepare(GuiContext context) {
        context.animate(expand, expanded ? 1 : 0, 0.8f);
        for (int i = 0; i < components.size(); i++) {
            context.animate(visibility.get(i), components.get(i).setting().isVisible() ? 1 : 0, 0.9f);
        }
    }

    void skip(float x, float y, float width) {
        layout(x, y, width);
        boolean enabled = module.isEnabled();
        wasEnabled = enabled;
        burst = false;
        toggle.set(enabled ? 1 : 0);
        hover.set(0);
        faded.set(fadedTarget ? 1 : 0);
        shine.set(1);
        ripple.set(1);
        press.set(0);
        knobStretch.set(0);
        starHover.set(0);
        chevronHover.set(0);
        editHover.set(0);
    }

    void layout(float x, float y, float width) {
        this.x = x;
        this.y = y;
        this.width = width;
        flushPendingToggle();
    }

    void render(GuiContext context, float x, float y, float width, float appear) {
        layout(x, y, width);
        Renderer2D r = context.renderer;
        Theme theme = context.theme;
        float height = height();

        if (expanded && !expandable()) expanded = false;
        boolean enabled = module.isEnabled();
        if (enabled != wasEnabled) {
            wasEnabled = enabled;
            knobStretch.kick(enabled ? 5 : -5);
        }

        boolean hoveredHeader = context.isHovered(x, y, width, HEADER_HEIGHT);
        boolean hoveredCard = context.isHovered(x, y, width, height);
        if (hoveredCard && !wasHovered) dev.features.visuals.world.Sounds.ui(dev.game.ClientSounds.Sound.HOVER, 0.35f);
        wasHovered = hoveredCard;
        float on = context.animate(toggle, enabled ? 1 : 0, 1.1f);
        float hovered = context.animate(hover, hoveredCard ? 1 : 0, 1.2f);
        float pressed = context.spring(press, 0, 500, 22);

        float eased = Animation.easeOutCubic(appear);
        float lift = (1 - eased) * 10;
        float scale = 0.985f + 0.015f * eased;
        r.push();
        r.translate(x + width / 2, y + height / 2 + lift);
        r.scale(scale, scale);
        r.translate(-(x + width / 2), -(y + height / 2));
        float dim = context.animate(faded, fadedTarget ? 1 : 0, 0.9f);
        r.pushAlpha(Animation.clamp01(appear * 1.6f) * (1 - 0.55f * dim));

        int surface = Color.lerp(Theme.SURFACE, Theme.SURFACE_ACTIVE, on);
        r.rect(x, y, width, height, RADIUS, Color.lerp(surface, Theme.SURFACE_HOVER, hovered));
        if (hovered > 0.01f || on > 0.01f) {
            r.outline(x, y, width, height, RADIUS, 1,
                Color.multiplyAlpha(0xFFFFFFFF, Math.max(0.08f * hovered, 0.035f * on)));
        }
        if (on > 0.01f) {
            // Meridian state rail: the state reads as a lit edge, not only as the colour of the switch.
            r.rect(x + 1.5f, y + 5, 2, Math.max(0, height - 10), 1, Color.multiplyAlpha(theme.accent, 0.9f * on));
            r.pushClip(x + 1, y + 1, width - 2, height - 2, RADIUS - 1);
            r.horizontalGradient(x + 1, y + 1, 46, height - 2, 0,
                Color.withAlpha(theme.accent, 0.055f * on), Color.withAlpha(theme.accent, 0));
            r.popClip();
        }

        renderHeader(context, r, theme, on, hoveredHeader);

        float open = Animation.easeInOutCubic(expand.get());
        if (open > 0.001f) renderSettings(context, r, open);

        r.popAlpha();
        r.pop();
    }

    private void drawShine(GuiContext context, Renderer2D r, float height) {
        float progress = context.animate(shine, 1, 0.22f);
        if (progress >= 0.999f) return;

        float t = Animation.easeInOutCubic(progress);
        float bandX = x - 60 + (width + 120) * t;
        float alpha = (float) Math.sin(Math.PI * t) * 0.09f;
        r.pushClip(x + 1, y + 1, width - 2, height - 2, RADIUS - 1);
        r.push();
        r.rotate(18, bandX, y + height / 2);
        r.horizontalGradient(bandX - 30, y - 40, 30, height + 80, 0, 0x00FFFFFF, Color.withAlpha(Color.WHITE, alpha));
        r.horizontalGradient(bandX, y - 40, 30, height + 80, 0, Color.withAlpha(Color.WHITE, alpha), 0x00FFFFFF);
        r.pop();
        r.popClip();
    }

    private void renderHeader(GuiContext context, Renderer2D r, Theme theme, float on, boolean hoveredHeader) {
        if (hoveredHeader && theme.descriptions && context.tooltipTitle == null) {
            context.tooltip(module.name, Lang.tr("Left click toggles, drag to move it, right click opens the menu"));
        }

        float gateX = x + PADDING + 2.5f;
        float textX = x + PADDING + 11;
        float switchX = x + width - PADDING - SWITCH_WIDTH;
        float nameBaseline = y + 14.5f + Theme.CAP_HEIGHT * Theme.NAME_SIZE;
        float gateY = nameBaseline - Theme.CAP_HEIGHT * Theme.NAME_SIZE / 2;
        if (on > 0.5f) r.circle(gateX, gateY, 2.3f, Color.multiplyAlpha(theme.accent, on));
        else r.circleOutline(gateX, gateY, 2.2f, 1, Color.multiplyAlpha(Theme.MUTED, 0.8f));
        if (script != null) {
            renderScriptHeader(context, r, theme, on, hoveredHeader, textX, switchX, nameBaseline);
            return;
        }
        r.text(Theme.MEDIUM, module.name, textX, Theme.baseline(Theme.MEDIUM, Theme.NAME_SIZE, nameBaseline), Theme.NAME_SIZE, Color.lerp(0xFFD3DAE4, Theme.TEXT, Math.max(on, hover.get())));
        drawStar(context, r, theme, textX + Theme.MEDIUM.width(module.name, Theme.NAME_SIZE) + 8, nameBaseline - Theme.CAP_HEIGHT * Theme.NAME_SIZE / 2, hoveredHeader);

        if (!module.description.isEmpty()) {
            String key = module.bind.isBound() ? module.bind.keyName() : Lang.tr("None");
            float available = switchX - 8 - (Theme.MEDIUM.width(key, Theme.LABEL_SIZE - 1) + 14) - CHEVRON_SPACE - textX - 8;
            descriptionFirstWidth = available;
            String full = Lang.tr(module.description);
            String description = Theme.REGULAR.trim(full, Theme.DESCRIPTION_SIZE, available);
            boolean cut = description.length() < full.length();
            if (cut) description = description.stripTrailing() + "…";
            float descriptionBaseline = y + 30.5f + Theme.CAP_HEIGHT * Theme.DESCRIPTION_SIZE;
            float open = Animation.easeInOutCubic(expand.get());
            List<String> lines = descriptionLines();
            if (!cut || lines.size() <= 1 || open <= 0.001f) {
                r.text(Theme.REGULAR, description, textX, Theme.baseline(Theme.REGULAR, Theme.DESCRIPTION_SIZE, descriptionBaseline), Theme.DESCRIPTION_SIZE, Theme.MUTED);
            } else {
                if (open < 0.999f) {
                    r.pushAlpha(1 - open);
                    r.text(Theme.REGULAR, description, textX, Theme.baseline(Theme.REGULAR, Theme.DESCRIPTION_SIZE, descriptionBaseline), Theme.DESCRIPTION_SIZE, Theme.MUTED);
                    r.popAlpha();
                }
                r.pushClip(x, y, width, HEADER_HEIGHT + descriptionExtra() * open);
                for (int i = 0; i < lines.size(); i++) {
                    float lineIn = Animation.clamp01(open * 1.6f - i * 0.12f);
                    if (lineIn <= 0.001f) continue;
                    float lineBaseline = descriptionBaseline + i * DESCRIPTION_LINE + (1 - Animation.easeOutCubic(lineIn)) * 4;
                    r.pushAlpha(lineIn);
                    r.text(Theme.REGULAR, lines.get(i), textX, Theme.baseline(Theme.REGULAR, Theme.DESCRIPTION_SIZE, lineBaseline), Theme.DESCRIPTION_SIZE, Theme.MUTED);
                    r.popAlpha();
                }
                r.popClip();
            }
        }

        drawBindChip(context, r, switchX);
        drawChevron(context, r, hoveredHeader);
        drawSwitch(context, r, theme, switchX, y + SWITCH_Y, on, hoveredHeader);
    }

    private void drawStar(GuiContext context, Renderer2D r, Theme theme, float centerX, float centerY, boolean hoveredHeader) {
        starX = centerX;
        starY = centerY;
        boolean favorite = GuiPrefs.isFavorite(module);
        boolean over = overStar(context.mouseX, context.mouseY) && context.hoverAllowed;
        if (over) context.tooltip(Lang.tr(favorite ? "Unfavorite" : "Favorite"), Lang.tr(favorite ? "Takes it off the Favorites page" : "Pins it to the Favorites page"));
        float shown = context.animate(starShown, favorite ? 1 : hoveredHeader ? 0.45f : 0, 1.1f);
        float hover = context.animate(starHover, over ? 1 : 0, 1.4f);
        float pop = context.spring(starPop, 0, 420, 13);
        if (shown <= 0.01f) return;

        float size = 11 * (1 + hover * 0.12f + pop * 0.08f);
        r.push();
        r.rotate(pop * 9, centerX, centerY);
        float outline = favorite ? 1 - shown : Math.min(1, shown + hover * 0.4f);
        if (outline > 0.01f) r.icon(dev.gfx.canvas.font.IconFont.STAR, centerX, centerY, size, Color.withAlpha(Color.WHITE, outline));
        if (favorite) r.icon(dev.gfx.canvas.font.IconFont.STAR_FILLED, centerX, centerY, size, Color.withAlpha(theme.accent, shown));
        r.pop();
        starBurst = false;
    }

    private void drawChevron(GuiContext context, Renderer2D r, boolean hoveredHeader) {
        chevronX = chipX - CHEVRON_SPACE / 2 - 2;
        chevronY = chipY + CHIP_HEIGHT / 2;
        if (!expandable()) return;
        boolean over = overChevron(context.mouseX, context.mouseY) && context.hoverAllowed;
        if (over) context.tooltip(Lang.tr(expanded ? "Hide settings" : "Show settings"), Lang.tr("Right click the card for more"));
        float shown = context.animate(chevronShown, hoveredHeader || expanded ? 1 : 0, 1.1f);
        float hover = context.animate(chevronHover, over ? 1 : 0, 1.4f);
        if (shown <= 0.01f) return;
        int color = Color.multiplyAlpha(Color.lerp(Theme.MUTED, Theme.TEXT, hover), shown);
        Icons.chevron(r, chevronX, chevronY, 7, Animation.easeInOutCubic(expand.get()), color);
    }


    /** Script card header: kt badge, name, "file.kts В· status" line, hover-revealed edit button, bind and switch. */
    private void renderScriptHeader(GuiContext context, Renderer2D r, Theme theme, float on, boolean hoveredHeader, float textX, float switchX, float nameBaseline) {
        dev.scripting.ScriptManager.ScriptResult result = null;
        try {
            result = dev.scripting.ScriptManager.get().result(script);
        } catch (Throwable ignored) {
        }
        dev.scripting.ScriptManager.Status status = result == null ? dev.scripting.ScriptManager.Status.NOT_LOADED : result.status();
        int statusColor = switch (status) {
            case OK -> 0xFF5BD68A;
            case ERROR -> Theme.ERROR;
            case COMPILING -> 0xFFF2C46B;
            case NOT_LOADED -> 0x80FFFFFF;
        };
        drawBindChip(context, r, switchX);
        drawChevron(context, r, hoveredHeader);
        drawSwitch(context, r, theme, switchX, y + SWITCH_Y, on, hoveredHeader);

        float limit = chevronX - CHEVRON_SPACE / 2 - 6;
        float nameCenter = y + SWITCH_Y + SWITCH_HEIGHT / 2;
        float titleBaseline = Theme.baseline(Theme.MEDIUM, Theme.NAME_SIZE, nameBaseline);
        float statusBaseline = y + 30.5f + Theme.CAP_HEIGHT * Theme.DESCRIPTION_SIZE;
        float top = nameBaseline - Theme.CAP_HEIGHT * Theme.NAME_SIZE;
        float box = statusBaseline - top + 10;
        float boxY = (top + statusBaseline) / 2 - box / 2;
        editX = textX;
        editY = boxY;
        editWidth = box;
        boolean overBox = overEdit(context.mouseX, context.mouseY) && context.hoverAllowed;
        if (overBox) context.tooltip(Lang.tr("Edit"), Lang.tr("Opens the script in the editor, or double click the card"));
        float boxHover = context.animate(editHover, overBox ? 1 : 0, 1.6f);
        r.outline(textX, boxY, box, box, 5, 1, Color.lerp(0xFF2C2C33, 0xFF4A4A56, boxHover));
        float bcx = textX + box / 2;
        float bcy = boxY + box / 2;
        int glyphColor = Color.multiplyAlpha(theme.accent, 0.9f);
        if (boxHover < 0.99f) r.icon(dev.gfx.canvas.font.IconFont.FILE_CODE, bcx, bcy - boxHover * 3, box * 0.5f, Color.multiplyAlpha(glyphColor, 1 - boxHover));
        if (boxHover > 0.01f) r.icon(dev.gfx.canvas.font.IconFont.PENCIL, bcx, bcy + (1 - boxHover) * 3, box * 0.46f, Color.multiplyAlpha(Color.lerp(glyphColor, Theme.TEXT, 0.3f), boxHover));
        float nameX = textX + box + 8;
        String state = switch (status) {
            case OK -> Lang.tr("loaded");
            case ERROR -> {
                long errors = result.diagnostics().stream().filter(d -> "ERROR".equalsIgnoreCase(d.severity())).count();
                yield errors == 1 ? Lang.tr("1 error") : Lang.format("%d errors", errors);
            }
            case COMPILING -> Lang.tr("compiling");
            case NOT_LOADED -> Lang.tr("not loaded");
        };
        float extW = Theme.REGULAR.width(".kts", Theme.DESCRIPTION_SIZE + 1);
        String title = Theme.MEDIUM.trim(script, Theme.NAME_SIZE, Math.max(20, limit - nameX - extW - 22));
        if (title.length() < script.length()) title = title.stripTrailing() + "…";
        r.text(Theme.MEDIUM, title, nameX, titleBaseline, Theme.NAME_SIZE, Theme.TEXT);
        float after = nameX + Theme.MEDIUM.width(title, Theme.NAME_SIZE) + 1;
        float titleCenter = nameBaseline - Theme.CAP_HEIGHT * Theme.NAME_SIZE / 2;
        r.text(Theme.REGULAR, ".kts", after, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE + 1, titleCenter + 0.5f), Theme.DESCRIPTION_SIZE + 1, Theme.MUTED);
        int stateColor = status == dev.scripting.ScriptManager.Status.NOT_LOADED ? Theme.MUTED : statusColor;
        if (status == dev.scripting.ScriptManager.Status.COMPILING) stateColor = Color.multiplyAlpha(statusColor, 0.5f + 0.5f * (float) Math.sin(context.time * 7));
        String shownState = Theme.MEDIUM.trim(state, Theme.DESCRIPTION_SIZE, Math.max(10, limit - nameX));
        r.text(Theme.MEDIUM, shownState, nameX, Theme.baseline(Theme.MEDIUM, Theme.DESCRIPTION_SIZE, statusBaseline), Theme.DESCRIPTION_SIZE, stateColor);
        drawStar(context, r, theme, Math.min(after + extW + 10, limit - 6), titleCenter, hoveredHeader);
        if (hoveredHeader && context.tooltipTitle == null && status == dev.scripting.ScriptManager.Status.ERROR && !result.diagnostics().isEmpty()) {
            context.tooltip(Lang.tr("Error"), result.diagnostics().getFirst().message());
        }
    }

    /** Cards without a visible setting have nothing to unfold. */
    boolean expandable() {
        if (components.isEmpty()) return false;
        for (Setting<?> setting : module.getSettings()) if (setting.isVisible()) return true;
        return false;
    }

    private boolean overEdit(float mouseX, float mouseY) {
        return script != null && editWidth > 0 && mouseX >= editX && mouseX < editX + editWidth && mouseY >= editY && mouseY < editY + editWidth;
    }

    private boolean overChevron(float mouseX, float mouseY) {
        return expandable() && Math.abs(mouseX - chevronX) <= CHEVRON_SPACE / 2 && Math.abs(mouseY - chevronY) <= CHIP_HEIGHT / 2 + 1;
    }

    boolean isHeaderBody(float mouseX, float mouseY) {
        return isOver(mouseX, mouseY) && mouseY < y + HEADER_HEIGHT && !overStar(mouseX, mouseY) && !overChip(mouseX, mouseY) && !overChevron(mouseX, mouseY) && !overEdit(mouseX, mouseY);
    }

    void pressHeader() {
        press.kick(3);
    }

    private static final long DOUBLE_CLICK_MS = 250;
    private long pendingToggleAt;

    /** Script cards wait a moment before toggling, so a double click opens the editor instead. */
    private void flushPendingToggle() {
        if (pendingToggleAt == 0 || System.currentTimeMillis() - pendingToggleAt < DOUBLE_CLICK_MS) return;
        pendingToggleAt = 0;
        module.toggle();
        GuiPrefs.touch(module);
    }

    void clickHeader() {
        if (script != null) {
            long now = System.currentTimeMillis();
            if (pendingToggleAt != 0 && now - pendingToggleAt < DOUBLE_CLICK_MS) {
                pendingToggleAt = 0;
                editScript.accept(script);
            } else {
                pendingToggleAt = now;
            }
            press.kick(5);
            return;
        }
        module.toggle();
        GuiPrefs.touch(module);
        press.kick(5);
    }

    static final String SCRIPT_PREFIX = "alive-script:";

    /** Reads a script share code from the clipboard and saves it under a free name. */
    static void importScript(Notifier notifier) {
        String clip = net.minecraft.client.Minecraft.getInstance().keyboardHandler.getClipboard().strip();
        if (!clip.startsWith(SCRIPT_PREFIX)) {
            notifier.notify(Lang.tr("The clipboard has no script"), true);
            return;
        }
        try {
            String body = clip.substring(SCRIPT_PREFIX.length()).replaceAll("\\s", "");
            com.google.gson.JsonObject json = com.google.gson.JsonParser.parseString(new String(java.util.Base64.getUrlDecoder().decode(body),
                java.nio.charset.StandardCharsets.UTF_8)).getAsJsonObject();
            String base = json.get("name").getAsString().replaceAll("[^\\p{L}\\p{N}_\\- ]", "").strip();
            if (base.isEmpty()) base = "Imported";
            dev.scripting.ScriptManager scripts = dev.scripting.ScriptManager.get();
            String name = base;
            for (int i = 2; scripts.names().contains(name); i++) name = base + " " + i;
            scripts.save(name, json.get("code").getAsString());
            notifier.notify(Lang.format("Imported %s", name), false);
        } catch (Exception e) {
            notifier.notify(Lang.tr("The clipboard has no script"), true);
        }
    }

    private void openMenu(float mouseX, float mouseY) {
        if (popovers == null) return;
        List<MenuPopover.Item> items = new ArrayList<>();
        if (script != null) {
            String name = script;
            items.add(MenuPopover.Item.of(Lang.tr("Edit script"), () -> editScript.accept(name)).detail(name));
            dev.scripting.ScriptManager scripts = dev.scripting.ScriptManager.get();
            items.add(MenuPopover.Item.of(Lang.tr("Rename"), () -> {
                if (popovers != null) popovers.toggle(new TextPromptPopover(name, Lang.format("Rename %s", name), name, mouseX, mouseY, to -> {
                    if (to.equals(name)) return true;
                    if (!scripts.rename(name, to)) {
                        notifier.notify(Lang.tr("That name is taken or not allowed"), true);
                        return false;
                    }
                    notifier.notify(Lang.format("Renamed to %s", to), false);
                    return true;
                }));
            }));
            items.add(MenuPopover.Item.of(Lang.tr("Duplicate"), () -> {
                String copy = name + " copy";
                for (int i = 2; scripts.names().contains(copy); i++) copy = name + " copy " + i;
                scripts.save(copy, scripts.read(name));
                notifier.notify(Lang.format("Duplicated as %s", copy), false);
            }));
            items.add(MenuPopover.Item.of(Lang.tr("Reload"), () -> scripts.reload(name)));
            items.add(MenuPopover.Item.of(Lang.tr("Open in folder"), () -> {
                try {
                    com.mojang.blaze3d.Blaze3D.openPath(scripts.dir());
                } catch (Throwable e) {
                    notifier.notify(Lang.tr("Could not open the folder"), true);
                }
            }));
            items.add(MenuPopover.Item.of(Lang.tr("Copy code"), () -> {
                net.minecraft.client.Minecraft.getInstance().keyboardHandler.setClipboard(scripts.read(name));
                notifier.notify(Lang.format("Copied the code of %s", name), false);
            }));
            items.add(MenuPopover.Item.of(Lang.tr("Copy share code"), () -> {
                com.google.gson.JsonObject json = new com.google.gson.JsonObject();
                json.addProperty("name", name);
                json.addProperty("code", scripts.read(name));
                String code = SCRIPT_PREFIX + java.util.Base64.getUrlEncoder().withoutPadding()
                    .encodeToString(json.toString().getBytes(java.nio.charset.StandardCharsets.UTF_8));
                net.minecraft.client.Minecraft.getInstance().keyboardHandler.setClipboard(code);
                notifier.notify(Lang.format("Copied a share code of %s", name), false);
            }));
            items.add(MenuPopover.Item.of(Lang.tr("Import from clipboard"), () -> importScript(notifier)));
            items.add(MenuPopover.Item.of(Lang.tr("Delete script"), () -> {
                if (scripts.delete(name)) notifier.notify(Lang.format("Deleted %s", name), false);
            }).confirm(Lang.tr("Click again to delete")));
            items.add(MenuPopover.Item.separator());
        }
        items.add(MenuPopover.Item.of(Lang.tr(expanded ? "Hide settings" : "Show settings"), () -> setExpanded(!expanded)).enabled(expandable()));
        boolean favorite = GuiPrefs.isFavorite(module);
        items.add(MenuPopover.Item.of(Lang.tr(favorite ? "Remove from favorites" : "Add to favorites"), () -> {
            if (GuiPrefs.toggleFavorite(module)) starBurst = true;
            starPop.kick(10);
        }));
        items.add(MenuPopover.Item.separator());
        items.add(MenuPopover.Item.of(Lang.tr("Copy settings"), () -> {
            com.google.gson.JsonObject json = new com.google.gson.JsonObject();
            for (Setting<?> setting : module.getSettings()) json.add(setting.name, setting.save());
            copied = json;
            copiedFrom = module;
            notifier.notify(Lang.format("Copied the settings of %s", module.name), false);
        }).enabled(!components.isEmpty()));
        boolean canPaste = copied != null && copiedFrom != null && copiedFrom.getClass() == module.getClass();
        items.add(MenuPopover.Item.of(Lang.tr("Paste settings"), () -> {
            com.google.gson.JsonObject json = copied;
            if (json == null) return;
            for (Setting<?> setting : module.getSettings()) {
                com.google.gson.JsonElement value = json.get(setting.name);
                if (value != null) setting.load(value);
            }
            GuiPrefs.touch(module);
            notifier.notify(Lang.format("Pasted the settings into %s", module.name), false);
        }).enabled(canPaste));
        int presetCount = dev.core.module.presets.ModulePresets.list(module).size();
        items.add(MenuPopover.Item.of(Lang.tr("Presets"), () -> {
            if (popovers != null) popovers.toggle(new PresetsPopover(module, module, notifier, mouseX, mouseY));
        }).enabled(!components.isEmpty()).detail(presetCount > 0 ? String.valueOf(presetCount) : null));
        items.add(MenuPopover.Item.of(Lang.tr("Reset settings"), () -> {
            for (Setting<?> setting : module.getSettings()) setting.reset();
            GuiPrefs.touch(module);
            notifier.notify(Lang.format("Reset %s", module.name), false);
        }).enabled(!components.isEmpty()).confirm(Lang.tr("Click again to reset")));
        items.add(MenuPopover.Item.separator());
        items.add(MenuPopover.Item.of(Lang.tr("Set bind"), () -> {
            bindListening = true;
            press.kick(3);
        }).detail(module.bind.isBound() ? module.bind.keyName() : Lang.tr("None")));
        String element = HUD_ELEMENTS.get(module.name);
        dev.features.visuals.screen.Hud hud = dev.boot.Alive.MODULES.get(dev.features.visuals.screen.Hud.class);
        if (element != null && hud != null && hud.elements.modes.contains(element)) {
            items.add(MenuPopover.Item.of(Lang.tr("Show in HUD"), () -> {
                hud.elements.toggle(element);
                if (hud.elements.isEnabled(element) && !hud.isEnabled()) hud.setEnabled(true);
            }).checked(hud.elements.isEnabled(element) && hud.isEnabled()));
        }
        popovers.toggle(new MenuPopover(this, module.name, items, mouseX, mouseY, null));
    }

    private boolean overStar(float mouseX, float mouseY) {
        return starX > 0 && Math.abs(mouseX - starX) <= 7 && Math.abs(mouseY - starY) <= 7;
    }

    float[] chipBounds() {
        return new float[] { chipX, chipY, chipWidth, CHIP_HEIGHT };
    }

    private static final float CHIP_HEIGHT = 18;
    private final Animation chipHover = new Animation(0);
    private float chipX;
    private float chipY;
    private float chipWidth;
    private PopoverHost popovers;
    private boolean bindListening;
    private final Animation chipListen = new Animation(0);
    private final Animation chipGrow = new Animation(0);
    private final Animation chipBound = new Animation(-1);
    private final Animation holdDot = new Animation(-1);
    private final Animation switchHover = new Animation(0);
    private final TextSwap chipText = new TextSwap();

    private void drawBindChip(GuiContext context, Renderer2D r, float switchX) {
        popovers = context.popovers;
        boolean bound = module.bind.isBound();
        String text = bound ? module.bind.keyName() : Lang.tr("None");
        float size = Theme.LABEL_SIZE - 1;
        float textWidth = Theme.MEDIUM.width(text, size) + 14;
        if (chipGrow.get() <= 0) chipGrow.set(textWidth);
        chipWidth = context.animate(chipGrow, bindListening ? Math.max(textWidth, 34) : textWidth, 1.3f);
        chipX = switchX - 8 - chipWidth;
        chipY = y + SWITCH_Y + SWITCH_HEIGHT / 2 - CHIP_HEIGHT / 2;
        boolean hovered = context.isHovered(chipX, chipY, chipWidth, CHIP_HEIGHT);
        if (hovered) context.tooltip(Lang.format("%s bind", module.name), Lang.tr("Click to set the key and how it works"));
        float hover = context.animate(chipHover, hovered || popovers.isOpen(this) ? 1 : 0, 1.4f);
        r.pushAlpha(1);
        float waiting = context.animate(chipListen, bindListening ? 1 : 0, 1.3f);
        r.rect(chipX, chipY, chipWidth, CHIP_HEIGHT, 4, Color.lerp(Theme.KEYCAP, Theme.SURFACE_HOVER, Math.max(hover, waiting)));
        r.rect(chipX + 1, chipY + CHIP_HEIGHT - 1.5f, chipWidth - 2, 1, 0.5f, 0x12FFFFFF);
        if (bound || hover > 0.01f) r.outline(chipX, chipY, chipWidth, CHIP_HEIGHT, 4, 1, Color.multiplyAlpha(0xFFFFFFFF, 0.07f * Math.max(hover, bound ? 0.6f : 0f)));
        if (waiting > 0.01f) {
            float pulse = 0.55f + 0.45f * (float) Math.sin(context.time * 6);
            r.outline(chipX, chipY, chipWidth, CHIP_HEIGHT, 4, 1, Color.multiplyAlpha(context.theme.accent, waiting * pulse));
            float dotsY = chipY + CHIP_HEIGHT / 2;
            for (int i = 0; i < 3; i++) {
                float hop = (float) Math.max(0, Math.sin(context.time * 7 - i * 0.7)) * 2f;
                r.circle(chipX + chipWidth / 2 + (i - 1) * 5, dotsY - hop, 1.2f, Color.multiplyAlpha(Theme.TEXT, waiting));
            }
        }
        r.pushAlpha(1 - waiting);
        if (chipBound.get() < 0) chipBound.set(bound ? 1 : 0);
        float boundShown = context.animate(chipBound, bound ? 1 : 0, 1.3f);
        if (!bindListening) chipText.update(text, context.delta);
        boolean rolling = chipText.progress() < 1;
        if (rolling) r.pushClip(chipX, chipY, chipWidth, CHIP_HEIGHT);
        chipText.draw(r, Theme.MEDIUM, chipX + 7, Theme.textY(Theme.MEDIUM, size, chipY + CHIP_HEIGHT / 2), size, Color.lerp(Theme.MUTED, Theme.TEXT, Math.max(boundShown, hover)), 0);
        if (rolling) r.popClip();
        boolean hold = bound && module.bindMode.is("Hold");
        if (holdDot.get() < 0) holdDot.set(hold ? 1 : 0);
        float dot = context.animate(holdDot, hold ? 1 : 0, 1.4f);
        if (dot > 0.01f) r.circle(chipX + chipWidth - 3.5f, chipY + 3.5f, 1.6f * Animation.easeOutBack(dot), Color.multiplyAlpha(context.theme.accent, Animation.clamp01(dot * 1.5f)));
        r.popAlpha();
        r.popAlpha();
    }

    private boolean overChip(float mouseX, float mouseY) {
        return mouseX >= chipX && mouseX < chipX + chipWidth && mouseY >= chipY && mouseY < chipY + CHIP_HEIGHT;
    }

    private void drawSwitch(GuiContext context, Renderer2D r, Theme theme, float switchX, float switchY, float on, boolean hovered) {
        float centerY = switchY + SWITCH_HEIGHT / 2;
        float hover = context.animate(switchHover, hovered ? 1 : 0, 1.4f);
        r.rect(switchX, switchY, SWITCH_WIDTH, SWITCH_HEIGHT, SWITCH_HEIGHT / 2,
            Color.lerp(Color.lerp(Theme.SWITCH_OFF, 0xFF2E3745, hover), theme.accent, on));
        if (on > 0.01f) r.outline(switchX, switchY, SWITCH_WIDTH, SWITCH_HEIGHT, SWITCH_HEIGHT / 2, 1, Color.multiplyAlpha(Color.WHITE, 0.10f * on));

        float stretch = context.spring(knobStretch, 0, 260, 13);
        float travel = SWITCH_WIDTH - KNOB_RADIUS * 2 - 4;
        float knobCenter = switchX + 2 + KNOB_RADIUS + travel * Animation.easeInOutCubic(on);
        float knobWidth = KNOB_RADIUS * 2 + Math.min(Math.abs(stretch), 2.5f) + 0.4f * hover;
        float knobHeight = KNOB_RADIUS * 2;
        float shift = Math.clamp(-stretch * 0.25f, -1.5f, 1.5f);
        knobCenter = Math.clamp(knobCenter + shift, switchX + 2 + knobWidth / 2, switchX + SWITCH_WIDTH - 2 - knobWidth / 2);
        int knobColor = Color.lerp(Color.lerp(Theme.KNOB_OFF, 0xFFDCE4EE, hover), theme.onAccent(), on);
        r.rect(knobCenter - knobWidth / 2, centerY - knobHeight / 2, knobWidth, knobHeight, knobHeight / 2, knobColor);
    }

    private void renderSettings(GuiContext context, Renderer2D r, float open) {
        float extra = descriptionExtra();
        float top = y + HEADER_HEIGHT + extra;
        float visibleHeight = Math.max(0, settingsHeight() * open - extra * (1 - open));
        boolean hoverAllowed = context.hoverAllowed;
        float innerX = x + PADDING;
        float innerWidth = width - PADDING * 2;

        r.pushClip(x, top - 2, width, visibleHeight + 4);
        r.pushAlpha(open);

        float componentY = top;
        Component.Kind previous = null;
        int index = 0;
        for (int i = 0; i < components.size(); i++) {
            float shown = Animation.easeInOutCubic(visibility.get(i).get());
            if (shown <= 0.001f) continue;

            Component<?> component = components.get(i);
            float spacing = spacing(previous, component.kind()) * shown;
            componentY += spacing;
            float height = component.height() * shown;
            context.hoverAllowed = hoverAllowed && shown > 0.99f && open > 0.99f && context.mouseY < top + visibleHeight;

            float row = Animation.clamp01(open * 1.4f - index * 0.04f);
            r.push();
            r.translate((1 - Animation.easeOutCubic(row)) * 8, 0);
            r.pushAlpha(shown * row);
            if (shown < 0.999f) r.pushClip(x, componentY - 2, width, height + 4);
            component.render(context, innerX, componentY, innerWidth);
            if (shown < 0.999f) r.popClip();
            r.popAlpha();
            r.pop();

            componentY += height;
            previous = component.kind();
            index++;
        }

        context.hoverAllowed = hoverAllowed && open > 0.99f && context.mouseY < top + visibleHeight;
        renderRelated(context, r, innerX, componentY, Animation.clamp01(open * 1.4f - index * 0.04f));
        context.hoverAllowed = hoverAllowed;
        r.popAlpha();
        r.popClip();
    }

    private void renderRelated(GuiContext context, Renderer2D r, float x, float top, float row) {
        List<Module> list = shownRelated();
        java.util.Arrays.fill(relatedBounds, 0);
        if (list.isEmpty()) return;
        float size = Theme.DESCRIPTION_SIZE;
        float centerY = top + RELATED_HEIGHT / 2 + 3;
        float textY = Theme.textY(Theme.REGULAR, size, centerY);
        r.push();
        r.translate((1 - Animation.easeOutCubic(row)) * 8, 0);
        r.pushAlpha(row);
        String lead = Lang.tr("Works well with:") + " ";
        r.text(Theme.REGULAR, lead, x, textY, size, Theme.MUTED);
        float textX = x + Theme.REGULAR.width(lead, size);
        for (int i = 0; i < list.size(); i++) {
            Module other = list.get(i);
            int index = related.indexOf(other);
            float nameWidth = Theme.REGULAR.width(other.name, size);
            boolean over = context.isHovered(textX - 2, centerY - 8, nameWidth + 4, 16);
            if (over) context.tooltip(other.name, Lang.tr("Opens its card"));
            float hover = context.animate(relatedHovers.get(index), over ? 1 : 0, 1.4f);
            r.text(Theme.REGULAR, other.name, textX, textY, size, Color.lerp(Theme.LABEL, Theme.TEXT, hover));
            relatedBounds[index * 4] = textX - 2;
            relatedBounds[index * 4 + 1] = centerY - 8;
            relatedBounds[index * 4 + 2] = nameWidth + 4;
            relatedBounds[index * 4 + 3] = 16;
            textX += nameWidth;
            if (i < list.size() - 1) {
                r.text(Theme.REGULAR, ", ", textX, textY, size, Theme.MUTED);
                textX += Theme.REGULAR.width(", ", size);
            }
        }
        r.popAlpha();
        r.pop();
    }

    boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + width && mouseY >= y && mouseY < y + height();
    }

    boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;

        if (mouseY < y + HEADER_HEIGHT) {
            if (overStar(mouseX, mouseY) && button == InputConstants.MOUSE_BUTTON_LEFT) {
                if (GuiPrefs.toggleFavorite(module)) starBurst = true;
                starPop.kick(10);
                return true;
            }
            if (overChip(mouseX, mouseY) && button == InputConstants.MOUSE_BUTTON_LEFT) {
                bindListening = !bindListening;
                press.kick(3);
                return true;
            }
            if (overEdit(mouseX, mouseY) && button == InputConstants.MOUSE_BUTTON_LEFT) {
                if (script != null) editScript.accept(script);
                return true;
            }
            if (overChevron(mouseX, mouseY) && button == InputConstants.MOUSE_BUTTON_LEFT) {
                setExpanded(!expanded);
                return true;
            }
            if (popovers != null && overChip(mouseX, mouseY) && button == InputConstants.MOUSE_BUTTON_RIGHT) {
                bindListening = false;
                popovers.toggle(new SettingsPopover(this, "", java.util.List.of(
                    new SettingsPopover.Entry(module.bind, () -> true),
                    new SettingsPopover.Entry(module.bindMode, () -> true, true)), mouseX, mouseY));
                return true;
            }
            if (button == InputConstants.MOUSE_BUTTON_LEFT) {
                module.toggle();
                GuiPrefs.touch(module);
                press.kick(5);
                return true;
            }

            if (button == InputConstants.MOUSE_BUTTON_RIGHT) {
                press.kick(3);
                openMenu(mouseX, mouseY);
                return true;
            }

            return false;
        }

        if (expand.get() < 0.9f) return false;

        for (int i = 0; i < related.size(); i++) {
            float[] b = relatedBounds;
            if (b[i * 4 + 2] > 0 && mouseX >= b[i * 4] && mouseX < b[i * 4] + b[i * 4 + 2] && mouseY >= b[i * 4 + 1] && mouseY < b[i * 4 + 1] + b[i * 4 + 3]) {
                if (button == InputConstants.MOUSE_BUTTON_LEFT) openModule.accept(related.get(i));
                return true;
            }
        }

        boolean used = false;
        for (int i = 0; i < components.size(); i++) {
            if (visibility.get(i).get() < 0.99f) continue;
            used |= components.get(i).mouseClicked(mouseX, mouseY, button);
        }

        if (used) GuiPrefs.touch(module);
        return used;
    }

    void mouseReleased(float mouseX, float mouseY, int button) {
        for (Component<?> component : components) component.mouseReleased(mouseX, mouseY, button);
    }

    boolean mouseScrolled(float mouseX, float mouseY, double amount) {
        if (expand.get() < 0.9f || !isOver(mouseX, mouseY)) return false;
        for (int i = 0; i < components.size(); i++) {
            if (visibility.get(i).get() >= 0.99f && components.get(i).mouseScrolled(mouseX, mouseY, amount)) {
                GuiPrefs.touch(module);
                return true;
            }
        }
        return false;
    }

    boolean keyPressed(int key) {
        if (bindListening) {
            bindListening = false;
            if (key == InputConstants.KEY_DELETE || key == InputConstants.KEY_BACKSPACE) module.bind.set(dev.core.module.setting.KeybindSetting.NONE);
            else if (key != InputConstants.KEY_ESCAPE) module.bind.set(key);
            if (key != InputConstants.KEY_ESCAPE) GuiPrefs.touch(module);
            press.kick(4);
            return true;
        }
        for (Component<?> component : components) {
            if (component.isCapturingKeys()) return component.keyPressed(key);
        }

        return false;
    }

    boolean charTyped(int codepoint) {
        for (Component<?> component : components) {
            if (component.isCapturingKeys()) return component.charTyped(codepoint);
        }
        return false;
    }

    void clickedAnywhere(float mouseX, float mouseY) {
        if (bindListening && !overChip(mouseX, mouseY)) bindListening = false;
        for (Component<?> component : components) {
            if (component.isCapturingKeys() && !component.contains(mouseX, mouseY)) component.cancelInput();
        }
    }

    void cancelInput() {
        for (Component<?> component : components) component.cancelInput();
    }

    boolean isCapturingKeys() {
        if (bindListening) return true;
        for (Component<?> component : components) {
            if (component.isCapturingKeys()) return true;
        }

        return false;
    }
}


















package dev.ui.clickgui;

import com.google.gson.JsonObject;
import com.mojang.blaze3d.platform.InputConstants;
import dev.core.module.Module;
import dev.core.module.presets.ModulePresets;
import dev.gfx.canvas.Renderer2D;
import dev.lib.Color;
import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.GuiPrefs;
import dev.ui.kit.Lang;
import dev.ui.kit.Notifier;
import dev.ui.kit.Spring;
import dev.ui.kit.Theme;
import net.minecraft.client.Minecraft;
import org.jspecify.annotations.Nullable;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/** Saved presets of one module's settings: apply, save as, rename, delete, copy and paste as a share code. */
final class PresetsPopover implements Popover {
    private static final float WIDTH = 260;
    private static final float PADDING = 10;
    private static final float TITLE = 26;
    private static final float ROW = 24;
    private static final float FIELD = 26;
    private static final float RADIUS = 8;
    private static final int MAX_ROWS = 8;
    private static final long CONFIRM_MS = 3000;

    private final Object owner;
    private final Module module;
    private final Notifier notifier;
    private final float anchorX;
    private final float anchorY;
    private final Map<String, Animation> hovers = new HashMap<>();
    private final Map<String, Animation> buttonHovers = new HashMap<>();
    private final Animation fieldFocus = new Animation(0);
    private final Spring nudge = new Spring(0);
    private List<String> presets;
    private String field = "";
    private boolean focused;
    private @Nullable String renaming;
    private @Nullable String pendingDelete;
    private long pendingAt;
    private int scroll;
    private float x;
    private float y;
    private float height;
    private final List<float[]> hits = new ArrayList<>();
    private final List<Runnable> hitActions = new ArrayList<>();

    PresetsPopover(Object owner, Module module, Notifier notifier, float anchorX, float anchorY) {
        this.owner = owner;
        this.module = module;
        this.notifier = notifier;
        this.anchorX = anchorX;
        this.anchorY = anchorY;
        this.presets = ModulePresets.list(module);
    }

    @Override
    public Object owner() {
        return owner;
    }

    boolean isCapturingKeys() {
        return focused;
    }

    private void refresh() {
        presets = ModulePresets.list(module);
        scroll = Math.clamp(scroll, 0, Math.max(0, presets.size() - MAX_ROWS));
    }

    private float listHeight() {
        return Math.max(1, Math.min(MAX_ROWS, presets.size())) * ROW;
    }

    @Override
    public void render(GuiContext context, float open) {
        Renderer2D r = context.renderer;
        if (pendingDelete != null && System.currentTimeMillis() - pendingAt > CONFIRM_MS) pendingDelete = null;
        hits.clear();
        hitActions.clear();
        height = TITLE + FIELD + 8 + listHeight() + 8 + ROW + PADDING - 2;
        x = Math.min(anchorX + 8, context.screenWidth - WIDTH - 6);
        y = Math.max(6, Math.min(anchorY - 10, context.screenHeight - height - 6));

        float eased = Animation.easeOutCubic(open);
        float grow = Animation.easeOutBack(open);
        r.pushAlpha(Math.min(1, open * 1.8f));
        r.push();
        float s = 0.85f + 0.15f * grow;
        float px = Math.clamp(anchorX, x, x + WIDTH);
        float py = Math.clamp(anchorY, y, y + height);
        r.translate(px, py);
        r.scale(s, s);
        r.translate(-px, -py);
        r.shadow(x, y + 6, WIDTH, height, RADIUS, 18, Color.multiplyAlpha(0xB0000000, eased));
        r.rect(x, y, WIDTH, height, RADIUS, Theme.POPOVER);
        String title = Lang.tr("Presets") + "  ·  " + module.name;
        r.text(Theme.MEDIUM, Theme.MEDIUM.trim(title, Theme.LABEL_SIZE, WIDTH - PADDING * 2), x + PADDING + 2, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + TITLE / 2 + 1), Theme.LABEL_SIZE, Theme.TEXT);

        boolean allowed = context.hoverAllowed || isOver(context.mouseX, context.mouseY);
        allowed &= open > 0.9f;

        // name field + save / rename button
        float fy = y + TITLE;
        String action = renaming != null ? Lang.tr("Rename") : Lang.tr("Save as");
        float bw = Theme.MEDIUM.width(action, Theme.DESCRIPTION_SIZE) + 18;
        float fw = WIDTH - PADDING * 2 - bw - 6;
        float focus = context.animate(fieldFocus, focused ? 1 : 0, 1.5f);
        r.rect(x + PADDING, fy, fw, FIELD - 4, 6, Theme.FIELD);
        r.outline(x + PADDING, fy, fw, FIELD - 4, 6, 1, Color.lerp(Theme.FIELD_BORDER, context.theme.accent(0.8f), focus));
        float tx = x + PADDING + 7;
        float ty = Theme.textY(Theme.REGULAR, Theme.LABEL_SIZE, fy + (FIELD - 4) / 2);
        if (field.isEmpty() && !focused) {
            r.text(Theme.REGULAR, renaming != null ? Lang.tr("New name") : Lang.tr("Preset name"), tx, ty, Theme.LABEL_SIZE, Theme.MUTED);
        } else {
            String shown = field;
            while (Theme.REGULAR.width(shown, Theme.LABEL_SIZE) > fw - 16 && shown.length() > 1) shown = shown.substring(1);
            r.text(Theme.REGULAR, shown, tx, ty, Theme.LABEL_SIZE, Theme.TEXT);
            if (focused && (System.currentTimeMillis() / 500) % 2 == 0) {
                float cx = tx + Theme.REGULAR.width(shown, Theme.LABEL_SIZE) + 1;
                r.rect(cx, fy + 6, 1, FIELD - 16, context.theme.accent);
            }
        }
        hit(x + PADDING, fy, fw, FIELD - 4, () -> focused = true);
        button(context, r, "save", action, x + WIDTH - PADDING - bw, fy, bw, FIELD - 4, allowed, true, this::submit);

        // presets
        float ly = fy + FIELD + 4;
        r.rect(x + PADDING, ly - 2, WIDTH - PADDING * 2, 1, Theme.CARD_BORDER);
        ly += 4;
        if (presets.isEmpty()) {
            r.text(Theme.REGULAR, Lang.tr("No presets yet, name one and save"), x + PADDING + 2, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, ly + ROW / 2),
                Theme.DESCRIPTION_SIZE, Theme.MUTED);
        }
        float shake = context.spring(nudge, 0, 700, 12);
        int end = Math.min(presets.size(), scroll + MAX_ROWS);
        for (int i = scroll; i < end; i++) {
            String name = presets.get(i);
            float rowY = ly + (i - scroll) * ROW;
            boolean over = allowed && context.mouseX >= x + 4 && context.mouseX < x + WIDTH - 4 && context.mouseY >= rowY && context.mouseY < rowY + ROW;
            float hover = context.animate(hovers.computeIfAbsent(name, k -> new Animation(0)), over ? 1 : 0, 1.3f);
            float shown = Animation.easeOutCubic(Animation.stagger(open, 0.1f + (i - scroll) * 0.04f, 0.5f));
            boolean deleting = name.equals(pendingDelete);
            r.push();
            r.translate((1 - shown) * 8 + (deleting ? shake : 0), 0);
            r.pushAlpha(shown);
            if (hover > 0.01f) r.rect(x + 4, rowY + 1, WIDTH - 8, ROW - 2, 7, Color.multiplyAlpha(0x08FFFFFF, hover));
            if (deleting) r.rect(x + 4, rowY + 1, WIDTH - 8, ROW - 2, 7, Color.multiplyAlpha(Theme.ERROR, 0.08f));
            float cy = rowY + ROW / 2;
            float right = x + WIDTH - PADDING;
            if (hover > 0.05f || deleting) {
                r.pushAlpha(Math.max(hover, deleting ? 1 : 0));
                right = link(context, r, "del:" + name, deleting ? Lang.tr("Sure?") : Lang.tr("Delete"), right, cy, allowed, true, () -> delete(name));
                right = link(context, r, "ren:" + name, Lang.tr("Rename"), right - 8, cy, allowed, false, () -> {
                    renaming = name;
                    field = name;
                    focused = true;
                });
                right = link(context, r, "cp:" + name, Lang.tr("Copy"), right - 8, cy, allowed, false, () -> copy(name));
                r.popAlpha();
                right -= 8;
            }
            float textX = x + PADDING + 2 + hover * 2;
            String label = Theme.MEDIUM.trim(name, Theme.LABEL_SIZE, right - textX);
            r.text(Theme.MEDIUM, label, textX, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, cy), Theme.LABEL_SIZE, Color.lerp(Theme.LABEL, Theme.TEXT, hover));
            r.popAlpha();
            r.pop();
            hit(x + 4, rowY, right - x - 4, ROW, () -> apply(name));
        }
        if (presets.size() > MAX_ROWS) {
            float track = listHeight();
            float thumb = track * MAX_ROWS / presets.size();
            float at = (track - thumb) * scroll / (presets.size() - MAX_ROWS);
            r.rect(x + WIDTH - 5, ly + at, 2, thumb, 1, Theme.TRACK);
        }

        // copy current / paste
        float by = ly + listHeight() + 4;
        r.rect(x + PADDING, by - 2, WIDTH - PADDING * 2, 1, Theme.CARD_BORDER);
        float half = (WIDTH - PADDING * 2 - 6) / 2;
        button(context, r, "copycur", Lang.tr("Copy current"), x + PADDING, by + 4, half, ROW - 4, allowed, false, () -> {
            String code = ModulePresets.export(module, null);
            if (code != null) Minecraft.getInstance().keyboardHandler.setClipboard(code);
            notifier.notify(Lang.format("Copied the settings of %s", module.name), false);
        });
        button(context, r, "paste", Lang.tr("Paste"), x + PADDING + half + 6, by + 4, half, ROW - 4, allowed, false, this::paste);

        r.pop();
        r.popAlpha();
    }

    private void hit(float hx, float hy, float w, float h, Runnable action) {
        hits.add(new float[] { hx, hy, w, h });
        hitActions.add(action);
    }

    private void button(GuiContext context, Renderer2D r, String id, String label, float bx, float by, float w, float h, boolean allowed, boolean accent, Runnable action) {
        boolean over = allowed && context.mouseX >= bx && context.mouseX < bx + w && context.mouseY >= by && context.mouseY < by + h;
        float hover = context.animate(buttonHovers.computeIfAbsent(id, k -> new Animation(0)), over ? 1 : 0, 1.4f);
        int fill = accent ? context.theme.accent(0.75f + 0.25f * hover) : Color.lerp(Theme.FIELD, 0x1AFFFFFF, hover);
        r.rect(bx, by, w, h, 6, fill);
        float tw = Theme.MEDIUM.width(label, Theme.DESCRIPTION_SIZE);
        r.text(Theme.MEDIUM, label, bx + (w - tw) / 2, Theme.textY(Theme.MEDIUM, Theme.DESCRIPTION_SIZE, by + h / 2), Theme.DESCRIPTION_SIZE,
            accent ? context.theme.onAccent() : Color.lerp(Theme.LABEL, Theme.TEXT, hover));
        hit(bx, by, w, h, action);
    }

    private float link(GuiContext context, Renderer2D r, String id, String label, float right, float cy, boolean allowed, boolean danger, Runnable action) {
        float w = Theme.MEDIUM.width(label, Theme.HINT_SIZE + 0.5f);
        float lx = right - w;
        boolean over = allowed && context.mouseX >= lx - 3 && context.mouseX < right + 3 && Math.abs(context.mouseY - cy) < 8;
        float hover = context.animate(buttonHovers.computeIfAbsent(id, k -> new Animation(0)), over ? 1 : 0, 1.6f);
        int base = danger ? Color.multiplyAlpha(Theme.ERROR, 0.75f) : Theme.MUTED;
        r.text(Theme.MEDIUM, label, lx, Theme.textY(Theme.MEDIUM, Theme.HINT_SIZE + 0.5f, cy), Theme.HINT_SIZE + 0.5f, Color.lerp(base, danger ? Theme.ERROR : Theme.TEXT, hover));
        hit(lx - 3, cy - 8, w + 6, 16, action);
        return lx;
    }

    private void submit() {
        String name = ModulePresets.cleanName(field);
        if (name.isEmpty()) {
            focused = true;
            nudge.kick(60);
            return;
        }
        if (renaming != null) {
            if (ModulePresets.rename(module, renaming, name)) notifier.notify(Lang.format("Renamed the preset to %s", name), false);
            else notifier.notify(Lang.tr("A preset with that name already exists"), true);
            renaming = null;
        } else {
            boolean replaced = ModulePresets.exists(module, name);
            if (ModulePresets.save(module, name)) notifier.notify(Lang.format(replaced ? "Updated the preset %s" : "Saved the preset %s", name), false);
            else notifier.notify(Lang.tr("Could not save the preset"), true);
        }
        field = "";
        focused = false;
        refresh();
    }

    private void apply(String name) {
        if (ModulePresets.apply(module, name)) {
            GuiPrefs.touch(module);
            notifier.notify(Lang.format("Applied the preset %s", name), false);
        }
    }

    private void delete(String name) {
        if (!name.equals(pendingDelete)) {
            pendingDelete = name;
            pendingAt = System.currentTimeMillis();
            nudge.kick(60);
            return;
        }
        pendingDelete = null;
        if (ModulePresets.delete(module, name)) notifier.notify(Lang.format("Deleted the preset %s", name), false);
        if (name.equals(renaming)) {
            renaming = null;
            field = "";
        }
        refresh();
    }

    private void copy(String name) {
        String code = ModulePresets.export(module, name);
        if (code == null) return;
        Minecraft.getInstance().keyboardHandler.setClipboard(code);
        notifier.notify(Lang.format("Copied the preset %s", name), false);
    }

    private void paste() {
        String clip = Minecraft.getInstance().keyboardHandler.getClipboard();
        JsonObject json = ModulePresets.decode(clip);
        if (json == null) {
            notifier.notify(Lang.tr("The clipboard has no preset"), true);
            return;
        }
        String target = json.get("module").getAsString();
        if (!target.equalsIgnoreCase(module.name)) {
            notifier.notify(Lang.format("This preset is for %s", target), true);
            return;
        }
        ModulePresets.Import result = ModulePresets.importCode(module, clip, true);
        if (result == null) return;
        String name = ModulePresets.uniqueName(module, result.name() != null ? result.name() : Lang.tr("Imported"));
        ModulePresets.saveRaw(module, name, result.settings());
        GuiPrefs.touch(module);
        refresh();
        if (result.skipped().isEmpty()) notifier.notify(Lang.format("Pasted the preset as %s", name), false);
        else notifier.notify(Lang.format("Pasted as %s, skipped %d unknown", name, result.skipped().size()), false);
    }

    void keyPressed(int key, boolean control) {
        if (!focused) return;
        switch (key) {
            case InputConstants.KEY_ESCAPE -> {
                focused = false;
                renaming = null;
                field = "";
            }
            case InputConstants.KEY_RETURN, InputConstants.KEY_NUMPADENTER -> submit();
            case InputConstants.KEY_BACKSPACE -> {
                if (!field.isEmpty()) field = control ? "" : field.substring(0, field.offsetByCodePoints(field.length(), -1));
            }
            case InputConstants.KEY_V -> {
                if (control) {
                    String clip = Minecraft.getInstance().keyboardHandler.getClipboard().replaceAll("[\\r\\n\\t]", " ");
                    field = ModulePresets.cleanName(field + clip);
                }
            }
            default -> {
            }
        }
    }

    void charTyped(int codepoint) {
        if (!focused || field.codePointCount(0, field.length()) >= ModulePresets.MAX_NAME) return;
        field += new String(Character.toChars(codepoint));
    }

    @Override
    public boolean mouseScrolled(float mouseX, float mouseY, double amount) {
        if (!isOver(mouseX, mouseY)) return false;
        scroll = Math.clamp(scroll - (int) Math.signum(amount), 0, Math.max(0, presets.size() - MAX_ROWS));
        return true;
    }

    @Override
    public boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;
        if (button != InputConstants.MOUSE_BUTTON_LEFT) return true;
        boolean wasFocused = focused;
        focused = false;
        for (int i = hits.size() - 1; i >= 0; i--) {
            float[] h = hits.get(i);
            if (mouseX >= h[0] && mouseX < h[0] + h[2] && mouseY >= h[1] && mouseY < h[1] + h[3]) {
                Runnable action = hitActions.get(i);
                if (i == 1 && wasFocused) focused = true; // the save button keeps the field state for submit
                action.run();
                return true;
            }
        }
        return true;
    }

    @Override
    public boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + WIDTH && mouseY >= y && mouseY < y + height;
    }
}















package dev.ui.clickgui;

import dev.game.net.proxy.ProxyEntry;
import dev.game.net.proxy.ProxyTester;
import dev.game.net.proxy.Proxies;
import dev.ui.kit.Lang;
import net.minecraft.client.Minecraft;
import net.minecraft.client.gui.GuiGraphicsExtractor;
import net.minecraft.client.gui.components.Button;
import net.minecraft.client.gui.components.CycleButton;
import net.minecraft.client.gui.components.EditBox;
import net.minecraft.client.gui.components.ObjectSelectionList;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.client.input.KeyEvent;
import net.minecraft.client.input.MouseButtonEvent;
import net.minecraft.network.chat.Component;
import org.jspecify.annotations.Nullable;

import java.util.List;
import java.util.Locale;
import java.util.function.IntPredicate;

/** Proxy manager drawn with plain vanilla widgets: saved list on the left, editor on the right. */
public class ProxyScreen extends Screen {
    private static final int GREEN = 0xFF5BD178;
    private static final int YELLOW = 0xFFF2C94C;
    private static final int ERROR = 0xFFFF6B6B;
    private static final int LABEL = 0xFFA0A0A0;
    private static final int WIDTH = 460;
    private static final int LEFT = 216;
    private static final int RIGHT_X = 232;
    private static final int RIGHT = WIDTH - RIGHT_X;
    private static final int TOP = 80;
    private static String testTarget = "mc.hypixel.net:25565";

    private final @Nullable Screen parent;
    private @Nullable ProxyEntry editing;
    private ProxyEntry.Type type = ProxyEntry.Type.SOCKS5;
    private final EditBox name = box("Name", 32, c -> c >= 32 && c != 127);
    private final EditBox host = box("Host", 255, c -> c > 32 && c < 127);
    private final EditBox port = box("Port", 5, c -> c >= '0' && c <= '9');
    private final EditBox user = box("Login", 255, c -> c > 32 && c != 127);
    private final EditBox pass = box("Password", 255, c -> c >= 32 && c != 127);
    private final EditBox target = box("host:port", 255, c -> c > 32 && c < 127);
    private @Nullable CycleButton<ProxyEntry.Type> typeButton;
    private @Nullable Button enabledButton;
    private @Nullable Button pingsButton;
    private @Nullable Button deleteButton;
    private @Nullable ProxyList list;
    private String message = "";
    private int messageColor = LABEL;
    private volatile String testResult = "";
    private volatile int testColor = LABEL;

    public ProxyScreen(@Nullable Screen parent) {
        super(Component.literal(Lang.tr("Proxy")));
        this.parent = parent;
        port.setValue("1080");
        ProxyEntry sel = Proxies.selected();
        if (sel != null) edit(sel);
        net.minecraft.client.multiplayer.ServerData current = Minecraft.getInstance().getCurrentServer();
        if (current != null) testTarget = current.ip;
        target.setValue(testTarget);
    }

    public static String buttonLabel() {
        ProxyEntry active = Proxies.active();
        return Lang.tr("Proxy") + ": " + (active == null ? "§7" + Lang.tr("off") : "§a" + active.label());
    }

    private static String tr(String s) {
        return Lang.tr(s);
    }

    private EditBox box(String hint, int max, IntPredicate allowed) {
        EditBox b = new EditBox(font, 0, 0, 100, 20, Component.literal(Lang.tr(hint)));
        b.setMaxLength(max);
        b.setHint(Component.literal(Lang.tr(hint)));
        b.setResponder(s -> {
            StringBuilder sb = new StringBuilder(s.length());
            s.codePoints().filter(allowed).forEach(sb::appendCodePoint);
            String clean = sb.toString();
            if (!clean.equals(s)) b.setValue(clean);
        });
        return b;
    }

    private static void place(EditBox b, int x, int y, int w) {
        b.setX(x);
        b.setY(y);
        b.setWidth(w);
    }

    private void edit(ProxyEntry p) {
        editing = p;
        type = p.type;
        if (typeButton != null) typeButton.setValue(type);
        name.setValue(p.name);
        host.setValue(p.host);
        port.setValue(String.valueOf(p.port));
        user.setValue(p.username);
        pass.setValue(p.password);
    }

    @Override
    protected void init() {
        int x = width / 2 - WIDTH / 2;
        int rx = x + RIGHT_X;

        enabledButton = addRenderableWidget(Button.builder(Component.empty(), b -> {
            if (!Proxies.enabled() && Proxies.selected() == null) {
                say(tr("Pick or save a proxy first"), ERROR);
            } else {
                Proxies.setEnabled(!Proxies.enabled());
                message = "";
            }
            updateLabels();
        }).bounds(x, 42, 150, 20).build());
        pingsButton = addRenderableWidget(Button.builder(Component.empty(), b -> {
            Proxies.setUsePings(!Proxies.usePings());
            updateLabels();
        }).bounds(x + 154, 42, 170, 20).build());
        addRenderableWidget(Button.builder(Component.literal(tr("Import")), b -> importClipboard())
            .bounds(x + WIDTH - 100, 42, 100, 20).build());

        int listBottom = height - 34;
        list = new ProxyList(minecraft, LEFT, Math.max(40, listBottom - TOP), x, TOP);
        list.refresh();
        addRenderableWidget(list);

        int fy = TOP;
        int typeWidth = 80;
        place(name, rx, fy, RIGHT - typeWidth - 4);
        addRenderableWidget(name);
        typeButton = addRenderableWidget(CycleButton.builder((ProxyEntry.Type t) -> Component.literal(t.name()), type)
            .withValues(ProxyEntry.Type.values())
            .displayOnlyValue()
            .create(rx + RIGHT - typeWidth, fy, typeWidth, 20, Component.literal(tr("Type")), (b, v) -> type = v));
        fy += 24;
        int portWidth = 66;
        place(host, rx, fy, RIGHT - portWidth - 4);
        place(port, rx + RIGHT - portWidth, fy, portWidth);
        addRenderableWidget(host);
        addRenderableWidget(port);
        fy += 24;
        int half = (RIGHT - 4) / 2;
        place(user, rx, fy, half);
        place(pass, rx + half + 4, fy, RIGHT - half - 4);
        addRenderableWidget(user);
        addRenderableWidget(pass);
        fy += 24;
        addRenderableWidget(Button.builder(Component.literal(tr("Save")), b -> save()).bounds(rx, fy, half, 20).build());
        addRenderableWidget(Button.builder(Component.literal(tr("New")), b -> {
            editing = null;
            type = ProxyEntry.Type.SOCKS5;
            if (typeButton != null) typeButton.setValue(type);
            name.setValue("");
            host.setValue("");
            port.setValue("1080");
            user.setValue("");
            pass.setValue("");
            setFocused(name);
        }).bounds(rx + half + 4, fy, RIGHT - half - 4, 20).build());
        fy += 24 + 14;
        int testWidth = 66;
        place(target, rx, fy, RIGHT - testWidth - 4);
        addRenderableWidget(target);
        addRenderableWidget(Button.builder(Component.literal(tr("Test")), b -> test())
            .bounds(rx + RIGHT - testWidth, fy, testWidth, 20).build());

        int by = height - 28;
        deleteButton = addRenderableWidget(Button.builder(Component.literal(tr("Delete")), b -> {
            ProxyEntry e = list.getSelected() == null ? null : list.getSelected().proxy;
            if (e == null) return;
            Proxies.remove(e);
            if (editing == e) editing = null;
            say(Lang.format("Removed %s", e.label()), LABEL);
            list.refresh();
        }).bounds(width / 2 - 154, by, 150, 20).build());
        addRenderableWidget(Button.builder(Component.literal(tr("Back")), b -> onClose())
            .bounds(width / 2 + 4, by, 150, 20).build());
        updateLabels();
    }

    private void updateLabels() {
        if (enabledButton != null) enabledButton.setMessage(Component.literal(tr("Proxy") + ": " + (Proxies.enabled() ? "§a" + tr("on") : "§7" + tr("off"))));
        if (pingsButton != null) pingsButton.setMessage(Component.literal(tr("Use for pings") + ": " + (Proxies.usePings() ? "§a" + tr("on") : "§7" + tr("off"))));
        if (deleteButton != null) deleteButton.active = list != null && list.getSelected() != null;
    }

    @Override
    public void tick() {
        updateLabels();
    }

    @Override
    public boolean keyPressed(KeyEvent event) {
        if (event.key() == 257 || event.key() == 335) {
            if (target.isFocused()) {
                test();
                return true;
            }
            if (name.isFocused() || host.isFocused() || port.isFocused() || user.isFocused() || pass.isFocused()) {
                save();
                return true;
            }
        }
        return super.keyPressed(event);
    }

    @Override
    public void extractRenderState(GuiGraphicsExtractor g, int mouseX, int mouseY, float partialTick) {
        super.extractRenderState(g, mouseX, mouseY, partialTick);
        int x = width / 2 - WIDTH / 2;
        int rx = x + RIGHT_X;
        g.centeredText(font, tr("Proxy manager"), width / 2, 12, 0xFFFFFFFF);
        ProxyEntry active = Proxies.active();
        String state = active == null ? tr("Direct connection") : tr("Through") + " " + active.label() + " (" + active.type + ")";
        g.centeredText(font, fit(message.isEmpty() ? state : message, WIDTH),
            width / 2, 26, message.isEmpty() ? (active == null ? LABEL : GREEN) : messageColor);
        g.text(font, tr("Saved proxies"), x, TOP - 11, LABEL);
        g.text(font, fit(editing == null ? tr("New proxy") : tr("Editing") + " " + editing.label(), RIGHT), rx, TOP - 11, LABEL);
        g.text(font, tr("Test through the proxy to"), rx, TOP + 24 * 4 + 3, LABEL);
        String result = testResult;
        if (!result.isEmpty()) g.text(font, fit(result, RIGHT), rx, TOP + 24 * 5 + 18, testColor);
        if (list != null && list.children().isEmpty()) {
            g.centeredText(font, fit(tr("No proxies yet: fill the fields and press Save"), LEFT - 8), x + LEFT / 2, TOP + 20, 0xFF808080);
        }
    }

    private String fit(String s, int max) {
        if (font.width(s) <= max) return s;
        return font.plainSubstrByWidth(s, max - font.width("...")) + "...";
    }

    @Override
    public void onClose() {
        minecraft.gui.setScreen(parent);
    }

    private void importClipboard() {
        String text = minecraft.keyboardHandler.getClipboard();
        int added = 0;
        for (String raw : text.split("[\\r\\n,; ]+")) {
            ProxyEntry e = parseLine(raw.trim());
            if (e == null) continue;
            boolean dup = false;
            for (ProxyEntry o : Proxies.all()) {
                if (o.host.equalsIgnoreCase(e.host) && o.port == e.port && o.username.equals(e.username)) dup = true;
            }
            if (dup) continue;
            Proxies.put(null, e);
            added++;
        }
        if (added == 0) say(tr("No new proxies in the clipboard"), ERROR);
        else say(Lang.format("Imported %s proxies", String.valueOf(added)), GREEN);
        if (list != null) list.refresh();
    }

    private @Nullable ProxyEntry parseLine(String line) {
        if (line.isEmpty()) return null;
        ProxyEntry.Type t = type;
        int scheme = line.indexOf("://");
        if (scheme > 0) {
            t = ProxyEntry.parseType(line.substring(0, scheme));
            line = line.substring(scheme + 3);
        }
        String login = "";
        String password = "";
        int at = line.lastIndexOf('@');
        if (at >= 0) {
            String auth = line.substring(0, at);
            line = line.substring(at + 1);
            int c = auth.indexOf(':');
            login = c < 0 ? auth : auth.substring(0, c);
            password = c < 0 ? "" : auth.substring(c + 1);
        }
        String[] parts = line.split(":");
        if (parts.length < 2) return null;
        int port;
        try {
            port = Integer.parseInt(parts[1].trim());
        } catch (NumberFormatException ex) {
            return null;
        }
        if (parts.length >= 4 && login.isEmpty()) {
            login = parts[2];
            password = parts[3];
        }
        ProxyEntry e = new ProxyEntry("", t, parts[0].trim(), port, login, password);
        return e.valid() ? e : null;
    }

    private void say(String text, int color) {
        message = text;
        messageColor = color;
    }

    private @Nullable ProxyEntry fromFields() {
        int p;
        try {
            p = Integer.parseInt(port.getValue().trim());
        } catch (NumberFormatException e) {
            p = 0;
        }
        ProxyEntry e = new ProxyEntry(name.getValue().trim(), type, host.getValue().trim(), p, user.getValue().trim(), pass.getValue());
        return e.valid() ? e : null;
    }

    private void save() {
        ProxyEntry e = fromFields();
        if (e == null) {
            say(tr("Fill the host and a port from 1 to 65535"), ERROR);
            return;
        }
        Proxies.put(editing, e);
        edit(e);
        say(tr("Saved") + " " + e.label(), GREEN);
        if (list != null) list.refresh();
    }

    private void test() {
        ProxyEntry e = fromFields();
        if (e == null) {
            testResult = tr("Fill the host and a port from 1 to 65535");
            testColor = ERROR;
            return;
        }
        testTarget = target.getValue().trim().isEmpty() ? "mc.hypixel.net:25565" : target.getValue().trim();
        testResult = tr("Testing...");
        testColor = YELLOW;
        ProxyTester.test(e, testTarget, res -> minecraft.execute(() -> {
            testResult = res.ok() ? "OK  " + res.message() : res.message();
            testColor = res.ok() ? GREEN : ERROR;
        }));
    }

    private class ProxyList extends ObjectSelectionList<ProxyRow> {
        ProxyList(Minecraft mc, int width, int height, int x, int y) {
            super(mc, width, height, y, 18);
            setX(x);
        }

        void refresh() {
            ProxyEntry sel = Proxies.selected();
            String selKey = sel == null ? null : sel.name.toLowerCase(Locale.ROOT);
            clearEntries();
            ProxyRow select = null;
            List<ProxyEntry> all = Proxies.all();
            for (ProxyEntry p : all) {
                ProxyRow r = new ProxyRow(p);
                addEntry(r);
                if (p.name.toLowerCase(Locale.ROOT).equals(selKey)) select = r;
            }
            setSelected(select);
        }

        @Override
        public int getRowWidth() {
            return LEFT - 14;
        }

        @Override
        protected int scrollBarX() {
            return getRight() - 6;
        }
    }

    private class ProxyRow extends ObjectSelectionList.Entry<ProxyRow> {
        final ProxyEntry proxy;

        ProxyRow(ProxyEntry proxy) {
            this.proxy = proxy;
        }

        @Override
        public Component getNarration() {
            return Component.literal(proxy.label());
        }

        @Override
        public void extractContent(GuiGraphicsExtractor g, int mouseX, int mouseY, boolean hovered, float partialTick) {
            String typeName = proxy.type.name();
            int tw = font.width(typeName);
            ProxyEntry sel = Proxies.selected();
            boolean selected = sel != null && sel.name.equalsIgnoreCase(proxy.name);
            int mark = Proxies.enabled() ? GREEN : YELLOW;
            int y = getContentYMiddle() - 4;
            g.text(font, fit(proxy.label(), getContentWidth() - tw - 12), getContentX() + 2, y, 0xFFFFFFFF);
            g.text(font, typeName, getContentRight() - tw - 2, y, selected ? mark : 0xFF808080);
        }

        @Override
        public boolean mouseClicked(MouseButtonEvent event, boolean doubleClick) {
            list.setSelected(this);
            Proxies.select(proxy);
            edit(proxy);
            say(tr("Selected") + " " + proxy.label(), GREEN);
            return true;
        }
    }
}















package dev.ui.clickgui;

import dev.ui.kit.Animation;
import dev.ui.kit.GuiPrefs;
import dev.ui.kit.Icons;
import dev.ui.kit.Lang;
import dev.ui.kit.Spring;
import dev.ui.kit.TextSwap;
import dev.ui.kit.Theme;
import dev.boot.Alive;
import dev.core.event.game.KeyAction;
import dev.core.event.game.KeyEvent;
import dev.core.event.render.RenderOverlayEvent;
import dev.core.module.Module;
import dev.features.visuals.screen.ClickGui;
import dev.core.event.bus.EventHandler;
import dev.core.event.bus.EventPriority;
import dev.lib.Color;
import dev.gfx.canvas.Icon;
import dev.gfx.canvas.Renderer2D;
import net.minecraft.client.Minecraft;

import java.util.ArrayList;
import java.util.List;

public final class RadialMenu {
    private static final int MAX_ITEMS = 8;
    private static final float RING = 78;
    private static final float BUBBLE = 21;
    private static final float PANEL = RING + 36;
    private static final float REACH = 60;
    private static final float DEAD_ZONE = 14;

    private static RadialMenu instance;

    private final ClickGui module;
    private final List<Module> items = new ArrayList<>();
    private final List<Animation> hovers = new ArrayList<>();
    private final Animation open = new Animation(0);
    private final Spring pick = new Spring(0);
    private final Animation arcShown = new Animation(0);
    private final Animation named = new Animation(0);
    private final TextSwap name = new TextSwap();
    private final TextSwap action = new TextSwap();
    private float arcAt = Float.NaN;
    private boolean held;
    private float pointerX;
    private float pointerY;
    private int selected = -1;
    private float time;
    private long lastFrame;

    private RadialMenu(ClickGui module) {
        this.module = module;
        for (int i = 0; i < MAX_ITEMS; i++) hovers.add(new Animation(0));
    }

    public static void install(ClickGui module) {
        if (instance != null) Alive.EVENT_BUS.unsubscribe(instance);
        instance = new RadialMenu(module);
        Alive.EVENT_BUS.subscribe(instance);
    }

    public static boolean capture(double dx, double dy) {
        RadialMenu menu = instance;
        if (menu == null || !menu.held) return false;
        float scale = 0.35f;
        menu.pointerX += (float) dx * scale;
        menu.pointerY += (float) dy * scale;
        float length = (float) Math.hypot(menu.pointerX, menu.pointerY);
        if (length > REACH) {
            menu.pointerX *= REACH / length;
            menu.pointerY *= REACH / length;
        }
        return true;
    }

    private void collect() {
        items.clear();
        for (Module m : GuiPrefs.favorites()) {
            if (items.size() < MAX_ITEMS && Alive.MODULES.available(m)) items.add(m);
        }
        if (items.isEmpty()) {
            for (Module m : GuiPrefs.recent()) {
                if (items.size() < MAX_ITEMS && Alive.MODULES.available(m)) items.add(m);
            }
        }
    }

    @EventHandler(priority = EventPriority.HIGH)
    private void onKey(KeyEvent event) {
        if (!module.radialKey.isBound() || !module.radialKey.matches(event.key)) return;
        Minecraft mc = Minecraft.getInstance();
        if (event.action == KeyAction.Press && !held) {
            if (mc.gui.screen() != null || mc.level == null) return;
            collect();
            held = true;
            pointerX = 0;
            pointerY = 0;
            selected = -1;
            event.setCancelled(true);
        } else if (event.action == KeyAction.Release && held) {
            held = false;
            if (selected >= 0 && selected < items.size()) {
                Module chosen = items.get(selected);
                chosen.toggle();
                GuiPrefs.touch(chosen);
                pick.kick(8);
            }
            event.setCancelled(true);
        } else if (held) {
            event.setCancelled(true);
        }
    }

    @EventHandler(priority = EventPriority.HIGH)
    private void onRender(RenderOverlayEvent event) {
        long now = System.nanoTime();
        float delta = lastFrame == 0 ? 0 : Math.min((now - lastFrame) / 1.0e9f, 0.1f);
        lastFrame = now;
        time += delta;
        if (held && Minecraft.getInstance().gui.screen() != null) held = false;
        float speed = 22 * module.animationSpeed.getFloat();
        float shown = open.update(held ? 1 : 0, delta, speed * (held ? 0.55f : 0.9f));
        if (shown <= 0.01f) return;

        Renderer2D r = event.renderer;
        float scale = module.scale.getFloat() * 1.25f / Math.max(1, r.scale());
        float centerX = r.width() / 2;
        float centerY = r.height() / 2;
        int accent = Theme.accentNow();

        int count = items.size();
        if (held) {
            float length = (float) Math.hypot(pointerX, pointerY);
            if (length < DEAD_ZONE || count == 0) {
                selected = -1;
            } else {
                double angle = Math.toDegrees(Math.atan2(pointerX, -pointerY));
                double step = 360.0 / count;
                selected = (int) Math.floorMod(Math.round(angle / step), count);
            }
        }

        float eased = Animation.easeOutBack(shown);
        r.push();
        r.translate(centerX, centerY);
        r.scale(scale * (0.85f + 0.15f * eased), scale * (0.85f + 0.15f * eased));
        r.pushAlpha(Math.min(1, shown * 1.6f));

        r.shadow(-PANEL, -PANEL + 6, PANEL * 2, PANEL * 2, PANEL, 24, 0x99000000);
        r.circle(0, 0, PANEL, Color.multiplyAlpha(Theme.POPOVER, 0.88f));
        r.circleOutline(0, 0, PANEL, 1, Theme.CARD_BORDER);

        if (count == 0) {
            r.centeredText(Theme.MEDIUM, Lang.tr("Nothing here yet"), 0, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, -7), Theme.LABEL_SIZE, Theme.LABEL);
            r.centeredText(Theme.REGULAR, Lang.tr("Star modules in the menu"), 0, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, 8), Theme.DESCRIPTION_SIZE, Theme.MUTED);
        }

        float arc = arcShown.update(selected >= 0 && count > 0 ? 1 : 0, delta, speed * 1.2f);
        if (count > 0) {
            float step = 360f / count;
            if (selected >= 0) {
                float target = selected * step;
                if (Float.isNaN(arcAt) || arc <= 0.01f) arcAt = target;
                float diff = ((target - arcAt) % 360 + 540) % 360 - 180;
                arcAt += diff * (1 - (float) Math.exp(-speed * 1.1f * delta));
            }
            if (arc > 0.01f && !Float.isNaN(arcAt)) {
                float half = (step / 2 - 6) * (0.6f + 0.4f * Animation.easeOutBack(arc));
                Icons.arc(r, 0, 0, PANEL - 6, arcAt - half, arcAt + half, 1.5f, Color.multiplyAlpha(accent, 0.55f * arc));
            }
        }

        for (int i = 0; i < count; i++) {
            Module m = items.get(i);
            double angle = Math.toRadians(i * 360.0 / count);
            float in = Animation.easeOutBack(Animation.stagger(shown, 0.08f + i * 0.04f, 0.6f));
            float distance = RING * (0.7f + 0.3f * in);
            float x = (float) Math.sin(angle) * distance;
            float y = (float) -Math.cos(angle) * distance;
            float hover = hovers.get(i).update(i == selected ? 1 : 0, delta, speed * 1.3f);
            float radius = BUBBLE * in * (1 + hover * 0.06f);
            if (radius <= 0.1f) continue;

            r.circle(x, y, radius, Color.lerp(Theme.CARD, Color.multiplyAlpha(accent, 0.18f), hover));
            Icon icon = Icons.category(m.category);
            int iconColor = Color.lerp(Theme.LABEL, accent, hover);
            r.icon(icon, x, y - 1, 12 * in, iconColor);
            if (m.isEnabled()) r.circle(x + radius * 0.62f, y - radius * 0.62f, 2.2f, accent);

            String label = Theme.REGULAR.trim(m.name, Theme.HINT_SIZE, 64);
            r.centeredText(Theme.REGULAR, label, x, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, y + radius + 9), Theme.HINT_SIZE, Color.lerp(Theme.MUTED, Theme.TEXT, hover));
        }

        if (count > 0) {
            float bump = pick.update(0, delta, 400, 14);
            float picked = named.update(selected >= 0 ? 1 : 0, delta, speed * 1.1f);
            if (selected >= 0) {
                Module m = items.get(selected);
                name.update(m.name, delta);
                action.update(Lang.tr(m.isEnabled() ? "turns off" : "turns on"), delta);
            }
            if (picked > 0.01f) {
                r.pushAlpha(picked);
                float rise = (1 - Animation.easeOutCubic(picked)) * 4;
                name.draw(r, Theme.MEDIUM, 0, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, -6 - bump + rise), Theme.LABEL_SIZE, Theme.TEXT, 0.5f);
                action.draw(r, Theme.REGULAR, 0, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, 9 + rise), Theme.DESCRIPTION_SIZE, Theme.MUTED, 0.5f);
                r.popAlpha();
            }
            if (picked < 0.99f) {
                r.centeredText(Theme.REGULAR, Lang.tr("Move the mouse to pick"), 0, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, picked * -4), Theme.DESCRIPTION_SIZE,
                    Color.multiplyAlpha(Theme.MUTED, 1 - picked));
            }
        }

        r.popAlpha();
        r.pop();
    }
}













package dev.ui.clickgui;

import dev.ui.kit.GuiContext;
import dev.ui.kit.Lang;
import dev.ui.kit.Spring;
import dev.ui.kit.TextSwap;
import dev.ui.kit.Theme;
import dev.ui.kit.Animation;
import com.mojang.blaze3d.platform.InputConstants;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;
import dev.game.rotation.RotationProfile;

import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

final class RotationCard {
    private static final float RADIUS = 10;
    private static final float GRAPH_HEIGHT = 128;
    private static final float CHIP_HEIGHT = 17;
    private static final float SLIDER_HEIGHT = 27;
    private static final float MIN_VALUE = -0.3f;
    private static final float MAX_VALUE = 1.3f;

    private record Slider(String name, String hint, float min, float max, String unit) {
    }

    private static final Slider[] SLIDERS = {
        new Slider("Duration", "How long a turn of about 90 degrees takes", 50, 1000, "ms"),
        new Slider("Distance Scale", "How much bigger turns take longer", 0, 1, ""),
        new Slider("Tracking", "How closely the aim keeps on a moving target after the turn", 0.05f, 1, ""),
        new Slider("Jitter Static", "Steady jitter, in degrees", 0, 3, "°"),
        new Slider("Jitter Dynamic", "Jitter that grows with the speed of the aim", 0, 1, ""),
    };

    private float x;
    private float y;
    private float width;
    private float graphX;
    private float graphY;
    private float graphWidth;
    private float chipsY;
    private float chipsHeight;
    private float slidersY;
    private float resetY;
    private final List<float[]> chipBounds = new ArrayList<>();
    private int draggedPoint = -1;
    private int draggedSlider = -1;
    private boolean dirty;
    private final Animation[] sliderHover = new Animation[SLIDERS.length];
    private final Animation resetHover = new Animation(0);
    private final Animation graphHover = new Animation(0);
    private final List<Animation> pointShown = new ArrayList<>();
    private final List<Animation> pointHover = new ArrayList<>();
    private final List<Animation> chipHover = new ArrayList<>();
    private final List<Spring> chipPop = new ArrayList<>();
    private final List<TextSwap> chipText = new ArrayList<>();
    private final Animation[] sliderFill = new Animation[SLIDERS.length];
    private final Spring resetPress = new Spring(0);
    private float removedX;
    private float removedY;
    private final Animation removed = new Animation(0);

    RotationCard() {
        for (int i = 0; i < SLIDERS.length; i++) sliderHover[i] = new Animation(0);
        for (int i = 0; i < SLIDERS.length; i++) sliderFill[i] = new Animation(Float.NaN);
    }

    private static RotationProfile profile() {
        return RotationProfile.get();
    }

    private float chipRowsHeight(float inner) {
        float cursorX = 0;
        int rows = 1;
        for (RotationProfile.Easing easing : profile().easings()) {
            float chip = Theme.MEDIUM.width("0 " + Lang.tr(easing.label), 8.5f) + 14;
            if (cursorX + chip > inner && cursorX > 0) {
                rows++;
                cursorX = 0;
            }
            cursorX += chip + 4;
        }
        return rows * (CHIP_HEIGHT + 4);
    }

    float height() {
        float inner = width > 0 ? width - ModuleCard.PADDING * 2 : 200;
        return ModuleCard.HEADER_HEIGHT + GRAPH_HEIGHT + 10 + chipRowsHeight(inner) + 6 + SLIDERS.length * SLIDER_HEIGHT + 26 + ModuleCard.PADDING;
    }

    private float toX(float time) {
        return graphX + time * graphWidth;
    }

    private float toY(float value) {
        return graphY + (MAX_VALUE - value) / (MAX_VALUE - MIN_VALUE) * GRAPH_HEIGHT;
    }

    private float fromX(float px) {
        return (px - graphX) / graphWidth;
    }

    private float fromY(float py) {
        return MAX_VALUE - (py - graphY) / GRAPH_HEIGHT * (MAX_VALUE - MIN_VALUE);
    }

    private float sliderValue(int i) {
        RotationProfile p = profile();
        return switch (i) {
            case 0 -> p.duration;
            case 1 -> p.distanceScale;
            case 2 -> p.tracking;
            case 3 -> p.jitterStatic;
            default -> p.jitterDynamic;
        };
    }

    private void setSlider(int i, float value) {
        RotationProfile p = profile();
        Slider s = SLIDERS[i];
        float v = Math.clamp(value, s.min, s.max);
        switch (i) {
            case 0 -> p.duration = Math.round(v / 5) * 5f;
            case 1 -> p.distanceScale = Math.round(v * 100) / 100f;
            case 2 -> p.tracking = Math.round(v * 100) / 100f;
            case 3 -> p.jitterStatic = Math.round(v * 100) / 100f;
            default -> p.jitterDynamic = Math.round(v * 100) / 100f;
        }
        dirty = true;
    }

    void render(GuiContext context, float x, float y, float width, float appear) {
        this.x = x;
        this.y = y;
        this.width = width;
        Renderer2D r = context.renderer;
        RotationProfile p = profile();
        float height = height();
        int accent = context.theme.accent;

        float eased = Animation.easeOutBack(appear);
        r.push();
        r.translate(0, (1 - eased) * 18);
        r.pushAlpha(Animation.clamp01(appear * 1.6f));
        r.rect(x, y, width, height, RADIUS, Theme.CARD);

        float textX = x + ModuleCard.PADDING;
        float inner = width - ModuleCard.PADDING * 2;
        r.text(Theme.MEDIUM, Lang.tr("Rotation Editor"), textX, Theme.baseline(Theme.MEDIUM, Theme.NAME_SIZE, y + 15.8f + Theme.CAP_HEIGHT * Theme.NAME_SIZE), Theme.NAME_SIZE, Theme.TEXT);
        r.text(Theme.REGULAR, Lang.tr("The aim of AttackAura with Rotation: Custom"), textX, Theme.baseline(Theme.REGULAR, Theme.DESCRIPTION_SIZE, y + 30.5f + Theme.CAP_HEIGHT * Theme.DESCRIPTION_SIZE), Theme.DESCRIPTION_SIZE, Theme.MUTED);

        graphX = textX;
        graphY = y + ModuleCard.HEADER_HEIGHT;
        graphWidth = inner;
        boolean overGraph = context.isHovered(graphX - 4, graphY - 4, graphWidth + 8, GRAPH_HEIGHT + 8);
        float hover = context.animate(graphHover, overGraph || draggedPoint >= 0 ? 1 : 0, 1.2f);
        if (overGraph) context.tooltip(Lang.tr("Curve"), Lang.tr("Click to add a point, drag to move, right click to remove"));
        r.rect(graphX, graphY, graphWidth, GRAPH_HEIGHT, 7, Color.withAlpha(0xFF000000, 0.25f));
        r.outline(graphX, graphY, graphWidth, GRAPH_HEIGHT, 7, 1, Color.lerp(Theme.CARD_BORDER, Color.withAlpha(accent, 0.4f), hover));
        for (int i = 1; i < 4; i++) r.rect(toX(i / 4f) - 0.25f, graphY + 3, 0.5f, GRAPH_HEIGHT - 6, 0x10FFFFFF);
        r.rect(graphX + 3, toY(0) - 0.25f, graphWidth - 6, 0.5f, 0x22FFFFFF);
        r.rect(graphX + 3, toY(1) - 0.25f, graphWidth - 6, 0.5f, Color.withAlpha(accent, 0.35f));
        r.text(Theme.REGULAR, Lang.tr("target"), graphX + 5, Theme.textY(Theme.REGULAR, 7, toY(1) - 5), 7, Color.withAlpha(accent, 0.6f));
        r.text(Theme.REGULAR, Lang.tr("start"), graphX + 5, Theme.textY(Theme.REGULAR, 7, toY(0) - 5), 7, Theme.MUTED);

        if (draggedPoint >= 0) {
            p.movePoint(draggedPoint, fromX(context.mouseX), fromY(context.mouseY));
            dirty = true;
        }

        int samples = 90;
        float prevX = toX(0);
        float prevY = toY(p.evaluate(0));
        for (int i = 1; i <= samples; i++) {
            float t = (float) i / samples;
            float cx = toX(t);
            float cy = toY(p.evaluate(t));
            r.line(prevX, prevY, cx, cy, 3.2f, Color.withAlpha(accent, 0.18f));
            r.line(prevX, prevY, cx, cy, 1.4f, accent);
            prevX = cx;
            prevY = cy;
        }
        float loop = (context.time % 1.8f) / 1.3f;
        if (loop <= 1) {
            float dotX = toX(loop);
            float dotY = toY(p.evaluate(loop));
            r.circle(dotX, dotY, 5, Color.withAlpha(accent, 0.25f));
            r.circle(dotX, dotY, 2.6f, Theme.TEXT);
        }
        List<RotationProfile.Point> points = p.points();
        while (pointShown.size() < points.size()) {
            pointShown.add(new Animation(1));
            pointHover.add(new Animation(0));
        }
        float gone = context.animate(removed, 0, 1.4f);
        if (gone > 0.01f) r.circle(removedX, removedY, 5 * gone, Color.multiplyAlpha(accent, gone));
        for (int i = 0; i < points.size(); i++) {
            RotationProfile.Point point = points.get(i);
            float px = toX(point.time);
            float py = toY(point.value);
            boolean end = i == 0 || i == points.size() - 1;
            boolean near = Math.hypot(context.mouseX - px, context.mouseY - py) < 7 && overGraph;
            float grown = context.animate(pointHover.get(i), near || draggedPoint == i ? 1 : 0, 1.6f);
            float shown = Animation.easeOutBack(context.animate(pointShown.get(i), 1, 1.2f));
            float radius = (end ? 3 : 4 + grown) * shown;
            r.circle(px, py, radius + 1.5f * shown, 0xCC000000);
            r.circle(px, py, radius, end ? Theme.MUTED : Color.lerp(accent, Theme.TEXT, draggedPoint == i ? grown : 0));
        }

        chipsY = graphY + GRAPH_HEIGHT + 10;
        chipBounds.clear();
        float cursorX = textX;
        float cursorY = chipsY;
        List<RotationProfile.Easing> easings = p.easings();
        for (int i = 0; i < easings.size(); i++) {
            String label = (i + 1) + " " + Lang.tr(easings.get(i).label);
            float chip = Theme.MEDIUM.width(label, 8.5f) + 14;
            if (cursorX + chip > textX + inner && cursorX > textX) {
                cursorX = textX;
                cursorY += CHIP_HEIGHT + 4;
            }
            boolean over = context.isHovered(cursorX, cursorY, chip, CHIP_HEIGHT);
            if (over) context.tooltip(Lang.format("Stretch %d", i + 1), Lang.tr("Click for the next easing, right click for the one before"));
            while (chipHover.size() <= i) {
                chipHover.add(new Animation(0));
                chipPop.add(new Spring(0));
                chipText.add(new TextSwap());
            }
            float lit = context.animate(chipHover.get(i), over ? 1 : 0, 1.5f);
            float pop = context.spring(chipPop.get(i), 0, 600, 15);
            float chipScale = 1 + pop * 0.35f;
            r.push();
            r.translate(cursorX + chip / 2, cursorY + CHIP_HEIGHT / 2);
            r.scale(chipScale, chipScale);
            r.translate(-(cursorX + chip / 2), -(cursorY + CHIP_HEIGHT / 2));
            r.rect(cursorX, cursorY, chip, CHIP_HEIGHT, CHIP_HEIGHT / 2, Color.lerp(Theme.FIELD, Color.withAlpha(accent, 0.22f), lit));
            r.outline(cursorX, cursorY, chip, CHIP_HEIGHT, CHIP_HEIGHT / 2, 1, Color.lerp(Theme.FIELD_BORDER, Color.withAlpha(accent, 0.6f), lit));
            TextSwap swap = chipText.get(i);
            swap.update(label, context.delta);
            boolean rolling = swap.progress() < 1;
            if (rolling) r.pushClip(cursorX, cursorY, chip, CHIP_HEIGHT);
            swap.draw(r, Theme.MEDIUM, cursorX + 7, Theme.textY(Theme.MEDIUM, 8.5f, cursorY + CHIP_HEIGHT / 2), 8.5f, Theme.TEXT_80, 0);
            if (rolling) r.popClip();
            r.pop();
            chipBounds.add(new float[] { cursorX, cursorY, chip, CHIP_HEIGHT, i });
            cursorX += chip + 4;
        }
        chipsHeight = cursorY + CHIP_HEIGHT + 4 - chipsY;

        slidersY = chipsY + chipsHeight + 6;
        for (int i = 0; i < SLIDERS.length; i++) {
            Slider s = SLIDERS[i];
            float sy = slidersY + i * SLIDER_HEIGHT;
            float trackY = sy + 18;
            boolean over = context.isHovered(textX, sy, inner, SLIDER_HEIGHT);
            if (over) context.tooltip(Lang.tr(s.name), Lang.tr(s.hint));
            float sh = context.animate(sliderHover[i], over || draggedSlider == i ? 1 : 0, 1.4f);
            if (draggedSlider == i) setSlider(i, s.min + Math.clamp((context.mouseX - textX) / inner, 0, 1) * (s.max - s.min));
            float value = sliderValue(i);
            float target = (value - s.min) / (s.max - s.min);
            if (Float.isNaN(sliderFill[i].get())) sliderFill[i].set(target);
            float fraction = context.animate(sliderFill[i], target, draggedSlider == i ? 3 : 1.2f);
            r.text(Theme.MEDIUM, Lang.tr(s.name), textX, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, sy + 7), Theme.LABEL_SIZE, Theme.LABEL);
            String text = s.max >= 100 ? String.format(Locale.ROOT, "%.0f%s", value, Lang.tr(s.unit)) : String.format(Locale.ROOT, "%.2f%s", value, Lang.tr(s.unit));
            float tw = Theme.MEDIUM.width(text, Theme.LABEL_SIZE);
            r.text(Theme.MEDIUM, text, textX + inner - tw, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, sy + 7), Theme.LABEL_SIZE, Theme.TEXT);
            r.rect(textX, trackY - 1.5f, inner, 3, 1.5f, Theme.TRACK);
            r.rect(textX, trackY - 1.5f, Math.max(3, inner * fraction), 3, 1.5f, accent);
            r.circle(textX + inner * fraction, trackY, 4.5f + sh, accent);
        }

        resetY = slidersY + SLIDERS.length * SLIDER_HEIGHT + 4;
        boolean overReset = context.isHovered(textX, resetY, inner, 18);
        float rh = context.animate(resetHover, overReset ? 1 : 0, 1.4f);
        float pressed = context.spring(resetPress, 0, 600, 16);
        r.push();
        float resetScale = 1 - pressed * 0.25f;
        r.translate(textX + inner / 2, resetY + 9);
        r.scale(resetScale, resetScale);
        r.translate(-(textX + inner / 2), -(resetY + 9));
        r.rect(textX, resetY, inner, 18, 9, Color.lerp(Theme.FIELD, Color.withAlpha(accent, 0.2f), rh));
        r.centeredText(Theme.MEDIUM, Lang.tr("Reset curve"), textX + inner / 2, Theme.textY(Theme.MEDIUM, 9, resetY + 9), 9, Theme.TEXT_80);
        r.pop();

        r.popAlpha();
        r.pop();
    }

    boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + width && mouseY >= y && mouseY < y + height();
    }

    boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;
        RotationProfile p = profile();
        boolean left = button == InputConstants.MOUSE_BUTTON_LEFT;
        boolean right = button == InputConstants.MOUSE_BUTTON_RIGHT;
        if (mouseX >= graphX - 6 && mouseX <= graphX + graphWidth + 6 && mouseY >= graphY - 6 && mouseY <= graphY + GRAPH_HEIGHT + 6) {
            List<RotationProfile.Point> points = p.points();
            for (int i = 1; i < points.size() - 1; i++) {
                if (Math.hypot(mouseX - toX(points.get(i).time), mouseY - toY(points.get(i).value)) < 7) {
                    if (left) draggedPoint = i;
                    if (right) {
                        removedX = toX(points.get(i).time);
                        removedY = toY(points.get(i).value);
                        removed.set(1);
                        p.removePoint(i);
                        p.save();
                        if (i < pointShown.size()) {
                            pointShown.remove(i);
                            pointHover.remove(i);
                        }
                    }
                    return true;
                }
            }
            if (left) {
                int added = p.addPoint(Math.clamp(fromX(mouseX), 0, 1), fromY(mouseY));
                if (added >= 0) {
                    draggedPoint = added;
                    dirty = true;
                    pointShown.add(Math.min(added, pointShown.size()), new Animation(0));
                    pointHover.add(Math.min(added, pointHover.size()), new Animation(1));
                }
            }
            return true;
        }
        for (float[] chip : chipBounds) {
            if (mouseX >= chip[0] && mouseX < chip[0] + chip[2] && mouseY >= chip[1] && mouseY < chip[1] + chip[3]) {
                int index = (int) chip[4];
                if (left || right) {
                    p.easings().set(index, p.easings().get(index).next(left ? 1 : -1));
                    p.save();
                    if (index < chipPop.size()) {
                        chipPop.get(index).kick(left ? 4 : -4);
                        if (right) chipText.get(index).backwards();
                    }
                }
                return true;
            }
        }
        for (int i = 0; i < SLIDERS.length; i++) {
            float sy = slidersY + i * SLIDER_HEIGHT;
            if (mouseY >= sy && mouseY < sy + SLIDER_HEIGHT && left) {
                draggedSlider = i;
                return true;
            }
        }
        if (mouseY >= resetY && mouseY < resetY + 18 && left) {
            resetPress.kick(5);
            p.defaults();
            p.save();
            return true;
        }
        return true;
    }

    void mouseReleased(float mouseX, float mouseY, int button) {
        draggedPoint = -1;
        draggedSlider = -1;
        if (dirty) {
            profile().save();
            dirty = false;
        }
    }
}























package dev.ui.clickgui;

import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.Theme;
import dev.ui.kit.component.Component;
import dev.ui.kit.component.Components;
import dev.core.module.setting.Setting;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;
import org.jspecify.annotations.Nullable;

import java.util.ArrayList;
import java.util.List;
import java.util.function.BooleanSupplier;

public final class SettingsPopover implements Popover, PopoverHost {
    public record Entry(Setting<?> setting, BooleanSupplier shown, boolean segmented) {
        public Entry(Setting<?> setting, BooleanSupplier shown) {
            this(setting, shown, false);
        }
    }

    private static final float WIDTH = 190;
    private static final float PADDING = 10;
    private static final float TITLE = 24;
    private static final float GAP = 8;
    private static final float RADIUS = 8;

    private final Object owner;
    private final String title;
    private final List<Entry> entries;
    private final List<Component<?>> components = new ArrayList<>();
    private final List<Animation> rowShown = new ArrayList<>();
    private final float anchorX;
    private final float anchorY;
    private @Nullable Popover child;
    private final Animation childOpen = new Animation(0);
    private @Nullable Popover closingChild;
    private final Animation closingOpen = new Animation(0);

    private float x;
    private float y;
    private float height;

    public SettingsPopover(Object owner, String title, List<Entry> entries, float anchorX, float anchorY) {
        this.owner = owner;
        this.title = title;
        this.entries = entries;
        this.anchorX = anchorX;
        this.anchorY = anchorY;
        for (Entry entry : entries) {
            components.add(entry.segmented() && entry.setting() instanceof dev.core.module.setting.ModeSetting mode
                ? new dev.ui.kit.component.SegmentedComponent(mode, false) : Components.create(entry.setting()));
            rowShown.add(new Animation(entry.shown().getAsBoolean() ? 1 : 0));
        }
    }

    private float top() {
        return title.isEmpty() ? PADDING - 4 : TITLE;
    }

    private float contentHeight() {
        float h = 0;
        boolean first = true;
        for (int i = 0; i < entries.size(); i++) {
            float shown = Animation.easeInOutCubic(rowShown.get(i).get());
            if (shown <= 0.001f) continue;
            h += ((first ? 0 : GAP) + components.get(i).height()) * shown;
            first = false;
        }
        return h;
    }

    @Override
    public Object owner() {
        return owner;
    }

    @Override
    public void render(GuiContext context, float open) {
        Renderer2D r = context.renderer;
        for (int i = 0; i < entries.size(); i++) context.animate(rowShown.get(i), entries.get(i).shown().getAsBoolean() ? 1 : 0, 1.3f);
        height = top() + contentHeight() + PADDING;
        x = Math.min(anchorX + 8, context.screenWidth - WIDTH - 6);
        y = Math.max(6, Math.min(anchorY - 10, context.screenHeight - height - 6));

        float eased = Animation.easeOutCubic(open);
        float grow = Animation.easeOutBack(open);
        r.pushAlpha(Math.min(1, open * 1.8f));
        r.push();
        float scale = 0.85f + 0.15f * grow;
        float pivotX = Math.clamp(anchorX, x, x + WIDTH);
        float pivotY = Math.clamp(anchorY, y, y + height);
        r.translate(pivotX, pivotY);
        r.scale(scale, scale);
        r.translate(-pivotX, -pivotY);
        r.shadow(x, y + 6, WIDTH, height, RADIUS, 18, Color.multiplyAlpha(0xB0000000, eased));
        r.rect(x, y, WIDTH, height, RADIUS, Theme.POPOVER);
        if (!title.isEmpty()) r.text(Theme.MEDIUM, title, x + PADDING + 2, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + TITLE / 2 + 1), Theme.LABEL_SIZE, Theme.TEXT);

        PopoverHost host = context.popovers;
        boolean hoverAllowed = context.hoverAllowed;
        context.popovers = this;
        context.hoverAllowed = open > 0.9f && (child == null || !child.isOver(context.mouseX, context.mouseY));
        float rowY = y + top();
        boolean first = true;
        for (int i = 0; i < entries.size(); i++) {
            float shown = Animation.easeInOutCubic(rowShown.get(i).get());
            if (shown <= 0.001f) continue;
            boolean visible = entries.get(i).shown().getAsBoolean();
            if (!first) rowY += GAP * shown;
            Component<?> component = components.get(i);
            float row = Animation.easeOutCubic(Animation.stagger(open, 0.1f + i * 0.08f, 0.5f));
            boolean hover = context.hoverAllowed;
            if (!visible) context.hoverAllowed = false;
            r.push();
            r.translate((1 - row) * 8, (1 - shown) * -4);
            r.pushAlpha(row * shown * shown);
            component.render(context, x + PADDING + 2, rowY, WIDTH - PADDING * 2 - 4);
            r.popAlpha();
            r.pop();
            context.hoverAllowed = hover;
            rowY += component.height() * shown;
            first = false;
        }
        context.hoverAllowed = open > 0.9f;
        Popover leaving = closingChild;
        if (leaving != null) {
            boolean hover = context.hoverAllowed;
            context.hoverAllowed = false;
            float fold = context.animate(closingOpen, 0, 1.8f);
            if (fold <= 0.01f) closingChild = null;
            else leaving.render(context, fold);
            context.hoverAllowed = hover;
        }
        Popover shownChild = child;
        if (shownChild != null) shownChild.render(context, context.animate(childOpen, 1, 1.3f));
        context.hoverAllowed = hoverAllowed;
        context.popovers = host;
        r.pop();
        r.popAlpha();
    }

    @Override
    public boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (child != null) {
            if (child.mouseClicked(mouseX, mouseY, button)) return true;
            dismissChild();
            if (overPanel(mouseX, mouseY)) return true;
        }
        if (!overPanel(mouseX, mouseY)) return false;
        for (int i = 0; i < entries.size(); i++) {
            if (entries.get(i).shown().getAsBoolean() && components.get(i).mouseClicked(mouseX, mouseY, button)) break;
        }
        return true;
    }

    @Override
    public void mouseReleased(float mouseX, float mouseY, int button) {
        if (child != null) child.mouseReleased(mouseX, mouseY, button);
        for (Component<?> component : components) component.mouseReleased(mouseX, mouseY, button);
    }

    private boolean overPanel(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + WIDTH && mouseY >= y && mouseY < y + height;
    }

    @Override
    public boolean isOver(float mouseX, float mouseY) {
        return overPanel(mouseX, mouseY) || (child != null && child.isOver(mouseX, mouseY));
    }

    @Override
    public boolean mouseScrolled(float mouseX, float mouseY, double amount) {
        if (child != null && child.mouseScrolled(mouseX, mouseY, amount)) return true;
        return overPanel(mouseX, mouseY);
    }

    public boolean isCapturingKeys() {
        for (Component<?> component : components) {
            if (component.isCapturingKeys()) return true;
        }
        return false;
    }

    public void keyPressed(int key) {
        for (Component<?> component : components) {
            if (component.isCapturingKeys()) component.keyPressed(key);
        }
    }

    public void charTyped(int codepoint) {
        for (Component<?> component : components) {
            if (component.isCapturingKeys()) component.charTyped(codepoint);
        }
    }

    @Override
    public void toggle(Popover popover) {
        if (child != null && child.owner() == popover.owner()) {
            dismissChild();
            return;
        }
        dismissChild();
        child = popover;
        childOpen.set(0);
    }

    @Override
    public void close() {
        dismissChild();
    }

    private void dismissChild() {
        if (child == null) return;
        closingChild = child;
        closingOpen.set(childOpen.get());
        child = null;
    }

    @Override
    public @Nullable Popover current() {
        return child;
    }
}











package dev.ui.clickgui;

import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.Icons;
import dev.ui.kit.Lang;
import dev.ui.kit.Particles;
import dev.ui.kit.Spring;
import dev.ui.kit.Theme;

import com.mojang.blaze3d.Blaze3D;
import com.mojang.blaze3d.systems.RenderSystem;
import com.mojang.renderpearl.api.textures.FilterMode;
import com.mojang.renderpearl.api.textures.GpuTextureView;
import dev.boot.Alive;
import dev.features.pizza.visuals.SkinChanger;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;
import dev.gfx.world.WeaponPreview;
import dev.features.pizza.logic.CherryWeapons;
import dev.features.pizza.logic.WeaponSkins;
import net.minecraft.client.Minecraft;
import net.minecraft.client.renderer.texture.AbstractTexture;
import net.minecraft.resources.Identifier;
import org.jspecify.annotations.Nullable;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;

final class SkinsPage {
    private static final float PREVIEW_WIDTH = 214;
    private static final float GAP = 12;
    private static final float CHIP_HEIGHT = 22;
    private static final float WEAPON_HEIGHT = 92;
    private static final float SKIN_HEIGHT = 112;
    private static final int WEAPON_COLUMNS = 4;
    private static final int SKIN_COLUMNS = 3;
    private static final String DEFAULT = "default";

    private @Nullable String weapon;
    private WeaponSkins.@Nullable Team team;
    private @Nullable String hoveredWeapon;
    private @Nullable String hoveredSkin;
    private String query = "";
    private final Map<String, Animation> hovers = new HashMap<>();
    private final Map<String, Animation> picked = new HashMap<>();
    private final Map<String, Spring> pops = new HashMap<>();
    private final Animation scroll = new Animation(0);
    private float scrollTarget, contentHeight, viewHeight;
    private float change = 10;
    private boolean scanned;

    private float yaw = 30, yawSpeed;
    private boolean dragging;
    private float dragLastX;

    private float gridX, gridY, gridWidth;
    private float previewX, previewY, previewHeight;
    private final float[] back = new float[4], reset = new float[4], folder = new float[4], ct = new float[4], t = new float[4];

    private final Map<String, Identifier> icons = new HashMap<>();
    private final Map<String, String> models = new HashMap<>();

    private WeaponSkins.Team team() {
        if (team == null) {
            SkinChanger module = Alive.MODULES.get(SkinChanger.class);
            team = module != null ? module.myTeam() : WeaponSkins.detectTeam();
        }
        return team;
    }

    private List<String> weapons() {
        String[] words = query.isBlank() ? new String[0] : query.toLowerCase(Locale.ROOT).trim().split("\\s+");
        List<String> list = new ArrayList<>();
        for (String id : CherryWeapons.knownWeapons()) {
            String text = (id + " " + CherryWeapons.prettyName(id)).toLowerCase(Locale.ROOT);
            boolean match = true;
            for (String word : words) {
                if (!text.contains(word)) {
                    match = false;
                    break;
                }
            }
            if (match) list.add(id);
        }
        return list;
    }

    private List<String> skins() {
        List<String> list = new ArrayList<>();
        if (weapon == null) return list;
        list.add(DEFAULT);
        for (WeaponSkins.Skin skin : WeaponSkins.skins(weapon)) list.add(skin.id());
        return list;
    }

    String subtitle(String search) {
        setQuery(search);
        int skinned = WeaponSkins.selectedCount(team());
        if (weapon != null) return Lang.format("%d skins · %s", WeaponSkins.skins(weapon).size(), team().name());
        if (!CherryWeapons.packScanned()) return Lang.tr("Reading the skins of the pack");
        return Lang.format("%d weapons · %d with a skin", weapons().size(), skinned);
    }

    private void setQuery(String search) {
        if (search.equals(query)) return;
        query = search;
        if (!search.isBlank()) weapon = null;
        scrollTarget = 0;
        change = 0;
    }

    void render(GuiContext context, float x, float top, float width, float bottom, float appear, String search) {
        if (!scanned) {
            scanned = true;
            WeaponSkins.rescan();
        }
        WeaponSkins.flush();
        setQuery(search);
        Renderer2D r = context.renderer;
        float eased = Animation.easeOutBack(appear);
        r.push();
        r.translate(0, (1 - eased) * 18);
        r.pushAlpha(Animation.clamp01(appear * 1.6f));

        previewX = x;
        previewY = top;
        previewHeight = bottom - top - 18;
        renderPreview(context, x, top, PREVIEW_WIDTH, previewHeight);

        float rightX = x + PREVIEW_WIDTH + GAP;
        float rightWidth = width - PREVIEW_WIDTH - GAP;
        renderHeader(context, rightX, top, rightWidth);

        gridX = rightX;
        gridY = top + CHIP_HEIGHT + 12;
        gridWidth = rightWidth;
        viewHeight = bottom - gridY;
        hoveredWeapon = null;
        hoveredSkin = null;
        renderGrid(context, appear);

        r.popAlpha();
        r.pop();
    }

    private @Nullable String shownWeapon() {
        if (weapon != null) return weapon;
        return hoveredWeapon;
    }

    private @Nullable String model(String weapon) {
        return models.computeIfAbsent(weapon, w -> {
            for (String texture : CherryWeapons.texturesOf(w)) {
                String best = WeaponPreview.pick(CherryWeapons.modelsOf(texture));
                if (best != null) return best;
            }
            return "";
        });
    }

    private void renderPreview(GuiContext context, float x, float y, float width, float height) {
        Renderer2D r = context.renderer;
        r.rect(x, y, width, height, 10, Theme.CARD);

        if (dragging) {
            float dx = context.mouseX - dragLastX;
            dragLastX = context.mouseX;
            yaw += dx * 1.4f;
            yawSpeed = context.delta > 0 ? dx * 1.4f / context.delta : 0;
        } else {
            yawSpeed += (24 - yawSpeed) * Math.min(1, context.delta * 1.5f);
            yaw += yawSpeed * context.delta;
        }

        String shown = shownWeapon();
        int texWidth = Math.round(width);
        int texHeight = Math.round(height - 96);
        String model = shown == null ? null : model(shown);
        String previewed = null;
        if (shown != null) {
            previewed = hoveredSkin != null ? (DEFAULT.equals(hoveredSkin) ? null : hoveredSkin) : WeaponSkins.selected(shown, team());
            WeaponSkins.setPreviewSkin(previewed);
        }
        if (model != null && !model.isEmpty()) {
            WeaponPreview.request(model, texWidth, texHeight, Math.min(texWidth, texHeight) * 0.9f, yaw, 18);
            GpuTextureView view = WeaponPreview.view();
            if (view != null) {
                var sampler = RenderSystem.getSamplerCache().getClampToEdge(FilterMode.NEAREST);
                r.texture(view, sampler, x, y + 6, texWidth, texHeight, 0, 1, 1, 0, 0, 0xFFFFFFFF);
            } else if (Minecraft.getInstance().level == null) {
                hint(r, Lang.tr("Join a world to see the weapon"), x + width / 2, y + texHeight / 2f);
            }
        } else {
            hint(r, Lang.tr(shown == null ? "Hover a weapon to see it" : "The model is not in the loaded pack"), x + width / 2, y + texHeight / 2f);
        }

        float rowY = y + height - 88;
        String title = shown == null ? Lang.tr("Weapon skins") : CherryWeapons.prettyName(shown);
        r.centeredText(Theme.MEDIUM, Theme.MEDIUM.trim(title, Theme.LABEL_SIZE, width - 16), x + width / 2, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, rowY), Theme.LABEL_SIZE, Theme.TEXT);
        String sub = Lang.tr(shown == null ? "Only you see them" : WeaponSkins.name(previewed));
        r.centeredText(Theme.REGULAR, Theme.REGULAR.trim(sub, Theme.HINT_SIZE, width - 16), x + width / 2, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, rowY + 15), Theme.HINT_SIZE, Theme.MUTED);

        float switchY = rowY + 30;
        float half = (width - 24) / 2;
        place(ct, x + 12, switchY, half, CHIP_HEIGHT);
        place(t, x + 12 + half, switchY, half, CHIP_HEIGHT);
        r.rect(x + 12, switchY, width - 24, CHIP_HEIGHT, CHIP_HEIGHT / 2, 0x10FFFFFF);
        float side = context.animate(picked.computeIfAbsent("team", k -> new Animation(team() == WeaponSkins.Team.T ? 1 : 0)), team() == WeaponSkins.Team.T ? 1 : 0, 1.3f);
        r.rect(x + 12 + half * side, switchY, half, CHIP_HEIGHT, CHIP_HEIGHT / 2, Color.multiplyAlpha(context.theme.accent, 0.3f));
        chipText(context, ct, "CT", side < 0.5f);
        chipText(context, t, "T", side >= 0.5f);
        if (context.isHovered(x + 12, switchY, width - 24, CHIP_HEIGHT)) {
            context.tooltip(Lang.tr("Team"), Lang.tr("The skins of each side are chosen apart, this switch only picks which ones you edit"));
        }

        place(folder, x + 12, switchY + CHIP_HEIGHT + 6, width - 24, CHIP_HEIGHT);
        button(context, folder, Lang.tr("Open skins folder"));
        if (context.isHovered(folder[0], folder[1], folder[2], folder[3])) {
            context.tooltip(Lang.tr("Open skins folder"), Lang.tr("Put PNGs in the layout of the weapon's own texture into its folder, they show up here"));
        }
    }

    private static void hint(Renderer2D r, String text, float cx, float cy) {
        r.centeredText(Theme.REGULAR, text, cx, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, cy), Theme.DESCRIPTION_SIZE, Theme.MUTED);
    }

    private static void place(float[] bounds, float x, float y, float w, float h) {
        bounds[0] = x;
        bounds[1] = y;
        bounds[2] = w;
        bounds[3] = h;
    }

    private static boolean inside(float[] b, float mx, float my) {
        return b[2] > 0 && mx >= b[0] && mx < b[0] + b[2] && my >= b[1] && my < b[1] + b[3];
    }

    private void chipText(GuiContext context, float[] b, String text, boolean on) {
        boolean hovered = context.isHovered(b[0], b[1], b[2], b[3]);
        int color = on ? Theme.TEXT : hovered ? Theme.LABEL : Theme.MUTED;
        context.renderer.centeredText(Theme.MEDIUM, text, b[0] + b[2] / 2, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, b[1] + b[3] / 2), Theme.LABEL_SIZE, color);
    }

    private void button(GuiContext context, float[] b, String text) {
        boolean hovered = context.isHovered(b[0], b[1], b[2], b[3]);
        float hover = context.animate(hovers.computeIfAbsent("button:" + text, k -> new Animation(0)), hovered ? 1 : 0, 1.3f);
        context.renderer.rect(b[0], b[1], b[2], b[3], b[3] / 2, Color.lerp(0x14FFFFFF, Color.multiplyAlpha(context.theme.accent, 0.4f), hover));
        context.renderer.centeredText(Theme.MEDIUM, text, b[0] + b[2] / 2, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, b[1] + b[3] / 2), Theme.LABEL_SIZE,
            Color.lerp(Theme.LABEL, Theme.TEXT, hover));
    }

    private void renderHeader(GuiContext context, float x, float y, float width) {
        Renderer2D r = context.renderer;
        place(back, 0, 0, 0, 0);
        place(reset, 0, 0, 0, 0);
        if (weapon == null) {
            r.text(Theme.REGULAR, Lang.tr(CherryWeapons.packScanned() ? "Pick a weapon to see its skins" : "Reading the skins of the pack"), x + 2, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, y + CHIP_HEIGHT / 2), Theme.DESCRIPTION_SIZE, Theme.MUTED);
            return;
        }
        String backText = "‹  " + Lang.tr("Weapons");
        place(back, x, y, Theme.MEDIUM.width(backText, Theme.LABEL_SIZE) + 22, CHIP_HEIGHT);
        button(context, back, backText);
        float nameX = back[0] + back[2] + 10;
        r.text(Theme.MEDIUM, CherryWeapons.prettyName(weapon), nameX, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + CHIP_HEIGHT / 2), Theme.LABEL_SIZE, Theme.TEXT);
        if (WeaponSkins.selected(weapon, team()) != null) {
            String resetText = Lang.tr("Reset");
            float w = Theme.MEDIUM.width(resetText, Theme.LABEL_SIZE) + 22;
            place(reset, x + width - w, y, w, CHIP_HEIGHT);
            button(context, reset, resetText);
            if (context.isHovered(reset[0], reset[1], reset[2], reset[3])) {
                context.tooltip(Lang.tr("Reset"), Lang.format("Back to the default look of the weapon for %s", team().name()));
            }
        }
    }

    private int columns() {
        return weapon == null ? WEAPON_COLUMNS : SKIN_COLUMNS;
    }

    private float cardHeight() {
        return weapon == null ? WEAPON_HEIGHT : SKIN_HEIGHT;
    }

    private void renderGrid(GuiContext context, float appear) {
        Renderer2D r = context.renderer;
        List<String> items = weapon == null ? weapons() : skins();
        int count = items.size();
        int columns = columns();
        float height = cardHeight();
        float cardWidth = (gridWidth - (columns - 1) * 8) / columns;
        int rows = (count + columns - 1) / columns;
        contentHeight = rows * height + Math.max(0, rows - 1) * 8 + 16;
        scrollTarget = Math.clamp(scrollTarget, 0, Math.max(0, contentHeight - viewHeight));
        float scrolled = context.animate(scroll, scrollTarget, 1.1f);
        change += context.delta;

        boolean hoverAllowed = context.hoverAllowed;
        context.hoverAllowed = hoverAllowed && context.mouseY >= gridY && context.mouseY < gridY + viewHeight;
        r.pushClip(gridX - 4, gridY - 4, gridWidth + 8, viewHeight + 4);
        for (int i = 0; i < count; i++) {
            float cardX = gridX + (i % columns) * (cardWidth + 8);
            float cardY = gridY + (i / columns) * (height + 8) - scrolled;
            if (cardY > gridY + viewHeight || cardY + height < gridY) continue;
            float cardAppear = Animation.stagger(Math.min(appear, change * 1.4f), Math.min(i, 12) * 0.03f, 0.45f);
            if (weapon == null) renderWeapon(context, items.get(i), cardX, cardY, cardWidth, cardAppear);
            else renderSkin(context, items.get(i), cardX, cardY, cardWidth, cardAppear);
        }
        r.popClip();
        context.hoverAllowed = hoverAllowed;

        if (count == 0) {
            float cx = gridX + gridWidth / 2;
            float cy = gridY + viewHeight * 0.36f;
            r.centeredText(Theme.MEDIUM, Lang.tr("Nothing found"), cx, Theme.textY(Theme.MEDIUM, Theme.NAME_SIZE, cy), Theme.NAME_SIZE, Theme.LABEL);
            r.centeredText(Theme.REGULAR, Lang.format("No weapon matches \"%s\"", query.trim()), cx, Theme.textY(Theme.REGULAR, Theme.DESCRIPTION_SIZE, cy + 16), Theme.DESCRIPTION_SIZE, Theme.MUTED);
        }

        float overflow = contentHeight - viewHeight;
        if (overflow > 1) {
            float trackHeight = viewHeight - 10;
            float thumbHeight = Math.max(24, trackHeight * viewHeight / contentHeight);
            float thumbY = gridY + (trackHeight - thumbHeight) * (scrolled / overflow);
            r.rect(gridX + gridWidth + 5, thumbY, 2.5f, thumbHeight, 1.25f, 0x33FFFFFF);
        }
    }

    private float beginCard(GuiContext context, String key, float x, float y, float width, float height, float appear, boolean hovered) {
        Renderer2D r = context.renderer;
        float hover = context.animate(hovers.computeIfAbsent(key, k -> new Animation(0)), hovered ? 1 : 0, 1.3f);
        float pop = context.spring(pops.computeIfAbsent(key, k -> new Spring(0)), 0, 420, 14);
        float eased = Animation.easeOutBack(appear);
        r.push();
        float scale = (0.94f + 0.06f * eased) * (1 + pop * 0.04f) * (1 + hover * 0.015f);
        r.translate(x + width / 2, y + height / 2 + (1 - eased) * 10);
        r.scale(scale, scale);
        r.translate(-(x + width / 2), -(y + height / 2));
        r.pushAlpha(Animation.clamp01(appear * 1.8f));
        r.rect(x, y, width, height, 10, Color.lerp(Theme.CARD, 0x12FFFFFF, hover));
        return hover;
    }

    private void endCard(Renderer2D r) {
        r.popAlpha();
        r.pop();
    }

    private void renderWeapon(GuiContext context, String id, float x, float y, float width, float appear) {
        Renderer2D r = context.renderer;
        boolean hovered = context.isHovered(x, y, width, WEAPON_HEIGHT);
        if (hovered) hoveredWeapon = id;
        String skin = WeaponSkins.selected(id, team());
        if (hovered) context.tooltip(CherryWeapons.prettyName(id), Lang.tr("Click to see its skins"));
        float hover = beginCard(context, "weapon:" + id, x, y, width, WEAPON_HEIGHT, appear, hovered);

        float picX = x + 8, picY = y + 8, picWidth = width - 16, picHeight = 46;
        r.rect(picX, picY, picWidth, picHeight, 7, 0x0DFFFFFF);
        Identifier icon = icon(id);
        if (icon != null) {
            AbstractTexture texture = Minecraft.getInstance().getTextureManager().getTexture(icon);
            float aspect = 1;
            try {
                aspect = (float) texture.getTexture().getWidth(0) / Math.max(1, texture.getTexture().getHeight(0));
            } catch (Exception ignored) {
            }
            float h = picHeight - 12, w = h * aspect;
            if (w > picWidth - 12) {
                w = picWidth - 12;
                h = w / aspect;
            }
            r.texture(icon, picX + (picWidth - w) / 2, picY + (picHeight - h) / 2, w, h, 0, Color.lerp(0xD0FFFFFF, 0xFFFFFFFF, hover));
        } else {
            String big = CherryWeapons.prettyName(id).toUpperCase(Locale.ROOT);
            r.centeredText(Theme.MEDIUM, Theme.MEDIUM.trim(big, Theme.NAME_SIZE, picWidth - 8), picX + picWidth / 2, Theme.textY(Theme.MEDIUM, Theme.NAME_SIZE, picY + picHeight / 2), Theme.NAME_SIZE, Theme.LABEL);
        }

        r.text(Theme.MEDIUM, Theme.MEDIUM.trim(CherryWeapons.prettyName(id), Theme.LABEL_SIZE, width - 16), x + 8, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + 66), Theme.LABEL_SIZE, Theme.TEXT);
        String status = Lang.tr(WeaponSkins.name(skin));
        r.text(Theme.REGULAR, Theme.REGULAR.trim(status, Theme.HINT_SIZE, width - 16), x + 8, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, y + 80), Theme.HINT_SIZE,
            skin != null ? Color.lerp(Theme.MUTED, context.theme.accent, 0.8f) : Theme.MUTED);
        endCard(r);
    }

    private @Nullable Identifier icon(String id) {
        if (icons.containsKey(id)) return icons.get(id);
        Identifier icon = Identifier.fromNamespaceAndPath("cstrike", "textures/world/equipment/" + id.toLowerCase(Locale.ROOT) + ".png");
        if (Minecraft.getInstance().getResourceManager().getResource(icon).isEmpty()) icon = null;
        icons.put(id, icon);
        return icon;
    }

    private void renderSkin(GuiContext context, String skin, float x, float y, float width, float appear) {
        Renderer2D r = context.renderer;
        boolean hovered = context.isHovered(x, y, width, SKIN_HEIGHT);
        if (hovered) hoveredSkin = skin;
        String chosen = WeaponSkins.selected(weapon, team());
        boolean on = DEFAULT.equals(skin) ? chosen == null : skin.equals(chosen);
        String name = DEFAULT.equals(skin) ? Lang.tr("Default") : Lang.tr(WeaponSkins.name(skin));
        if (hovered) context.tooltip(name, Lang.tr(on ? "Worn on this team" : "Click to use it on this team"));
        float hover = beginCard(context, "skin:" + weapon + ":" + skin, x, y, width, SKIN_HEIGHT, appear, hovered);
        float shown = context.animate(picked.computeIfAbsent(weapon + ":" + skin + ":" + team(), k -> new Animation(on ? 1 : 0)), on ? 1 : 0, 1.2f);

        float picX = x + 8, picY = y + 8, picWidth = width - 16, picHeight = 64;
        r.rect(picX, picY, picWidth, picHeight, 7, 0x0DFFFFFF);
        List<String> textures = CherryWeapons.texturesOf(weapon);
        if (!textures.isEmpty()) {
            String texture = textures.getFirst();
            Identifier picture = DEFAULT.equals(skin) ? packTexture(texture)
                : skin.startsWith(WeaponSkins.PACK) ? packTexture(skin.substring(WeaponSkins.PACK.length())) : WeaponSkins.texture(texture, skin);
            if (picture != null) {
                float side = picHeight - 6;
                r.texture(picture, picX + (picWidth - side) / 2, picY + 3, side, side, 0, 0, 1, 1, 0, 0xFFFFFFFF, false);
            } else {
                float spin = (System.nanoTime() % 1_000_000_000L) / 1e9f;
                Icons.arc(r, picX + picWidth / 2, picY + picHeight / 2, 7, spin * 360, spin * 360 + 260, 2, 0x55FFFFFF);
            }
        }

        r.text(Theme.MEDIUM, Theme.MEDIUM.trim(name, Theme.LABEL_SIZE, width - 34), x + 8, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + 84), Theme.LABEL_SIZE, Theme.TEXT);
        String kind = DEFAULT.equals(skin) ? Lang.tr("Original") : skin.startsWith(WeaponSkins.PACK)
            ? Lang.tr("Server pack") + " · " + skin.substring(skin.lastIndexOf('/') + 1, Math.min(skin.length(), skin.lastIndexOf('/') + 7))
            : Lang.tr(skin.startsWith(WeaponSkins.BUILTIN) ? "Built in" : "File");
        r.text(Theme.REGULAR, kind, x + 8, Theme.textY(Theme.REGULAR, Theme.HINT_SIZE, y + 99), Theme.HINT_SIZE, Theme.MUTED);

        float badgeX = x + width - 15, badgeY = y + 98;
        r.circle(badgeX, badgeY, 6.5f, Color.lerp(Color.multiplyAlpha(0x1AFFFFFF, 0.6f + hover * 0.4f), context.theme.accent, shown));
        if (shown > 0.01f) Icons.check(r, badgeX, badgeY, 10, shown, context.theme.onAccent());
        endCard(r);
    }

    private static Identifier packTexture(String texture) {
        Identifier id = Identifier.parse(texture);
        return Identifier.fromNamespaceAndPath(id.getNamespace(), "textures/" + id.getPath() + ".png");
    }

    float contentHeight() {
        return contentHeight;
    }

    boolean mouseClicked(GuiContext context, float mx, float my, int button) {
        if (inside(ct, mx, my) || inside(t, mx, my)) {
            team = inside(ct, mx, my) ? WeaponSkins.Team.CT : WeaponSkins.Team.T;
            return true;
        }
        if (inside(folder, mx, my)) {
            WeaponSkins.rescan();
            Path dir = weapon != null ? WeaponSkins.DIR.resolve(weapon) : WeaponSkins.DIR;
            try {
                Files.createDirectories(dir);
                Blaze3D.openPath(dir);
            } catch (Exception ignored) {
            }
            return true;
        }
        if (inside(back, mx, my)) {
            weapon = null;
            scrollTarget = 0;
            change = 0;
            return true;
        }
        if (inside(reset, mx, my) && weapon != null) {
            WeaponSkins.select(weapon, team(), null);
            return true;
        }
        if (mx >= previewX && mx < previewX + PREVIEW_WIDTH && my >= previewY && my < previewY + previewHeight - 96) {
            dragging = true;
            dragLastX = mx;
            yawSpeed = 0;
            return true;
        }

        if (my < gridY || my >= gridY + viewHeight) return false;
        List<String> items = weapon == null ? weapons() : skins();
        int columns = columns();
        float height = cardHeight();
        float cardWidth = (gridWidth - (columns - 1) * 8) / columns;
        float scrolled = scroll.get();
        for (int i = 0; i < items.size(); i++) {
            float cardX = gridX + (i % columns) * (cardWidth + 8);
            float cardY = gridY + (i / columns) * (height + 8) - scrolled;
            if (mx < cardX || mx >= cardX + cardWidth || my < cardY || my >= cardY + height) continue;
            String item = items.get(i);
            if (weapon == null) {
                weapon = item;
                WeaponSkins.rescan();
                scrollTarget = 0;
                change = 0;
                pops.computeIfAbsent("weapon:" + item, k -> new Spring(0)).kick(8);
            } else {
                WeaponSkins.select(weapon, team(), DEFAULT.equals(item) ? null : item);
                pops.computeIfAbsent("skin:" + weapon + ":" + item, k -> new Spring(0)).kick(10);
                if (context.theme.particles) context.particles.burst(cardX + cardWidth - 15, cardY + 98, 6, Particles.Kind.SPARKLE, context.theme.accent, 50);
            }
            return true;
        }
        return false;
    }

    void mouseReleased() {
        dragging = false;
    }

    boolean mouseScrolled(float mx, float my, double amount) {
        if (mx < gridX) return false;
        scrollTarget -= (float) amount * 36;
        return true;
    }
}









package dev.ui.clickgui;

import com.mojang.blaze3d.platform.InputConstants;
import dev.gfx.canvas.Renderer2D;
import dev.lib.Color;
import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.Lang;
import dev.ui.kit.Spring;
import dev.ui.kit.Theme;
import net.minecraft.client.Minecraft;

import java.util.function.Predicate;

/** A small popover with one text field; Enter submits (the predicate returns false to keep it open), Esc cancels. */
final class TextPromptPopover implements Popover {
    private static final float WIDTH = 230;
    private static final float HEIGHT = 62;
    private static final int MAX = 64;

    private final Object owner;
    private final String title;
    private final Predicate<String> submit;
    private final float anchorX;
    private final float anchorY;
    private final Animation buttonHover = new Animation(0);
    private final Spring nudge = new Spring(0);
    private String text;
    private PopoverHost host;
    private float x;
    private float y;

    TextPromptPopover(Object owner, String title, String initial, float anchorX, float anchorY, Predicate<String> submit) {
        this.owner = owner;
        this.title = title;
        this.text = initial;
        this.anchorX = anchorX;
        this.anchorY = anchorY;
        this.submit = submit;
    }

    @Override
    public Object owner() {
        return owner;
    }

    boolean isCapturingKeys() {
        return true;
    }

    @Override
    public void render(GuiContext context, float open) {
        Renderer2D r = context.renderer;
        host = context.popovers;
        x = Math.min(anchorX + 8, context.screenWidth - WIDTH - 6);
        y = Math.max(6, Math.min(anchorY - 10, context.screenHeight - HEIGHT - 6));
        float grow = Animation.easeOutBack(open);
        r.pushAlpha(Math.min(1, open * 1.8f));
        r.push();
        float s = 0.85f + 0.15f * grow;
        r.translate(x, y);
        r.scale(s, s);
        r.translate(-x, -y);
        r.shadow(x, y + 6, WIDTH, HEIGHT, 8, 18, Color.multiplyAlpha(0xB0000000, Animation.easeOutCubic(open)));
        r.rect(x, y, WIDTH, HEIGHT, 8, Theme.POPOVER);
        r.text(Theme.MEDIUM, title, x + 12, Theme.textY(Theme.MEDIUM, Theme.LABEL_SIZE, y + 13), Theme.LABEL_SIZE, Theme.TEXT);
        float shake = context.spring(nudge, 0, 700, 12);
        String ok = Lang.tr("OK");
        float bw = Theme.MEDIUM.width(ok, Theme.DESCRIPTION_SIZE) + 20;
        float fx = x + 10 + shake;
        float fy = y + 28;
        float fw = WIDTH - 20 - bw - 6;
        r.rect(fx, fy, fw, 24, 6, Theme.FIELD);
        r.outline(fx, fy, fw, 24, 6, 1, context.theme.accent(0.7f));
        String shown = text;
        while (Theme.REGULAR.width(shown, Theme.LABEL_SIZE) > fw - 16 && shown.length() > 1) shown = shown.substring(1);
        r.text(Theme.REGULAR, shown, fx + 8, Theme.textY(Theme.REGULAR, Theme.LABEL_SIZE, fy + 12), Theme.LABEL_SIZE, Theme.TEXT);
        if ((System.currentTimeMillis() / 500) % 2 == 0) r.rect(fx + 9 + Theme.REGULAR.width(shown, Theme.LABEL_SIZE), fy + 6, 1, 12, context.theme.accent);
        float bx = x + WIDTH - 10 - bw;
        boolean over = context.mouseX >= bx && context.mouseX < bx + bw && context.mouseY >= fy && context.mouseY < fy + 24;
        float hv = context.animate(buttonHover, over ? 1 : 0, 1.4f);
        r.rect(bx, fy, bw, 24, 6, context.theme.accent(0.75f + 0.25f * hv));
        r.text(Theme.MEDIUM, ok, bx + 10, Theme.textY(Theme.MEDIUM, Theme.DESCRIPTION_SIZE, fy + 12), Theme.DESCRIPTION_SIZE, context.theme.onAccent());
        r.pop();
        r.popAlpha();
    }

    private void done() {
        String value = text.strip();
        if (value.isEmpty() || !submit.test(value)) {
            nudge.kick(60);
            return;
        }
        if (host != null) host.close();
    }

    void keyPressed(int key, boolean control) {
        switch (key) {
            case InputConstants.KEY_ESCAPE -> {
                if (host != null) host.close();
            }
            case InputConstants.KEY_RETURN, InputConstants.KEY_NUMPADENTER -> done();
            case InputConstants.KEY_BACKSPACE -> {
                if (!text.isEmpty()) text = control ? "" : text.substring(0, text.offsetByCodePoints(text.length(), -1));
            }
            case InputConstants.KEY_V -> {
                if (control) text = (text + Minecraft.getInstance().keyboardHandler.getClipboard()).replaceAll("[\\r\\n\\t]", " ");
            }
            default -> {
            }
        }
        if (text.length() > MAX) text = text.substring(0, MAX);
    }

    void charTyped(int codepoint) {
        if (text.length() < MAX) text += new String(Character.toChars(codepoint));
    }

    @Override
    public boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;
        float bw = Theme.MEDIUM.width(Lang.tr("OK"), Theme.DESCRIPTION_SIZE) + 20;
        float bx = x + WIDTH - 10 - bw;
        if (button == InputConstants.MOUSE_BUTTON_LEFT && mouseX >= bx && mouseX < bx + bw && mouseY >= y + 28 && mouseY < y + 52) done();
        return true;
    }

    @Override
    public boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + WIDTH && mouseY >= y && mouseY < y + HEIGHT;
    }
}













package dev.ui.clickgui;

import dev.ui.kit.Animation;
import dev.ui.kit.GuiContext;
import dev.ui.kit.Icons;
import dev.ui.kit.Lang;
import dev.ui.kit.Particles;
import dev.ui.kit.Sakura;
import dev.ui.kit.Spring;
import dev.ui.kit.Theme;
import com.mojang.blaze3d.platform.InputConstants;
import dev.ui.kit.component.Component;
import dev.ui.kit.component.Components;
import dev.features.visuals.screen.ClickGui;
import dev.core.module.setting.Setting;
import dev.lib.Color;
import dev.gfx.canvas.Renderer2D;

import java.util.ArrayList;
import java.util.List;

final class ThemeCard {
    private static final float RADIUS = 10;
    private static final float SWATCH_ROW = 30;
    private static final float SWATCH_RADIUS = 7.5f;
    private static final int[] PRESETS = {
        0xFFFFFFFF, 0xFF8B7CFF, 0xFF5B9BFF, 0xFF4FD1E8, 0xFF4ADE9A, 0xFFFFD166, 0xFFFF9A62, 0xFFFF6FB5
    };
    private static final String[] PRESET_NAMES = { "White", "Violet", "Blue", "Sky", "Mint", "Gold", "Peach", "Pink" };
    private static final String[] THEMES = { "Russia", "Sakura", "Torii", "Matcha", "Rainbow" };
    private static final int SWATCHES = PRESETS.length + THEMES.length;

    private int swatchColor(int index, float position) {
        if (index < PRESETS.length) return PRESETS[index];
        dev.core.module.setting.ModeSetting style = new dev.core.module.setting.ModeSetting("", "", THEMES[index - PRESETS.length], java.util.List.of(THEMES));
        return dev.gfx.world.ColorFx.color(style, module.accent, module.accent, position, (System.currentTimeMillis() % 10_000_000L) / 1000f);
    }

    private boolean swatchPicked(int index) {
        if (index >= PRESETS.length) return module.accentStyle.is(THEMES[index - PRESETS.length]);
        return module.accentStyle.is("Static") && Color.withAlpha(module.accent.getColor(), 255) == PRESETS[index];
    }

    private void pick(int index) {
        if (index >= PRESETS.length) {
            module.accentStyle.set(THEMES[index - PRESETS.length]);
        } else {
            module.accentStyle.set("Static");
            module.accent.set(PRESETS[index]);
        }
    }

    private final ClickGui module;
    private final List<Component<?>> components = new ArrayList<>();
    private final List<Animation> visibility = new ArrayList<>();
    private final Animation[] swatchHover = new Animation[SWATCHES];
    private final Animation[] swatchPicked = new Animation[SWATCHES];
    private final Spring[] swatchPop = new Spring[SWATCHES];
    private float x;
    private float y;
    private float width;
    private float swatchY;
    private int burst = -1;

    ThemeCard(ClickGui module) {
        this.module = module;
        for (Setting<?> setting : module.getSettings()) {
            if (setting == module.accent || setting == module.accentStyle) continue;
            components.add(setting == module.mode ? new dev.ui.kit.component.SegmentedComponent(module.mode)
                : setting == module.language ? new dev.ui.kit.component.SegmentedComponent(module.language) : Components.create(setting));
            visibility.add(new Animation(setting.isVisible() ? 1 : 0));
        }
        for (int i = 0; i < SWATCHES; i++) {
            swatchHover[i] = new Animation(0);
            swatchPicked[i] = new Animation(0);
            swatchPop[i] = new Spring(0);
        }
    }

    private static float spacing(Component.Kind previous, Component.Kind current) {
        if (current != Component.Kind.CHECK) return previous == Component.Kind.CHECK && current == Component.Kind.SLIDER ? 2 : 0;
        if (previous == null) return 4;
        return previous == Component.Kind.INLINE ? 0 : 8;
    }

    private float settingsHeight() {
        float height = 0;
        Component.Kind previous = null;
        for (int i = 0; i < components.size(); i++) {
            float shown = Animation.easeInOutCubic(visibility.get(i).get());
            if (shown <= 0) continue;
            Component<?> component = components.get(i);
            height += (spacing(previous, component.kind()) + component.height()) * shown;
            previous = component.kind();
        }
        return height;
    }

    float height() {
        return ModuleCard.HEADER_HEIGHT + SWATCH_ROW + settingsHeight() + ModuleCard.PADDING;
    }

    void render(GuiContext context, float x, float y, float width, float appear) {
        this.x = x;
        this.y = y;
        this.width = width;
        Renderer2D r = context.renderer;
        for (int i = 0; i < components.size(); i++) {
            context.animate(visibility.get(i), components.get(i).setting().isVisible() ? 1 : 0, 0.9f);
        }
        float height = height();

        float eased = Animation.easeOutBack(appear);
        r.push();
        r.translate(0, (1 - eased) * 18);
        r.pushAlpha(Animation.clamp01(appear * 1.6f));
        r.rect(x, y, width, height, RADIUS, Theme.CARD);

        float textX = x + ModuleCard.PADDING;
        float inner = width - ModuleCard.PADDING * 2;
        r.text(Theme.MEDIUM, Lang.tr("Theme"), textX, Theme.baseline(Theme.MEDIUM, Theme.NAME_SIZE, y + 15.8f + Theme.CAP_HEIGHT * Theme.NAME_SIZE), Theme.NAME_SIZE, Theme.TEXT);
        r.text(Theme.REGULAR, Lang.tr("Colors and the feel of the menu"), textX, Theme.baseline(Theme.REGULAR, Theme.DESCRIPTION_SIZE, y + 30.5f + Theme.CAP_HEIGHT * Theme.DESCRIPTION_SIZE), Theme.DESCRIPTION_SIZE, Theme.MUTED);

        swatchY = y + ModuleCard.HEADER_HEIGHT + SWATCH_ROW / 2;
        float step = inner / SWATCHES;
        for (int i = 0; i < SWATCHES; i++) {
            float cx = textX + step * i + step / 2;
            boolean hovered = context.isHovered(cx - step / 2, swatchY - SWATCH_ROW / 2, step, SWATCH_ROW);
            boolean theme = i >= PRESETS.length;
            if (hovered) context.tooltip(Lang.tr(theme ? THEMES[i - PRESETS.length] : PRESET_NAMES[i]), Lang.tr(theme ? "A theme that flows through its colors" : "Use this accent color"));
            float hover = context.animate(swatchHover[i], hovered ? 1 : 0, 1.4f);
            float picked = context.animate(swatchPicked[i], swatchPicked(i) ? 1 : 0, 1.2f);
            float pop = context.spring(swatchPop[i], 0, 520, 13);
            float entered = Animation.easeOutBack(Animation.stagger(appear, 0.2f + i * 0.04f, 0.5f));
            float radius = SWATCH_RADIUS * 0.9f * entered * (1 + hover * 0.12f + pop * 0.1f);
            if (radius <= 0.05f) continue;
            int color = swatchColor(i, 0);
            if (picked > 0.01f) r.circleOutline(cx, swatchY, radius + 2 + 1.5f * picked, 1.2f, Color.withAlpha(color, 0.8f * picked));
            r.circle(cx, swatchY, radius, color);
            if (theme) r.circle(cx, swatchY, radius * 0.55f, swatchColor(i, 0.5f));
            if (picked > 0.01f) Icons.check(r, cx, swatchY, radius * 1.6f, picked, color == 0xFFFFFFFF || color == 0xFFFFD166 ? Color.BLACK : Color.WHITE);
            if (burst == i) {
                burst = -1;
                context.particles.burst(cx, swatchY, 6, Particles.Kind.SPARKLE, color, 36);
            }
        }

        renderSettings(context, r, textX, y + ModuleCard.HEADER_HEIGHT + SWATCH_ROW, inner, appear);
        r.popAlpha();
        r.pop();
    }

    private void renderSettings(GuiContext context, Renderer2D r, float innerX, float top, float innerWidth, float appear) {
        boolean hoverAllowed = context.hoverAllowed;
        float componentY = top;
        Component.Kind previous = null;
        int index = 0;
        for (int i = 0; i < components.size(); i++) {
            float shown = Animation.easeInOutCubic(visibility.get(i).get());
            if (shown <= 0.001f) continue;
            Component<?> component = components.get(i);
            componentY += spacing(previous, component.kind()) * shown;
            float height = component.height() * shown;
            context.hoverAllowed = hoverAllowed && shown > 0.99f;
            float delay = Math.min(0.5f, 0.15f + index * 0.03f);
            float row = Animation.easeOutCubic(Animation.stagger(appear, delay, 1 - delay));
            r.push();
            r.translate((1 - row) * 8, 0);
            r.pushAlpha(shown * row);
            if (shown < 0.999f) r.pushClip(x, componentY - 2, width, height + 4);
            component.render(context, innerX, componentY, innerWidth);
            if (shown < 0.999f) r.popClip();
            r.popAlpha();
            r.pop();
            index++;
            componentY += height;
            previous = component.kind();
        }
        context.hoverAllowed = hoverAllowed;
    }

    boolean isOver(float mouseX, float mouseY) {
        return mouseX >= x && mouseX < x + width && mouseY >= y && mouseY < y + height();
    }

    boolean mouseClicked(float mouseX, float mouseY, int button) {
        if (!isOver(mouseX, mouseY)) return false;

        if (Math.abs(mouseY - swatchY) < SWATCH_ROW / 2 && button == InputConstants.MOUSE_BUTTON_LEFT) {
            float inner = width - ModuleCard.PADDING * 2;
            float step = inner / SWATCHES;
            int index = (int) ((mouseX - x - ModuleCard.PADDING) / step);
            if (index >= 0 && index < SWATCHES) {
                if (!swatchPicked(index)) burst = index;
                pick(index);
                swatchPop[index].kick(8);
                return true;
            }
        }

        boolean used = false;
        for (int i = 0; i < components.size(); i++) {
            if (visibility.get(i).get() < 0.99f) continue;
            used |= components.get(i).mouseClicked(mouseX, mouseY, button);
        }
        return true;
    }

    void mouseReleased(float mouseX, float mouseY, int button) {
        for (Component<?> component : components) component.mouseReleased(mouseX, mouseY, button);
    }

    boolean mouseScrolled(float mouseX, float mouseY, double amount) {
        if (!isOver(mouseX, mouseY)) return false;
        for (int i = 0; i < components.size(); i++) {
            if (visibility.get(i).get() >= 0.99f && components.get(i).mouseScrolled(mouseX, mouseY, amount)) return true;
        }
        return false;
    }
}













измени все из этого кликгуи что бы осталось только cs-style этого
