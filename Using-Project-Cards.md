# Table of Content
1. [Handling Cards and Columns](#handling-cards-and-columns)
    - [Navigating](#navigating)
    - [Moving Items](#moving-items)
      - [Columns](#columns)
      - [Cards](#cards)
    - [Adding Items](#adding-items)
2. [Linking Repositories](#linking-repositories)
3. [Automation](#automation)
    - [Column Automation Setup](#column-automation-setup)
    - [Managing Automation](#managing-automation)
4. [Issues](#issues)
    - [Creating and Adding an Issue](#creating-and-adding-an-issue)
5. [Pull Requests](#pull-requests)

## Handling Cards and Columns
[🔝](#table-of-content) 

The :octocat: project boards depend highly on GUI based user interactions. Clicking and dragging are the primary means of manipulating items; however, there are also built-in shortcuts. A quick reference to keyboard shortcuts can be accessed with :question:(**`SHIFT + /`**). For clarity, a **`column`** is a container that spans the entire height of the page, and several **`cards`** can be contained within a column; holding information like notes and issues.

### Navigating

Navigation is controlled through either arrow keys or VI/VIM movement key-bindings(**`h,j,k,l`**). 

- :arrow_left: / **`h`** - Move left 
- :arrow_right: / **`l`** - Move right 
- :arrow_down: / **`j`** - Move down 
- :arrow_up: / **`k`** - Move up

Moving left/right is used to maneuver from column to column. While, down/up are used to move in/out of the cards of a column, respectively. When a column is in focus, pressing down will shift focus to the column's first card and continue down to the last. Pressing up will move you back up the chain of cards and shift focus back to the column when at the uppermost card.

### Moving Items
To start moving an item (column/card), use **`enter/space`** to capture it; the item will be highlighted and slightly shift to the right. To cancel a move, press **`escape`**. Once engaged, you can move the object with controls similar to the ones used for navigating. Employ modifier keys are for specific behaviors that can further enhance the mobility of items. 

- **`CMD`**(Mac) / **`CTRL`**(Windows) - Most distant possible position
- **`SHIFT`** - Inverse behavior 

Once in the desired position, press **`enter`** to complete the move.

#### Columns
The shortcuts for moving columns is someone limited because they can only maneuver laterally, so reference left/right navigation controls above for single position motions. The only modifier available for columns is **`CMD/CTRL`** option, which will move the column to either the leftmost or rightmost position.

#### Cards
Since cards can change position within their current column, as well as, shift between columns; they have more robust maneuvering options. To change a card's location within a column use the up/down controls. Merely moving a card left/right will move it over one column to the last (bottom) position. Using the **`CMD/CTRL`** modifier will move it to the bottom of the furthest column. The **`Shift`** modifier changes its placement in the new column from bottom to top and works in conjunction with the **`CMD/CTRL`**.

### Adding Items
- Column
  - Click :heavy_plus_sign:**`Add column`** box to the right of the last column.
  - Give a title and select any automation preset, if desired.
  - Click **`Create Column`** button
- Card 
  - Click **:heavy_plus_sign:** in any column.
  - Type in markdown content.
  - Click **`Add`** button
- Repository Content
  - Click :heavy_plus_sign:**`Add cards`** near _filter cards_ input.
  - Drag the object in side-panel to the desired column.


## Linking Repositories 
[🔝](#table-of-content)

Github's project boards allow you to set up tasks and maintain notes for your team. It also provides for the integration of Github repository workflow, i.e., issues and pull requests. To access this workflow, you must link a repository (up to 5 on an organization board), and automation presets (covered in the next [section](https://github.com/orgs/Code-with-Us/projects/3#card-19280609)).

To link a repository to the board:
1. Click on :hamburger:**`Menu`** next to Fullscreen button
   - A sidebar will open  
2. Click on **`...`** for a dropdown menu and select **`Settings`**
3. On the settings page, click the **`Linked repositories`** tab.
4. Click the **`Link a repository`** button.
5. Search for a repository using the input modal and click **`Link`** to complete the task.

The repository should then show up in the list. There is an **`Unlink`** button next to each item, which is self-explanatory. 

## Automation
[🔝](#table-of-content)

As aforementioned, Github project boards can integrate repository collaboration workflows, such as issues and pull requests. The project board can take it a step forward by automating the placement of issues based on events. There are a few automated presets for columns and further customization after automation is set up.

### Column Automation Setup

- Click **`...`** button at the top right-hand corner of the desired column.
- Select **`Manage automation`** in the dropdown.
- In the modal, select one of the four preset options.
- Select the desired settings in the extended modal
- When done, click **`Update automation`** button.
- At the bottom of the column, a bar stating that the column is automated and preset you selected should appear.

### Managing Automation

- Click the **`manage`** link in the bottom bar of the column.
- Change the settings in the modal.
- Click **`Update automation`** button

## Issues
[🔝](#table-of-content)

The board is a great way to identify steps, track progress, and overall manage a project. However, sometimes steps in the project require further discussion and/or material that is beyond the capabilities of the board; that is a good reason to create an issue.

### Creating and Adding an Issue

There are two ways to create an issue, either via the standard Github process or directly on the project board.

#### Adding an existing issue (Repository generated)
> If automation is appropriately set up, any new issues should be automatically added to the appropriate column.
> 
> Issues can be linked to indirect notes in the board using the issue number preceded by a :hash:


Manually add an issue:
- Click :heavy_plus_sign:**`Add cards`**
- Search and drag the issue from the sidebar to the desired column

#### Creating an issue from the board

- Click **`...`** on the card to become an issue.
- Fill out information in the modal, repository, title, body.
- Click **`Convert to issue`** button.

## Pull Requests
[🔝](#table-of-content)

Create pull requests via the standard method. From there, pull requests of the linked repository are automatically added to configured columns or can be dragged via the :heavy_plus_sign:**`Add cards`** sidebar.

