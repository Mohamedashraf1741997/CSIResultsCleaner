# CSI Results Cleaner

Made by **Mohamed Ashraf** [![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed%20Ashraf-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamed-ashraf174)

A small Windows tool that finds the analysis result files of your **ETABS** and **SAFE** models and deletes the ones you choose, to free disk space. Your models and their backups are kept.

![CSI Results Cleaner window](docs/screenshot.png)

## Download
1. Open **Releases** on this page and download `CSIResultsCleaner.exe`. There is nothing to install.
2. Run it. If Windows shows "Windows protected your PC", this is because the file is not digitally signed. Choose **More info**, then **Run anyway** if you trust it.
3. The first time, enter your email and company name. This step needs an internet connection.

Needs Windows 10 or 11 with .NET Framework 4.8.

## Use
1. Choose **Scan whole PC**, **Scan folder** or **Pick models**.
2. Tick the models whose results you want to delete.
3. Click **Delete selected** and read the confirmation before you accept.

Try it on one unimportant model first.

## What it deletes
- Analysis result files such as `.Y00`, `.K_0` and `.msh`, only when a model with the same name is in the same folder.
- `.LOG`, `.OUT` and `.WRN` files, only if you tick that option.

## What it keeps
- Models (`.edb`, `.fdb`), backups (`.ebk`, `.fbk`) and text files (`.e2k`, `.f2k`, `.$et`, `.$sf`).
- Every file of a model that is open or in use.

## Before you delete
- To see results again, you must run the analysis again.
- Files go to the Recycle Bin. Empty it to free the space, or tick **Delete permanently**.
- In a shared or synced folder, the files are deleted for everyone who uses it.

## Your data
When you register, your email, company name and the program version are sent to the developer, Mohamed Ashraf, and stored in a private Google Sheet. The program does not send your models, file names or anything else. To have your data removed, send a message on LinkedIn.

## File check
SHA-256 of `CSIResultsCleaner.exe` v1.1:
`B6E35D52D917118A87D65C58BDF80837860F3269C82B0BC2858A21E763439AF8`

## Terms
Free to use. Provided as is, without warranty. Copyright 2026 Mohamed Ashraf, all rights reserved. Please share the link to this page and do not share modified copies.

ETABS and SAFE are products of Computers and Structures, Inc. This tool is independent and is not affiliated with or endorsed by CSI.