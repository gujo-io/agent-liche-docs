# Asking your folders

[Guide home](../README.md) · [한국어](../../docs/folders.md)

> The features on this page are in the Mac version. The Windows version does not have them.

When you register a folder, Liche finds its file names and Markdown text, and you can ask questions about it in a chat. Start from **Folders** on the left of the work window.

## Registering a folder

1. Click **Folders › Add folder** and choose a folder.
2. If macOS asks whether Liche may access it, click **Allow**.

Liche puts a small marker folder named `.liche` inside and adds the line `.liche/` to `.gitignore`, so that git skips the marker. If there is no `.gitignore`, she creates one. The index stays in the app's own data folder. She does not change your other files. To unregister the folder, click **Remove lich** in the explorer. This deletes only the marker and leaves the line in `.gitignore` and your other files.

Liche does not read build output, caches, repository data, or folders with private keys and credentials.

## Searching

**Search** finds file names, folder names, and Markdown text. You can also limit it to names. At first it covers only folders on this computer. Folders on another computer appear only when [Connecting to other devices](privacy.md#connecting-to-other-devices) is on.

## Folder chat

Click **Folder chat › New chat**, choose a folder, and send your question. Claude Code or Codex reads the text in that folder and answers.

- A chat is **Read only** at first. Liche only reads and searches the folder.
- To let her edit files, open **Answering AI, instructions, file access** when you start the chat and switch from **Read only** to **File access**. She then reads and edits text and code inside that folder only, and saves without asking each time.
- A folder chat is deleted 90 days after its last message. Daily, Work, and bot chats are kept.
- The folder's text can go to the agent's AI service. Do not register a folder whose contents must not leave your computer.

## Folder groups

Put several folders in a group to ask them all at once.

1. Click **Folders › Add group**.
2. Enter a **Group name**, choose the **Folders in the group**, and click **Save**.
3. Choose the group and send your question. The sources in the answer say which folder they came from.

A group chat reads text and code files only, not PDFs or pictures. Deleting a group leaves its folders and files as they are.
