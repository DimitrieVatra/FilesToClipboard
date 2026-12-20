# FilesToClipboard

[![Purpose Source](https://api.purposesource.org/badge/repo/R_kgDOWahs7w.svg)](https://purposesource.org/registry/repo/R_kgDOWahs7w)

<!-- Purpose Source README kit: start. Purpose Source's adoption tool changes this part only when a maintainer asks it to; to remove it, delete it down to the end line. ps:v1 kit=card+noname+mark+contributors+maintainers place=auto repo=R_kgDOWahs7w fp=289181ab -->
<p>
<a href="https://purposesource.org/registry/repo/R_kgDOWahs7w"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.purposesource.org/badge/repo/R_kgDOWahs7w-license-noname-dark.svg">
  <img src="https://api.purposesource.org/badge/repo/R_kgDOWahs7w-license-noname.svg" width="440" alt="Purpose Source card for DimitrieVatra/FilesToClipboard, live from purposesource.org: who may use it free, and where large companies' licence fees go">
</picture></a>
<br>Using this at work? <a href="https://purposesource.org/pricing?repo=DimitrieVatra/FilesToClipboard">Check whether your company needs to pay →</a>
<br>Contributing? <a href="https://purposesource.org/for/contributors">Get certified for your charitable work →</a>
<br>Maintain a project? <a href="https://purposesource.org/for/maintainers">Your code can support charities too →</a>
</p>
<!-- Purpose Source README kit: end -->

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
