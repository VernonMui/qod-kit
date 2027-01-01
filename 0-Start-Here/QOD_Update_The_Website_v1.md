# How to update the website

The [website](https://vernonmui.github.io/qod-kit/) shows the files in the [GitHub repository](https://github.com/VernonMui/qod-kit). You change the files on GitHub, and the Main Menu updates by itself.

GitHub is public. Before you add a file, check that it has no student names.

## Add a new file

1. Open the [repository](https://github.com/VernonMui/qod-kit) and sign in.
2. Open the folder where the file belongs, such as `Thesis`, then `Analysis`.
3. Click **Add file**, then **Upload files**, and drag the file in.
4. Click **Commit changes**. This means "save."

The menu lists `.md`, `.html`, `.csv`, and `.py` files. A Word file does not appear in the menu, so add a link to it inside an `.md` page.

## Rename a file

1. Open the file on GitHub and click the pencil button (Edit).
2. Change the name in the box at the top.
3. Click **Commit changes**.

## Fix the links to a renamed file

The Main Menu finds the new name by itself. Links inside other pages do not change, so fix them by hand.

1. Type the **old** file name in the search box at the top of the repository page.
2. Open each file in the results, click the pencil, and replace the old name with the new one.
3. Click **Commit changes**.

Two files often need this: [`README_QOD_File_Map_v7.md`](README_QOD_File_Map_v7.md), which lists every file, and [`site-config.js`](https://github.com/VernonMui/qod-kit/blob/main/site-files/site-config.js), which holds the short notes and the order of the menu. If you skip `site-config.js`, the file still opens, but it may lose its note or move to the end of its list.

## Check your work

1. Wait about two minutes. The website needs time to publish.
2. Open the Main Menu and refresh the page.
3. Click the file you changed.

If a page says the file could not be opened, it lists the current files in the same folder. Click the one you need, then fix the link that sent you there.
