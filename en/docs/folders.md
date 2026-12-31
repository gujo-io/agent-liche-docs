# Asking your folders

[Guide home](../README.md) · [한국어](../../docs/folders.md)

> The features on this page are in the Mac version. The Windows version does not have them.

When you register a folder, Liche finds its file names and Markdown text, and you can ask questions about it in a chat. Start from **Folders** on the left of the work window.

## Registering a folder

1. Click **Folders › Add folder** and choose a folder. You cannot register your home folder itself, so choose a folder inside it.
2. When you open or register Desktop, Documents, Downloads, or a drive, macOS may ask whether Liche may access it. Click **Allow** if she may read it.

If you do not allow it, the list shows "The folder cannot be read." instead. You can change this later in **System Settings › Privacy & Security › Files & Folders**.

Liche puts a small marker folder named `.liche` inside and adds the line `.liche/` to `.gitignore`, so that git skips the marker. If there is no `.gitignore`, she creates one. The index stays in the app's own data folder. She does not change your other files. To unregister the folder, click **Remove Liche marker** in the explorer. This deletes only the marker and leaves the line in `.gitignore` and your other files.

Liche does not read build output, caches, repository data, or folders with private keys and credentials.

## Searching

**Search** finds file names, folder names, and Markdown text. You can also limit it to names. It covers only folders on this computer. In rare cases, when macOS loses file events for a long time, search can learn of a changed file up to 25 minutes later in a folder nobody opens.

Search does not enter drives mounted inside a registered folder, photo libraries, or the folders of the Music, TV, GarageBand, Logic, and Photo Booth apps. To search inside one of them, register that folder itself. macOS may then ask whether Liche may access it.

## Folder chat

Click **Folder chat › New chat**, choose a folder, and send your question. Claude Code or Codex reads the text in that folder and answers.

- A chat is **Read only** at first. Liche only reads and searches the folder.
- To let her edit files, open **Answering AI, instructions, file access** when you start the chat and switch from **Read only** to **File access**. She then reads and edits text and code inside that folder only, and saves without asking each time.
- Waiting follows the same rule as Daily, Work, and bot chats. After 2 minutes without word Liche says it takes longer and keeps waiting, and after 30 minutes without word she stops. If the agent's program ends, she tells you at once. The same holds for group chats ([Reply waiting times](first-run.md#reply-waiting-times)).
- Folder chats never go away by themselves.
- The folder's text can go to the agent's AI service. Do not register a folder whose contents must not leave your computer.

### Deleted chats

**Delete chat** moves a chat to the deleted chats. Click **Show deleted chats** below the chat list to see them. An empty chat leaves nothing there.

- **Restore:** The chat returns to the list with all its messages, and you can go on asking.
- **Delete for good:** Liche asks once and then deletes the chat. This cannot be undone.

Deleted chats do not go away by themselves. If you do not want to keep a chat, also click **Delete for good**. The connected agent's own record is not Liche's and is not deleted by either action.

## Folder groups

Put several folders in a group to ask them all at once.

1. Click **Folders › Add group**.
2. Enter a **Group name**, choose the **Folders in the group**, and click **Save**.
3. Choose the group and send your question. The sources in the answer say which folder they came from.

A group chat reads text and code files only, not PDFs or pictures. Deleting a group leaves its folders and files as they are.
