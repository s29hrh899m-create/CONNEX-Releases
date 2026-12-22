# CONNEX — Connect your Windows PC to an AI agent

**A Windows desktop tool for connecting an AI agent to your computer and local projects through your own private GitHub repository.** Developed by **QUDS**.

CONNEX is designed for people looking for a way to connect ChatGPT, Codex, or another GitHub-capable AI agent to their Windows PC, exchange task requests and results, and work with local project files under their control.

[**Download the latest CONNEX release for Windows**](https://github.com/s29hrh899m-create/CONNEX-Releases/releases/latest)

## What can CONNEX do?

- Connect a Windows computer to an AI agent using a user-owned private GitHub connection repository.
- Select local projects, search folders, inspect files and share approved results with the agent.
- Review requests and permissions before running local tasks, edits or configured programs.
- Choose manual operation or explicitly authorized automatic mode; stop operation when needed.
- Check for new CONNEX releases every 24 hours while the app is open. Download or ignore; updates are not installed automatically.

## Installation — English

> [!IMPORTANT]
> **EXTRACT THE WHOLE ZIP FIRST.** Do not run `Install.cmd` from inside the ZIP, WinRAR, 7-Zip, or the Windows compressed-folder view. CONNEX Setup requires all seven original files together in a separate, empty folder.

1. Open [the latest release](https://github.com/s29hrh899m-create/CONNEX-Releases/releases/latest). Under **Assets**, download the file named **CONNEX-Setup-v…​.zip**. Do not select GitHub's "Source code (zip)" or "Source code (tar.gz)".
2. Open File Explorer and find the downloaded ZIP. Right-click it, select **Extract All…** (or **Extract to a new folder** in WinRAR/7-Zip), and create a new empty folder for CONNEX.
3. Open the extracted folder in File Explorer, not inside the archive manager. Verify that the seven original files listed below are in the same folder, with no extra files or subfolders.
4. Double-click `Install.cmd` in the extracted folder. The CONNEX Setup window should open.
5. Choose your language, select **Install and configure**, and follow the guided setup. Review prerequisite installation prompts and authorize access to your own private GitHub connection repository. Keep your passwords and tokens private.
6. Connect your AI agent to that repository and complete a read-only readiness request before granting any additional permissions.

CONNEX is designed for Windows with Windows PowerShell 5.1, Git and a GitHub account. The guided setup can help with prerequisites and connection configuration. Agent compatibility depends on its ability to use your authorized repository.

### The seven extracted files

```text
Install.cmd
Setup.ps1
manifest.json
panel.ps1
recovery.ps1
known-good.ps1
README-ar.md
```

Keep these files together and do not rename, move individually, or modify them. If you have an existing installation, use its supported update process instead of manually overwriting installed files.

### If the installer window closes immediately

- First confirm that you extracted the **entire** ZIP into its own empty folder, then open that folder and run `Install.cmd` again.
- If the problem persists, in File Explorer's address bar for that extracted folder type `cmd` and press Enter. Run the following command to display any startup error without hiding the window:

```cmd
powershell.exe -NoProfile -STA -ExecutionPolicy RemoteSigned -File ".\Setup.ps1"
```

This uses the same PowerShell execution policy as the original installer. Do not disable Windows security protections, use an execution-policy bypass, or run the installer as administrator simply to troubleshoot. Share only the error text (redact private paths, tokens and personal information) when asking for help.

## Your computer, your permissions

The public repository contains distribution releases, not your personal connection, local files or task history. CONNEX is not a remote-desktop service, and the QUDS developer mark is not a digital code signature. Review local operations and only grant permissions you intend to use. This is an independent project, not an official product of OpenAI, GitHub or Microsoft.

## بالعربي — ربط الكمبيوتر بوكيل الذكاء الاصطناعي

**CONNEX** أداة لنظام Windows تساعدك على ربط جهاز الكمبيوتر ومشاريعك المحلية بوكيل ذكاء اصطناعي مثل ChatGPT أو Codex، من خلال مستودع GitHub خاص تملكه أنت. يمكنك مراجعة طلبات الوكيل، تحديد المشروع والصلاحيات، والبحث في الملفات ومشاركة النتائج المسموح بها.

[**تنزيل أحدث إصدار من CONNEX**](https://github.com/s29hrh899m-create/CONNEX-Releases/releases/latest)

## طريقة التثبيت — بالعربي

> [!IMPORTANT]
> **ضروري تفك الضغط عن الملف المضغوط بالكامل أولاً!** لا تشغّل ملف `Install.cmd` مباشرةً من داخل ملف ZIP أو برنامج WinRAR أو 7-Zip. يجب استخراج الملفات السبعة الأصلية معاً إلى **مجلد جديد مستقل وفارغ** قبل بدء التثبيت.

1. افتح [صفحة أحدث إصدار](https://github.com/s29hrh899m-create/CONNEX-Releases/releases/latest)، ثم من قسم **Assets** نزّل ملف **CONNEX-Setup-v…​.zip**، وليس الملفات المسماة Source code.
2. افتح مستكشف الملفات (File Explorer) وانتقل إلى الملف المضغوط الذي نزّلته. اضغط عليه بزر الفأرة الأيمن واختر **استخراج الكل / Extract All**، أو «فك الضغط إلى مجلد جديد» في WinRAR أو 7-Zip.
3. استخرج كل محتويات ZIP إلى مجلد جديد وفارغ خاص بـ CONNEX. افتح المجلد الناتج من مستكشف الملفات، وليس من داخل برنامج فك الضغط.
4. تأكد أن الملفات السبعة المذكورة أعلاه موجودة **جميعها في المجلد نفسه**، ولا توجد ملفات أو مجلدات إضافية: `Install.cmd` و`Setup.ps1` و`manifest.json` و`panel.ps1` و`recovery.ps1` و`known-good.ps1` و`README-ar.md`.
5. شغّل `Install.cmd` من داخل المجلد بعد فك الضغط. عند ظهور نافذة CONNEX، اختر اللغة ثم **التثبيت والإعداد (Install and configure)** واتبع التعليمات.
6. راجع طلبات تثبيت المتطلبات والصلاحيات، ثم اربط الأداة بمستودع GitHub الخاص بك واسمح لوكيل الذكاء الاصطناعي بالوصول إليه. ابدأ باختبار قراءة فقط قبل منح أي صلاحيات إضافية. لا تشارك كلمات المرور أو رموز الوصول.

تحتاج الأداة إلى Windows وWindows PowerShell 5.1 وGit وحساب GitHub. يساعدك التثبيت الموجّه في إعداد المتطلبات. إذا كانت الأداة مثبتة سابقاً، استخدم طريقة التحديث المدعومة بدلاً من استبدال الملفات المثبتة يدوياً.

### إذا ظهرت نافذة سوداء واختفت مباشرةً

- تأكد أولاً من فك الضغط عن **جميع الملفات السبعة** في مجلد منفصل وفارغ، ثم شغّل ملف التثبيت من هذا المجلد مرة أخرى.
- إذا استمرت المشكلة، افتح المجلد المستخرج في مستكشف الملفات، واكتب `cmd` في شريط العنوان واضغط Enter. نفّذ الأمر التالي حتى تبقى رسالة الخطأ ظاهرة:

```cmd
powershell.exe -NoProfile -STA -ExecutionPolicy RemoteSigned -File ".\Setup.ps1"
```

لا تعطّل الحماية أو تستخدم تجاوز سياسة تنفيذ PowerShell، ولا تشغّل التثبيت كمسؤول لمجرد تشخيص المشكلة. عند طلب المساعدة أرسل رسالة الخطأ فقط بعد إخفاء البيانات الشخصية ورموز الوصول.

يفحص البرنامج التحديثات كل 24 ساعة أثناء تشغيله، ويتيح التنزيل أو التجاهل بدون تثبيت تلقائي. **تطوير QUDS.**
