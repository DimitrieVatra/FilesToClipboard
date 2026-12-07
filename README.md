# FilesToClipboard

[![Purpose Source](https://api.purposesource.org/badge/repo/R_kgDOOAeWjQ.svg)](https://purposesource.org/registry/repo/R_kgDOOAeWjQ)

A small Windows app that copies the names and contents of many files to the clipboard at once, as one block of text. Handy for pasting a set of source files into an AI chat, an issue or a review.

## What it does

- **Collect files:** pick files, pick folders (every file inside, recursively), drag them onto the window, or paste paths from the clipboard. Drag the list to reorder it.
- **Frame them:** write a prefix (text before the files) and a suffix (text after them). Keep several suffixes, each in its own tab, and insert a file's name at the cursor with one click.
- **Copy:** one click puts the prefix, then every file as `"name.ext":` followed by its contents, then the active suffix on the clipboard. The suffix tab is marked as done; **Unresolve** clears the mark.
- **Several collections side by side,** each in its own tab.

## Run it

You need Windows and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```
git clone https://github.com/DimitrieVatra/FilesToClipboard.git
cd FilesToClipboard
dotnet run
```

Or open `FilesToClipboard.sln` in Visual Studio and press F5.

## Licence

[Purpose Source License 1.0](LICENSE.md).

<!-- Purpose Source README kit: start. Purpose Source's adoption tool changes this part only when a maintainer asks it to; to remove it, delete it down to the end line. ps:v1 kit=card+mark+contributors place=auto repo=R_kgDOOAeWjQ fp=b4af50d5 -->
<p>
<a href="https://purposesource.org/registry/repo/R_kgDOOAeWjQ"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.purposesource.org/badge/repo/R_kgDOOAeWjQ-top-dark.svg">
  <img src="https://api.purposesource.org/badge/repo/R_kgDOOAeWjQ-top.svg" width="440" alt="Purpose Source card for DimitrieVatra/FilesToClipboard, live from purposesource.org: who may use it free, and where large companies' licence fees go">
</picture></a>
<br><sub><a href="https://purposesource.org/for/companies#threshold">Which companies need to support charity →</a></sub>
<br><sub><b>Contributing?</b> <a href="https://purposesource.org/for/contributors">Claim the Purpose Source credit for your work →</a></sub>
</p>
<!-- Purpose Source README kit: end -->
