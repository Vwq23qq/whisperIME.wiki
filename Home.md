Welcome to the whisperIME wiki!

0.Packege name and f-droid site [org.woheller69.whisper/](https://f-droid.org/en/packages/org.woheller69.whisper/)
1.If you are in China, you may not download apk from f-droid, download it from [apt.izzysoft.de](https://apt.izzysoft.de/fdroid/index/apk/org.woheller69.whisper?repo=main)
2.Press AND Hold while speaking

issue: Add option to import tflite from Downloads folder
Workaround:
Download models from here:
https://huggingface.co/DocWolle/whisper_tflite_models/tree/main

use the small and base "transcribe-translate" models and whisper-tiny.en.tflite

Rename to:
"whisper-base.tflite"
"whisper-small.tflite"
"whisper-tiny.en.tflite"

Open file manager and put files in Android/data/org.woheller69.whisper/files folder

If you have Android 14 you may need to create a shortcut to the built-in but stripped file manager com.android.documentsui
which has no icon. Install and run Activity Manager from F-Droid. Search "documentsui" and create a shortcut for "FilesActivity".
With this file manager you will have write access. (Or use Marc Files from Google Play which does the same)

If that does not work either you can connect the device via adb and use

adb push xxx.tflite /sdcard/Android/data/org.woheller69.whisper/files

https://github.com/woheller69/whisperIME/issues/1#issuecomment-2568760529
