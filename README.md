# Little Bookshop AI Chat

A one-page bookshop with an AI assistant, built with TensorPass AI Connect.

**Live demo:** https://muhammedelhawy.github.io/bookshop-ai-chat/

![The assistant asking for approval before reserving a book](approval.png.png)

## How it works

- `search_books` searches the book list in the browser, with no server.
- `reserve_book` makes a demo reservation, only after the visitor approves it.
- A public site key allows a few free answers for each visitor.

## Try asking

- Which book is the shortest?
- Reserve Dune for me.

## What I noticed

- **Easy:** Adding the chat to a plain HTML page took only a few lines.
- **Confusing:** On the site key page, the Revenue share form looked like a required step.
- **Suggestion:** Mark that form as optional.

## Arabic version

**Try it:** https://muhammedelhawy.github.io/bookshop-ai-chat/ar.html

- **Worked well:** the chat, its buttons and the approval card appear in Arabic, right to left.
- **Needed setup:** tool names showed in English until I added `tool-labels`.
- **Needed a workaround:** the field name `title` stayed in English, so the page translates it. `query` still shows in English.
- **Suggestion:** add a setting for field names, like `tool-labels` for tool names.
