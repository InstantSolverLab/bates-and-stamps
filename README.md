# Bates & Stamps

Bates-number a document production, add a confidentiality label to every page, and stamp or sign PDFs. Everything runs in your browser. It's free, works offline, and your files are never uploaded.

**Use it now: [instantsolverlab.github.io/bates-and-stamps](https://instantsolverlab.github.io/bates-and-stamps/)**

No account, no install, and no need to know anything about GitHub. Just open the link.

---

## What it does

- **Bates numbering** across any number of PDFs, in the order you choose, with a prefix, a starting number, zero-padding and an optional suffix (for example `NWF000001`).
- **Confidentiality label** on every page, typed in or picked from common ones such as *Confidential – Subject to Protective Order*, *Highly Confidential – Attorneys' Eyes Only*, *Privileged & Confidential* or *Without Prejudice*.
- **A production index (CSV)** listing the first and last Bates number, page count, original file name and produced file name for each document.
- **Files named by their Bates range**, for example `NWF000001-NWF000004.pdf`, plus an optional single combined PDF.
- **Stamps**: Approved, Received, Paid, Reviewed, Rejected, Void, Confidential, Draft, Final, Copy, Exhibit, or your own text. A stamp can fill in the date, the time and your name automatically.
- **Signatures and pictures**: place a PNG or JPEG of your signature anywhere on a page.

## Use it offline

The whole tool is a single HTML file, `index.html` in this repository.

- **From the website:** open the link above, then save the page with **Ctrl + S** (Windows/Linux) or **⌘ + S** (Mac). Open the saved file any time, with or without an internet connection.
- **From this repository:** click `index.html`, then **Download raw file**, and open the file in your browser.

Once the page has loaded it needs no internet connection.

## How to use it

### 1. Add your PDFs
Drop your PDFs onto the page in the order you want them numbered, or click **Choose PDFs**. Each file shows its page count and the Bates numbers it will get. Use the **↑** buttons to change the order, **Add more** to add files and **✕** to remove one. The numbering updates straight away.

### 2. Set the Bates numbers
In the **Bates numbers** tab, set:

| Setting | What it does |
|---|---|
| Prefix | Text before the number, such as a case or client code |
| Start at | The first number |
| Digits | How many digits to pad the number to (1–12) |
| Suffix | Optional text after the number |
| Where | Which corner or edge of the page the number goes in |

The line underneath shows the full range for the whole production, for example `NWF000001 to NWF000008 · 8 pages`.

### 3. Add a confidentiality label (optional)
Type a label or choose a common one, then pick where it goes on the page. Under **Look** you can change the font (Helvetica, Times or Courier), size, colour, background (white box, white box with border, or none) and distance from the edge of the page.

### 4. Choose the output
- **Name the files by their Bates range** is on by default.
- Tick **Also make one combined PDF** to get every page in a single file as well.
- A production index (CSV) is always included when Bates numbering is on.

### 5. Stamp and sign (optional)
Switch to the **Stamps** tab.

1. Type your name once. It goes on the Approved, Received and Reviewed stamps.
2. Pick a stamp, then click the page where it should go.
3. Drag the stamp to move it, or drag its corner to resize it.
4. With a stamp selected you can change its text and second line. The second line can use `{date}`, `{time}` and `{name}`. You can also change its colour, tilt, size and strength, put it **on every page of this file**, or **copy it to all files**.

To sign, click **Signature or picture**, choose an image of your signature, and click where it should go.

### 6. Download
Click **Download**. With Bates numbering on, you get one zip, `Production <first number>.zip`, containing:

```
NWF000001-NWF000004.pdf
NWF000005-NWF000007.pdf
NWF000008.pdf
NWF000001-NWF000008 (combined).pdf   ← if you ticked "combined"
Production index.csv
```

With Bates numbering off, you get your stamped PDFs. A single file downloads as a PDF and several files come as a zip.

## Privacy

- Your PDFs are read and changed entirely inside your browser, and nothing is sent anywhere.
- The page's Content Security Policy (`default-src 'none'`) blocks all network requests, so the tool can't upload your files even by accident.
- Your settings (prefix, label, name and so on) are remembered in your browser for next time. Your documents are not stored.

## Requirements

A modern desktop browser, such as Chrome, Edge, Firefox or Safari. Nothing else needs to be installed.

## License

MIT. Free to use, change and share.

Bundled third-party code, with their licenses included in the file:

- [pdf-lib](https://github.com/Hopding/pdf-lib): MIT
- [PDF.js](https://github.com/mozilla/pdf.js) (Mozilla Foundation): Apache 2.0
- [pako](https://github.com/nodeca/pako): MIT / zlib
- [fflate](https://github.com/101arrowz/fflate): MIT
- [tslib](https://github.com/microsoft/tslib): 0BSD
