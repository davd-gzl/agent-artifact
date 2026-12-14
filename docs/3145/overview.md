# Document actions on right-click and Shift+F10
Standard review.
PR: [suitenumerique/docs#3145](https://github.com/suitenumerique/docs/pull/3145)

## TLDR

To reach a document's actions, such as copy link, duplicate or delete, a user had to click the small "..." button on its row. With this change, a right-click on a row in the document list or the sidebar opens the same actions where the mouse is. Shift+F10 opens them for the row that has keyboard focus. The actions, their permissions and their dialogs are the ones the "..." button already shows, so the two menus cannot drift apart.

## The context menu provider

`ContextMenuProvider` comes from the UI kit, `@gouvfr-lasuite/ui-components`, and the version the lockfile pins, 1.5.0, already exports it. It draws one menu for the whole app at a given point on screen, from a list of items handed to it. Any component below it calls `useContextMenuContext()` and gets three calls back: `open({ position, items, onBlur })`, `close()` and `updateItems(items)`. Only one such menu is on screen at a time, and opening a second calls the first one's `onBlur`. The change wraps the whole app in it inside [`ThemeProvider`](https://github.com/suitenumerique/docs/pull/3145/files#diff-64c69e825bf09ea05b065dc12f5d0258226f0783991594c182b9032f45a81beeR15). The UI kit had a menu that opens at the pointer, so the change needed no CSS workaround and no new prop in the library, the two options issue [#3016](https://github.com/suitenumerique/docs/issues/3016) weighed.

## The context-menu request

A row does not open the menu itself. A right-click or Shift+F10 on it records a *request*: the document's id, the point where the menu goes and the element to focus afterwards. [`useDocContextMenuRequest`](https://github.com/suitenumerique/docs/pull/3145/files#diff-6272acd708621114dc98afd390e3377a15141f03b31e73bc1d4aea87d41b8403R28-R49) holds it as React state. The row passes the request down to `DocToolBox`, the component behind the "..." button. Because the request lives in the row, the row can show itself as active while the menu is open, through `isContextMenuOpen`. The request clears itself when the document changes or the row becomes disabled: a deleted document, a row being dragged, or a Trash row the user cannot restore.

## One owner for the actions

`DocToolBox` already builds the action list, checks each permission and holds every dialog: share, move, delete, history. [`useDocContextMenu`](https://github.com/suitenumerique/docs/pull/3145/files#diff-d95929ef70bbb529b8bb08e0181817e0edbdab188499452743bcd77320433cdeR457-R477) runs inside it and turns that list into the provider's items. Hidden actions drop out, and a label that is a React node, such as "Present" with its shortcut hint, takes a plain-text `contextMenuLabel` instead. When the user picks an item, the original callback runs inside `DocToolBox`, so a dialog it opens belongs to `DocToolBox` as it does from the "..." button.

## Focus after the menu closes

A keyboard user expects to land back on the row they started from. The hook remembers what had focus when the menu opened. When the menu closes, [the dismissal effect](https://github.com/suitenumerique/docs/pull/3145/files#diff-fc5c7fca4ac47e335d6cd7686560ffaf46f566fcad5fcda0db466489322fb0d5R122-R148) puts focus back on the row's focus target, but only where focus has gone nowhere else. A dialog that an action opened keeps focus, and so does a click elsewhere on the page. A capture-phase `pointerdown` listener on the document notices that click and marks the request as not restoring focus. A second right-click closes the menu at once, so the browser's own menu can open for it.

## Keeping one menu on screen

The "..." dropdown and the context menu are two different menus. When a context menu opens, the hook sends a `DOC_CONTEXT_MENU_OPEN` event on `document`, and [every open "..." dropdown closes on it](https://github.com/suitenumerique/docs/pull/3145/files#diff-d95929ef70bbb529b8bb08e0181817e0edbdab188499452743bcd77320433cdeR239-R246). The provider already closes the previous context menu when a new one opens.

## What the feature is

A user right-clicks a document in the home list, in Trash where they may restore it, or in the sidebar tree, a nested sub-page included. A menu opens under the mouse with the same actions the "..." button lists for that document. With the keyboard, the user focuses a row and presses Shift+F10, and the same menu opens on the row. Escape or a click outside closes it.

## How it works, in 5 steps

1. The user right-clicks the sidebar row of sub-page `child`. The row's `onContextMenu` calls `preventDefault()`, so the browser's menu does not open. It records `{ docId: 'child', position: { x: 64, y: 72 }, focusTarget: <the tree row> }`.
2. The row re-renders with that request, keeps its "..." actions mounted through `isContextMenuOpen`, and passes the request down to `DocToolBox`.
3. `useDocContextMenu` sees a new request. It sends `DOC_CONTEXT_MENU_OPEN` and calls `menu.open()` at `{ x: 64, y: 72 }` with the items `DocToolBox` would show for `child`: Copy link, Duplicate, Move to my docs and the rest the user's permissions allow.
4. The user picks Duplicate. Its callback runs, the provider closes the menu and calls `onBlur`.
5. `onBlur` hands the closed request back to the row, which clears it. Focus goes back to the tree row, unless a dialog or another element took it.

For Shift+F10 the browser sends the same `contextmenu` event to the focused row, and Chromium puts its position at the middle of the row. A sub-page's focusable element is the tree row around its link, so [`DocSubPageItem`](https://github.com/suitenumerique/docs/pull/3145/files#diff-3a7fe5264889d4c44053806bb3de829c51538411361ed7d83ca909c3ea9de9e3R131-R152) adds a native listener on that row too.

## The parts, at a glance

| Part | File | Job |
| --- | --- | --- |
| `ContextMenuProvider` | [`ThemeProvider.tsx`](https://github.com/suitenumerique/docs/pull/3145/files#diff-64c69e825bf09ea05b065dc12f5d0258226f0783991594c182b9032f45a81beeR15) | Draws the single app-wide menu at a point |
| `useDocContextMenuRequest` | [`useDocContextMenuRequest.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-6272acd708621114dc98afd390e3377a15141f03b31e73bc1d4aea87d41b8403R19-R61) | Turns a right-click or Shift+F10 on a row into a request |
| `useDocContextMenu` | [`useDocContextMenu.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-fc5c7fca4ac47e335d6cd7686560ffaf46f566fcad5fcda0db466489322fb0d5R21-R149) | Opens the menu from `DocToolBox`'s actions and puts focus back afterwards |
| `DocToolBox` | [`DocToolBox.tsx`](https://github.com/suitenumerique/docs/pull/3145/files#diff-d95929ef70bbb529b8bb08e0181817e0edbdab188499452743bcd77320433cdeR457-R477) | Owns the actions, their permissions and their dialogs for both menus |
| Sidebar rows | `DocTreeRoot.tsx`, `DocSubPageItem.tsx`, `DocTreeItemActions.tsx` | Take the request and pass it down to `DocToolBox` |
| Grid rows | `DocsGridItem.tsx`, `DocsGridActions.tsx` | The same for the home list and Trash |
| `isContextMenuOpen` | [`useTreeItemActions.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-5386e79360244681e3e32f2c84c128e756ef37470b8bfd3f56c2de68e4c3c278R173-R174) | Keeps a row's actions mounted and its keys quiet while the menu is open |

## What a user notices

- A right-click on a document row, in the list, in Trash or in the sidebar, shows the app's menu in place of the browser's. A long press on Android sends the same event, so it shows the app's menu too. Copy link stays the first item in that menu.
- Shift+F10 on a focused row opens the same menu on that row.
- The sidebar row stays highlighted while its menu is open.
- A right-click on a deleted document, a row being dragged, or a Trash row the user cannot restore still shows the browser's menu.

## Words used here

| Name | What it is |
| --- | --- |
| `ContextMenuProvider` | UI kit component that draws one menu for the app at a point on screen, with `open`, `close` and `updateItems` |
| context-menu request | `{ docId, position, focusTarget }`, held by a row from the right-click until the menu closes |
| `focusTarget` | The element focus returns to: the sidebar's `.c__tree-view--row`, otherwise the element that got the event |
| `DOC_CONTEXT_MENU_OPEN` | The event `docs:document-context-menu-open`, sent on `document` each time a context menu opens, which closes any open "..." dropdown |
| `isContextMenuOpen` | True while a row holds a request, so its actions stay mounted and its arrow keys do not move between actions |
| `contextMenuLabel` | Plain-text label for an action whose button label is a React node |
| Shift+F10 | The keyboard shortcut browsers turn into a `contextmenu` event on the focused element |

<details><summary>Read the code in this order</summary>

`hot` is the risky code to read closely, `warm` other code, `cold` a test or a generated file.

### 1. `warm` · The request, [`src/frontend/apps/impress/src/features/docs/doc-management/hooks/useDocContextMenuRequest.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-6272acd708621114dc98afd390e3377a15141f03b31e73bc1d4aea87d41b8403R28-R49)
Decides which right-clicks belong to a row and records where the menu opens and where focus returns.
**If wrong:** the browser's menu opens over the app's, or the app's menu opens for a disabled row.
```ts
      event.preventDefault();
      event.stopPropagation();
      setRequest({
        docId,
        position: { x: event.clientX, y: event.clientY },
        focusTarget: row.closest<HTMLElement>('.c__tree-view--row') ?? row,
      });
```

### 2. `warm` · Opening the menu, [`src/frontend/apps/impress/src/features/docs/doc-management/hooks/useDocContextMenu.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-fc5c7fca4ac47e335d6cd7686560ffaf46f566fcad5fcda0db466489322fb0d5R80-R108)
Opens the provider's menu once per request and installs the listener that sees the next click.
**If wrong:** the menu opens twice, keeps a stale action list, or leaves a listener on `document`.
```ts
    document.dispatchEvent(new Event(DOC_CONTEXT_MENU_OPEN));
    menu.open({
      position: contextMenuRequest.position,
      items: menuItems,
      onBlur: () => {
        document.removeEventListener('pointerdown', handlePointerDown, true);
```

### 3. `warm` · Putting focus back, [`src/frontend/apps/impress/src/features/docs/doc-management/hooks/useDocContextMenu.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-fc5c7fca4ac47e335d6cd7686560ffaf46f566fcad5fcda0db466489322fb0d5R122-R148)
Releases the row's request and returns focus to the row where nothing else took it.
**If wrong:** a keyboard user loses their place, or focus jumps out of a dialog an action opened.
```ts
    onContextMenuClose?.(dismissed.request);
    setDismissed(undefined);
    if (isModalOpen) {
      return;
    }
```

### 4. `warm` · The action list, [`src/frontend/apps/impress/src/features/docs/doc-management/components/DocToolBox.tsx`](https://github.com/suitenumerique/docs/pull/3145/files#diff-d95929ef70bbb529b8bb08e0181817e0edbdab188499452743bcd77320433cdeR457-R477)
Feeds the menu the same options the "..." button shows, with plain-text labels.
**If wrong:** the two menus show different actions, or one an action the user may not run.
```tsx
  const menuOptions: DropdownMenuItemWithNodeLabel[] =
    optionsDefault ?? options;
  useDocContextMenu({
    contextMenuRequest,
    onContextMenuClose,
    isModalOpen,
```

### 5. `warm` · The sub-page row, [`src/frontend/apps/impress/src/features/docs/doc-tree/components/DocSubPageItem.tsx`](https://github.com/suitenumerique/docs/pull/3145/files#diff-3a7fe5264889d4c44053806bb3de829c51538411361ed7d83ca909c3ea9de9e3R131-R152)
Listens on the focusable tree row, so Shift+F10 on a sub-page reaches the request.
**If wrong:** Shift+F10 on a nested page opens the browser's menu.
```tsx
    const handleRowContextMenu = (event: MouseEvent) => {
      if (event.target === row) {
        onContextMenu(event);
      }
    };
```

### 6. `hot` · Showing the actions, [`src/frontend/apps/impress/src/features/docs/doc-tree/hooks/useTreeItemActions.ts`](https://github.com/suitenumerique/docs/pull/3145/files#diff-5386e79360244681e3e32f2c84c128e756ef37470b8bfd3f56c2de68e4c3c278R173-R174)
Keeps the row's actions, and so `DocToolBox`, mounted while the menu is open.
**If wrong:** `DocToolBox` unmounts mid-action and takes its dialogs with it.
```ts
  const isShown =
    isMobile || isMenuOpen || isContextMenuOpen || isPointerOver || isActive;
```

### 7. `warm` · The grid row, [`src/frontend/apps/impress/src/features/docs/docs-grid/components/DocsGridItem.tsx`](https://github.com/suitenumerique/docs/pull/3145/files#diff-4edd7467482bfe24f02a57fcf9723db4a3d93150320de3272eaeb40d02062098R37-R40)
Turns the request off while dragging and for Trash rows the user cannot restore.
**If wrong:** Trash shows a menu with no action in it.
```tsx
  const { onContextMenu, ...contextMenuProps } = useDocContextMenuRequest(
    doc.id,
    dragMode || (isInTrashbin && !doc.abilities.restore),
  );
```

</details>
