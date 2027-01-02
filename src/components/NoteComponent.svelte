<script lang="ts">
  import type { Attachment } from "svelte/attachments";
  import NoteComponent from "./NoteComponent.svelte";
  import { slide } from "svelte/transition";
  import { Note } from "../engine/note";
  import { Menu, Notice, Platform, getIcon } from "obsidian";
  import { activeFile, getPlugin, showVaultPath, treeRevision } from "../store";
  import { type OpenFileTarget, openFile } from "../utils";
  import { LookupModal } from "../modal/lookup";
  import { MoveNamespaceModal } from "../modal/move-namespace";
  import { type CreatableFileType, type DendronVault } from "src/engine/vault";
  import { isSyntheticTreeNote, validateNamespaceMoveEndpoints } from "../engine/namespace-move";
  import { namespaceDragState } from "./drag-state";
  import { onMount, tick } from "svelte";
  import { createFocusRegistry, type FocusNotesFunction } from "./focus-registry";

  interface Props {
    note: Note;
    isRoot?: boolean;
    vault: DendronVault;
    registerFocusNotes?: (name: string, focus: FocusNotesFunction) => () => void;
    onOpenNote?: (note: Note) => void;
  }

  let {
    note,
    isRoot = false,
    vault,
    registerFocusNotes = undefined,
    onOpenNote = undefined,
  }: Props = $props();

  let headerElement: HTMLDivElement;
  let isCollapsed = $state(true);
  let isDropTarget = $state(false);

  // The engine mutates Note objects in place, so their fields are invisible
  // to fine-grained reactivity. This view-model re-reads them whenever the
  // tree revision bumps, which is what actually reaches the template.
  const vm = $derived.by(() => {
    void $treeRevision;
    return {
      children: note.children,
      title: note.title,
      file: note.file,
      canDrag: canDragNote(),
    };
  });
  const isActive = $derived(vm.file && $activeFile === vm.file);

  const icon: Attachment = function (node) {
    node.appendChild(getIcon("right-triangle")!);
  };

  function openNoteFile(target: undefined | OpenFileTarget) {
    openFile(getPlugin().app, note.file, { openTarget: target });
  }

  function activate() {
    if (suppressNextClick) {
      suppressNextClick = false;
      return;
    }
    onOpenNote?.(note);
    openNoteFile(undefined);
    isCollapsed = false;
  }

  function onSelfKeydown(e: KeyboardEvent) {
    if (e.key !== "Enter" && e.key !== " ") return;
    e.preventDefault();
    activate();
  }

  function onIconKeydown(e: KeyboardEvent) {
    if (e.key !== "Enter" && e.key !== " ") return;
    e.preventDefault();
    e.stopPropagation();
    isCollapsed = !isCollapsed;
  }

  async function createCurrentNote(fileType: CreatableFileType) {
    const path = note.getPath(true);
    const plugin = getPlugin();
    const file = await vault.createNote(path, fileType);
    openFile(plugin.app, file);
  }

  function deleteCurrentNote() {
    const plugin = getPlugin();
    if (!note.file) return;
    if (plugin.settings.deleteMethod === "moveToTrash")
      plugin.app.vault.trash(note.file, true);
    else if (plugin.settings.deleteMethod === "deletePermanently")
      plugin.app.vault.delete(note.file);
  }

  function openLookup(fileType: CreatableFileType) {
    const { app, workspace } = getPlugin();
    new LookupModal(app, workspace, note.getPath(true), fileType).open();
  }

  function canDragNote() {
    return !isRoot && !isSyntheticTreeNote(note);
  }

  function canDropDraggedNote() {
    if (!namespaceDragState.current || namespaceDragState.current.vault !== vault) return false;
    return validateNamespaceMoveEndpoints(namespaceDragState.current.note, note).length === 0;
  }

  function onDragStart(e: DragEvent) {
    if (!canDragNote()) {
      e.preventDefault();
      return;
    }

    namespaceDragState.current = { note, vault };
    if (e.dataTransfer) {
      e.dataTransfer.effectAllowed = "move";
      e.dataTransfer.setData("text/plain", note.getPath(true));
    }
  }

  function onDragEnd() {
    namespaceDragState.current = undefined;
  }

  function onDragOver(e: DragEvent) {
    if (!canDropDraggedNote()) {
      isDropTarget = false;
      return;
    }

    e.preventDefault();
    if (e.dataTransfer) e.dataTransfer.dropEffect = "move";
    isDropTarget = true;
  }

  function onDragLeave() {
    isDropTarget = false;
  }

  async function onDrop(e: DragEvent) {
    isDropTarget = false;
    if (!canDropDraggedNote() || !namespaceDragState.current) return;

    e.preventDefault();
    const source = namespaceDragState.current;
    namespaceDragState.current = undefined;
    await vault.moveNamespace(source.note, note);
  }

  function canMoveNote() {
    return canDragNote();
  }

  function openMoveModal() {
    new MoveNamespaceModal(getPlugin().app, vault, note).open();
  }

  async function copyPath() {
    const path = note.file ? note.file.path : note.getPath();
    await navigator.clipboard.writeText(path);
    new Notice("Path copied to clipboard");
  }

  function buildMenu(): Menu {
    const menu = new Menu();

    if (note.file) {
      menu.addItem((item) => {
        item
          .setTitle("Open in new tab")
          .setIcon("lucide-file-plus")
          .onClick(() => openNoteFile("new-tab"));
      });

      menu.addItem((item) => {
        item
          .setTitle("Open to the right")
          .setIcon("lucide-separator-vertical")
          .onClick(() => openNoteFile("new-leaf"));
      });

      if (Platform.isDesktopApp) {
        menu.addItem((item) => {
          item
            .setTitle("Open in new window")
            .setIcon("lucide-maximize")
            .onClick(() => openNoteFile("new-window"));
        });
      }
      menu.addSeparator();
    }

    if (!isRoot && canMoveNote()) {
      menu.addItem((item) => {
        item
          .setTitle("Move namespace to…")
          .setIcon("lucide-folder-input")
          .onClick(openMoveModal);
      });
    }

    if (!isRoot) {
      menu.addItem((item) => {
        item.setTitle("Copy path").setIcon("lucide-copy").onClick(() => void copyPath());
      });
    }

    if (!isRoot) menu.addSeparator();

    if (!note.file) {
      menu.addItem((item) => {
        item
          .setTitle("Create Current Markdown Note")
          .setIcon("create-new")
          .onClick(() => createCurrentNote("md"));
      });
      menu.addItem((item) => {
        item
          .setTitle("Create Current Canvas")
          .setIcon("create-new")
          .onClick(() => createCurrentNote("canvas"));
      });
    }

    menu.addItem((item) => {
      item
        .setTitle("Create Markdown Child")
        .setIcon("plus")
        .onClick(() => openLookup("md"));
    });
    menu.addItem((item) => {
      item.setTitle("Create Canvas Child").setIcon("plus").onClick(() => openLookup("canvas"));
    });

    if (note.file) {
      menu.addSeparator();
      menu.addItem((item) => {
        item.setTitle("Delete Note").setIcon("trash").onClick(deleteCurrentNote);
      });
    }

    return menu;
  }

  let lastMenuOpenTime = 0;

  function menuAlreadyOpenRecently() {
    return Date.now() - lastMenuOpenTime < 700;
  }

  function openMenu(e: MouseEvent) {
    e.preventDefault();
    if (menuAlreadyOpenRecently()) return;
    lastMenuOpenTime = Date.now();
    buildMenu().showAtMouseEvent(e);
  }

  function openMenuAtPosition(x: number, y: number) {
    if (menuAlreadyOpenRecently()) return;
    lastMenuOpenTime = Date.now();
    buildMenu().showAtPosition({ x, y });
  }

  let longPressTimer: number | undefined;
  let longPressStart: { x: number; y: number } | null = null;
  let suppressNextClick = false;

  function clearLongPressTimer() {
    if (longPressTimer !== undefined) {
      clearTimeout(longPressTimer);
      longPressTimer = undefined;
    }
  }

  // The menu opens while the long-press touch is still held down. When the
  // finger finally lifts, that release sequence (pointerup, touchend, click,
  // compatibility mouse events) fires right where the menu just appeared —
  // dismissing it or activating whatever sits under the finger. Swallow the
  // release of exactly the held pointer so the menu survives for a fresh tap.
  function swallowHeldRelease(pointerId: number) {
    const types = ["pointerup", "pointercancel", "touchend", "mousedown", "mouseup", "click"];
    let sawRelease = false;
    let finished = false;

    const cleanup = () => {
      if (finished) return;
      finished = true;
      window.clearTimeout(fallbackTimer);
      for (const type of types) {
        window.removeEventListener(type, handler, true);
      }
    };

    const handler = (e: Event) => {
      if (finished) return;
      if (e instanceof PointerEvent && e.pointerId !== pointerId) return;
      e.stopPropagation();
      if (e.cancelable) e.preventDefault();
      if (e.type === "pointerup" || e.type === "pointercancel" || e.type === "touchend") {
        sawRelease = true;
      }
      if (e.type === "click" || (sawRelease && (e.type === "mouseup" || e.type === "mousedown"))) {
        cleanup();
      }
    };

    for (const type of types) {
      window.addEventListener(type, handler, true);
    }

    const fallbackTimer = window.setTimeout(cleanup, 1500);
  }

  function onPointerDown(e: PointerEvent) {
    if (e.pointerType === "mouse" || e.button !== 0) return;
    clearLongPressTimer();
    const startX = e.clientX;
    const startY = e.clientY;
    const pointerId = e.pointerId;
    longPressStart = { x: startX, y: startY };
    longPressTimer = window.setTimeout(() => {
      longPressTimer = undefined;
      suppressNextClick = true;
      swallowHeldRelease(pointerId);
      openMenuAtPosition(startX, startY);
    }, 500);
  }

  function onPointerMove(e: PointerEvent) {
    if (longPressTimer === undefined || !longPressStart) return;
    if (Math.hypot(e.clientX - longPressStart.x, e.clientY - longPressStart.y) > 10) {
      clearLongPressTimer();
    }
  }

  function onPointerEnd() {
    clearLongPressTimer();
    longPressStart = null;
  }

  let expandTransitionWaiter: Promise<void> = Promise.resolve();
  let expandTransitionEnd: (value: void) => void;
  function expandTransitionStart() {
    expandTransitionWaiter = new Promise((resolve) => {
      expandTransitionEnd = resolve;
    });
  }

  const childrenFocus = createFocusRegistry<string>();

  export const focusNotes = async (pathNotes: Note[]) => {
    const nextNote = pathNotes.shift();

    if (nextNote) {
      isCollapsed = false;

      let focusFN: FocusNotesFunction | undefined;
      for (let i = 0; i < 20 && !focusFN; i++) {
        await tick();
        focusFN = childrenFocus.get(nextNote.name);
        if (!focusFN) await new Promise((resolve) => setTimeout(resolve, 25));
      }
      if (!focusFN) return false;

      if (pathNotes.length === 0) await expandTransitionWaiter;

      return await focusFN(pathNotes);
    }

    headerElement.scrollIntoView({
      block: "center",
    });
    return true;
  };

  onMount(() => registerFocusNotes?.(note.name, focusNotes));

</script>

<div class={`tree-item is-clickable${isCollapsed ? " is-collapsed" : ""}`}>
  <div
    class={`tree-item-self is-clickable mod-collapsible${isActive ? " is-active" : ""}${isDropTarget ? " is-drop-target" : ""}`}
    onclick={activate}
    onkeydown={onSelfKeydown}
    role="treeitem"
    tabindex={0}
    aria-expanded={vm.children.length > 0 ? !isCollapsed : undefined}
    aria-selected={!!isActive}
    oncontextmenu={openMenu}
    onpointerdown={onPointerDown}
    onpointermove={onPointerMove}
    onpointerup={onPointerEnd}
    onpointercancel={onPointerEnd}
    draggable={vm.canDrag}
    ondragstart={onDragStart}
    ondragend={onDragEnd}
    ondragover={onDragOver}
    ondragleave={onDragLeave}
    ondrop={onDrop}
    bind:this={headerElement}
  >
    {#if vm.children.length > 0}
      <div
        class={`tree-item-icon collapse-icon${isCollapsed ? " is-collapsed" : ""}`}
        {@attach icon}
        role="button"
        tabindex={0}
        aria-label={isCollapsed ? "Expand" : "Collapse"}
        onclick={(e) => {
          e.stopPropagation();
          isCollapsed = !isCollapsed;
        }}
        onkeydown={onIconKeydown}
      ></div>
    {/if}
    <div class="tree-item-inner">
      {vm.title + (isRoot && $showVaultPath ? ` (${vault.config.name})` : "")}
    </div>
    {#if !vm.file}
      <div class="dendron-tree-not-found"></div>
    {/if}
  </div>
  {#if vm.children.length > 0 && !isCollapsed}
    <div
      class="tree-item-children"
      role="group"
      transition:slide={{ duration: 100 }}
      onintrostart={expandTransitionStart}
      onintroend={() => {
        // expandTransitionEnd is dyanmic listener
        expandTransitionEnd();
      }}
    >
      {#each vm.children as child (child.name)}
        <NoteComponent
          note={child}
          {vault}
          registerFocusNotes={childrenFocus.register}
          {onOpenNote}
        />
      {/each}
    </div>
  {/if}
</div>

<style>
  .tree-item-self.is-drop-target {
    background: var(--background-modifier-hover);
    box-shadow: inset 0 0 0 1px var(--interactive-accent);
  }

  .dendron-tree-not-found {
    background: rgb(var(--callout-warning));
    width: var(--size-4-2);
    height: var(--size-4-2);
    border-radius: 100%;
    flex-shrink: 0;
    margin-left: var(--size-2-3);
    align-self: center;
  }
</style>
