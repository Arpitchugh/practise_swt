# SWT/JFace Learning Path — Build a Simple Item Catalog App

Use this list as a checklist. Do one todo at a time; each builds on the previous. The app you build will be a small **Item Catalog** (product name, SKU, quantity) — perfect practice for your future Inventory Management System.

---

## Phase 1: Shell & Basic Widgets

- [ ] **1.1** Create an SWT `Display` and `Shell` — show a window with a title (e.g. "Item Catalog") that opens and closes cleanly. Use `display.dispose()` and `shell.dispose()` in a proper event loop.
- [ ] **1.2** Add a `Label` and a `Text` field to the shell (e.g. "Product name:" + input). Use a `FillLayout` or `GridLayout` so the layout is readable.
- [ ] **1.3** Add a `Button` that prints the value of the text field to the console when clicked. Use `SelectionListener` or `SelectionAdapter` to handle the click.

---

## Phase 2: Layouts & More Widgets

- [ ] **2.1** Switch to `GridLayout` with 2 columns. Add multiple rows: Product name, SKU, Quantity (use `Text` for all; quantity can be numbers only). Use `GridData` to make the text fields take remaining space.
- [ ] **2.2** Add a second `Button` (e.g. "Clear") that clears all text fields. Reuse the same layout so the UI stays consistent.

---

## Phase 3: Dialogs & Modals

- [ ] **3.1** Show a JFace `MessageDialog` when the user clicks "Save" without filling required fields (e.g. empty product name). Use `MessageDialog.openWarning()` or `openError()`.
- [ ] **3.2** Create a custom **modal dialog** (extend `Dialog` from `org.eclipse.jface.dialogs`) with a title and a single text field (e.g. "Search by SKU"). Add OK/Cancel; when OK is pressed, read the value and use it (e.g. print to console or use later for search).
- [ ] **3.3** Use an `InputDialog` (JFace) somewhere in the app — e.g. "Edit quantity" that pre-fills current quantity and returns the new value on OK.

---

## Phase 4: Tables (ListViewer / TableViewer)

- [ ] **4.1** Add a JFace `TableViewer` to your shell showing a list of items (e.g. 3 columns: Name, SKU, Quantity). Use a simple in-memory list (e.g. `List<Item>`) and set the `ContentProvider` and `LabelProvider` so the table displays the data.
- [ ] **4.2** When the user fills the form and clicks "Add", add the new item to the list and refresh the table (`viewer.refresh()` or `viewer.setInput(...)`). Clear the form after add.
- [ ] **4.3** Add row selection: when the user selects a row, fill the form with that item’s data so they can edit and "Update" (or add an "Update" button that updates the selected item in the list and refreshes the table).

---

## Phase 5: Menus & Actions

- [ ] **5.1** Add a top-level **Menu** with "File" and "Edit". Under File add "Exit" (closes the app). Use `Menu` and `MenuItem` (SWT) or JFace `Action` and `MenuManager` if you prefer.
- [ ] **5.2** Under Edit add "Add Item" (opens/ focuses the form or triggers the same logic as your Add button) and "Clear Form". Wire them to the same logic as your buttons.

---

## Phase 6: H2 Database

- [ ] **6.1** Add the H2 database JAR to your project (Eclipse: add plug-in dependency or add JAR to build path). Create a simple `Connection` to an embedded H2 file URL (e.g. `jdbc:h2:./data/catalog;AUTO_SERVER=TRUE`) and run a single `SELECT 1` to verify the connection.
- [ ] **6.2** Create a table for items (e.g. `id BIGINT AUTO_INCREMENT PRIMARY KEY`, `name VARCHAR(255)`, `sku VARCHAR(64)`, `quantity INT`). Run the DDL in code (or a one-off main) and confirm the table exists (e.g. via H2 console or a small query).
- [ ] **6.3** Implement a small **repository/DAO**: methods to insert one item, select all items, update one item, and delete one item. Use plain JDBC (or a thin wrapper). Keep the DB logic in one place.

---

## Phase 7: Persistence in the App

- [ ] **7.1** On startup, load all items from H2 and set them as input to your `TableViewer`. Replace the in-memory list with the database as the source of truth.
- [ ] **7.2** Wire "Add" to insert into H2 and refresh the table; "Update" to update in H2 and refresh; add a "Delete" button that deletes the selected row from H2 and refreshes the table.
- [ ] **7.3** Add a simple **confirmation dialog** (e.g. `MessageDialog.openConfirm()`) before delete: "Are you sure you want to delete this item?"

---

## Phase 8: Property Sheets & Polish (Optional)

- [ ] **8.1** Explore a **Property Sheet**: use JFace `PropertySheet` and `IPropertySource` (or a simple details panel) so that when the user selects an item in the table, a separate "properties" area shows the same item’s fields in a form (read-only or editable). This is good practice for inventory UIs.
- [ ] **8.2** Add basic validation: SKU not empty, quantity ≥ 0. Show `MessageDialog` when validation fails and don’t save.
- [ ] **8.3** (Optional) Add a simple **wizard** (JFace `Wizard` + `WizardDialog`) for "New Item" with two pages: Page 1 = name + SKU, Page 2 = quantity + notes. On finish, insert into H2 and refresh the table.

---

## Quick reference

| Concept        | SWT/JFace class / idea                    |
|----------------|-------------------------------------------|
| Window         | `Display`, `Shell`                        |
| Layout         | `GridLayout`, `GridData`, `FillLayout`   |
| Buttons/inputs | `Button`, `Text`, `Label`                 |
| Modals         | `Dialog`, `MessageDialog`, `InputDialog`  |
| Tables         | `TableViewer`, `IContentProvider`, `ILabelProvider` |
| Menus          | `Menu`, `MenuItem` or `MenuManager`      |
| DB             | H2 JDBC URL, `Connection`, `Statement`/`PreparedStatement` |

When you’re done, you’ll have practiced: shells, layouts, buttons, text fields, modals, table viewers, menus, H2 setup, and CRUD — a solid base for your Inventory Management System.

**Tip:** Keep one main class that launches the `Shell` and build the UI step by step in that class (or split into smaller parts like `ApplicationWindow` and handlers as you get comfortable).
