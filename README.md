# هوست سينمانا لـ E2iPlayer

الإصدار: 2026.12.31 | المطوّر: Hayder Al-Kawaz
الملف: enigma2-plugin-extensions-iptvplayer-host-cinemanakawaz_2026.12.31_all.ipk

## المتطلبات
- E2iPlayer (IPTVPlayer) مثبت مسبقاً.
- python3 على الجهاز.
- هارد أو USB مركّب على /media/hdd.

## محتويات الحزمة
| الملف | المسار |
|---|---|
| cn_7070.py | /media/hdd/Cinemana/ |
| hostcinemanakawaz.py | /usr/lib/enigma2/python/Plugins/Extensions/IPTVPlayer/hosts/ |
| cinemanakawazlogo.png | /usr/lib/enigma2/python/Plugins/Extensions/IPTVPlayer/icons/logos/ |
| cinemanakawaz100/120/135.png | /usr/lib/enigma2/python/Plugins/Extensions/IPTVPlayer/icons/PlayerSelector/ |

## إذا ثبّتَّ النسخة السابقة (باسم cinemana)
احذفها أولاً. مجلد Cinemana وروابطك تبقى:

```
opkg remove enigma2-plugin-extensions-iptvplayer-host-cinemana
```

## التنصيب المباشر من GitHub (بالتلنت)
لا يحتاج إلى FTP:

```
wget --no-check-certificate -O /tmp/cinemanakawaz.ipk "https://github.com/abdulla-ahmed/Cinemana-server-7070/raw/main/enigma2-plugin-extensions-iptvplayer-host-cinemanakawaz_2026.12.31_all.ipk"
opkg install --force-reinstall /tmp/cinemanakawaz.ipk
killall -9 enigma2
```

## التثبيت اليدوي (FTP ثم تلنت)
1. انقل ملف ipk إلى مجلد /tmp بواسطة FTP (مثلاً FileZilla) بوضع Binary.
2. ادخل بالتلنت (IP_الجهاز هو عنوان الرسيفر):

```
telnet IP_الجهاز
```

3. ثبّت الحزمة:

```
opkg install --force-reinstall /tmp/enigma2-plugin-extensions-iptvplayer-host-cinemanakawaz_2026.12.31_all.ipk
```

4. أعد تشغيل الواجهة:

```
killall -9 enigma2
```

## التحديث
ثبّت الحزمة الجديدة بنفس الأمر. يُنشأ مجلد Cinemana إن لم يكن موجوداً، وإن كان موجوداً يُستبدل cn_7070.py فقط.
ملفاتك (links.txt و captured_meta.json و series و posters) لا تتغير.

## طريقة الاستخدام
1. افتح E2iPlayer ثم اختر cinemanakawaz. إن لم يظهر، فعّله من قائمة إدارة الهوستات.
2. اضغط Restart 7070 Bridge لتشغيل الجسر.
3. من الحاسبة أو الموبايل على نفس الشبكة افتح: http://IP_الجهاز:7070
4. أضف الروابط، ثم شاهدها من Captured Films أو Captured Series.

## حل المشاكل
- الجسر لا يعمل (STOPPED):

```
cat /tmp/cn_7070.log
python3 /media/hdd/Cinemana/cn_7070.py
```

- ظهور [EXPIRED]: انتهت صلاحية الرابط، التقطه من جديد.

## الحذف

```
opkg remove enigma2-plugin-extensions-iptvplayer-host-cinemanakawaz
```

## تنبيه أمني
صفحة المنفذ 7070 بدون كلمة مرور، فأي جهاز على شبكتك يستطيع فتحها. لا تفتح هذا المنفذ على الإنترنت من الراوتر.
